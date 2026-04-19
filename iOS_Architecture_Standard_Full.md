# iOS Architecture Standard

This is the team standard for architecting any iOS feature. It applies to every screen, component, and data flow regardless of domain — settings, auth, offers, subscriptions, profiles, feeds, or anything else. Use it when starting a feature, reviewing a PR, or deciding whether existing code needs a refactor.

---

## Core architecture: MVVM + Coordinator

Every feature follows MVVM with Coordinators. This is not optional — it is the baseline every engineer reads existing code against and writes new code toward.

* **Coordinator**: owns navigation flow, creates and connects ViewModels
* **ViewModel**: owns presentation logic, user interactions, view state
* **View**: owns layout, reads from ViewModel, calls ViewModel methods

**The reasons these boundaries exist:**
* **Views must be replaceable.** If you can swap SwiftUI for UIKit (or a future framework) without touching business logic, your View is correctly bounded.
* **ViewModels must be testable without a UI.** If instantiating a ViewModel requires a running app, it's doing too much.
* **Coordinators must be the only place navigation decisions live.** If a ViewModel references a specific screen or pushes to a route, it's the wrong layer.

---

## The six layers

Data flows strictly downward. Types never move upward.

 flowchart TD
    subgraph Presentation
    C["Coordinator"]
    VM["ViewModel"]
    V["View"]
    end

    subgraph Domain
    SVC["Service"]
    UC["UseCase"]
    end

    subgraph Data
    REPO["Repository"]
    NET["Network"]
    end

    C -->|creates & wires| VM
    VM -->|Output enum| C
    V -->|calls methods| VM
    VM -.->|state - observed| V
    VM -->|observes shared state| SVC
    VM -->|one-shot ops| UC
    SVC -->|calls| UC
    UC -->|calls| REPO
    REPO -->|calls| NET

Solid arrows are calls. Dashed arrow is observation — the View reads ViewModel state automatically via `@Observable` or `@Published`; no explicit call is made. The Coordinator sits outside the data stack and is the only object that knows what comes next.

| Layer | Responsibility |
| :--- | :--- |
| **Network** | Raw transport types. Executes calls. Nothing else. |
| **Repository** | Domain models. Protocol contracts. Maps raw -> domain. |
| **UseCase** | A named unit of business logic. Orchestrates repositories. |
| **Service** | Shared observable state. Calls UseCases. Broadcasts results. |
| **ViewModel** | View state. User intents. Navigation output. |
| **View** | Declarative layout. Zero logic. Zero formatting. |

**Not every feature uses every layer.** A simple screen might go 'ViewModel + UseCase + Repository' with no Service. A complex shared feature might use all six. The layers compose — they are not all mandatory.

Each layer only knows about the layer directly below it via a protocol. The ViewModel never imports network types. The View never imports repository types.

---

## Layer 1 - Network

**Single responsibility:** execute a network call and return the raw result.

```swift
protocol UserDataSource {
    func getProfile(userId: String) async throws -> ProfileResponse
    func updateProfile(input: UpdateProfileInput) async throws -> ProfileResponse
}
```

**Rules:**
* Every method is `async throws`
* Cache policies are explicit on every call – never implicit
* Throw errors immediately when the response is invalid – do not return optionals
* Has zero knowledge of domain models

---

## Layer 2 - Repository

**Single responsibility:** define the data contract and map raw types to domain types.

```swift
protocol UserRepository {
    func getProfile(userId: String) async throws -> UserProfile
    func updateProfile(_ update: ProfileUpdate) async throws -> UserProfile
}
```

The rest of the app depends on the **protocol**, not the implementation. The implementation calls the DataSource and the Mapper.

**The Mapper is always a pure function enum:**

```swift
enum UserProfileMapper {
    static func map(_ response: ProfileResponse) throws -> UserProfile {
        // validate, transform, return
        // throw typed errors for invalid or missing required fields
    }
}
```

No stored properties. No side effects. Given the same input, always returns the same output. Trivially testable without mocks.

**Domain model types have no framework imports:**

```swift
struct UserProfile: Equatable {
    let id: String
    let name: String
    let email: String
    let role: UserRole
    let createdAt: Date
}
```

No `@Published`, no `SwiftUI`, no `UIKit`. Plain Swift structs. These are the types the rest of the app speaks.

---

## Layer 3 - UseCase

**Single responsibility:** encapsulate one named unit of business logic.

A UseCase has a name that reads like a sentence: `GetUserProfileUseCase`, `SubmitFeedbackUseCase`, `CancelSubscriptionUseCase`. If you can't name it that way, it's doing too many things.

```swift
protocol GetUserProfileUseCase {
    func execute(userId: String) async throws -> UserProfile
}

final class GetUserProfileUseCaseImpl: GetUserProfileUseCase {
    private let repository: UserRepository

    init(repository: UserRepository) {
        self.repository = repository
    }

    func execute(userId: String) async throws -> UserProfile {
        try await repository.getProfile(userId: userId)
        // apply any business rules here before returning
    }
}
```

**Rules:**
* A UseCase calls one or more Repositories
* A UseCase applies business rules that don't belong in the Repository
* A UseCase holds no state – it is called, does work, and returns
* The ViewModel or Service calls the UseCase; the UseCase never calls back up

**UseCases are always the right place for business rules** – not Repositories (which are data contracts), not ViewModels (which are presentation layer), not Views.

---

## Layer 4 - Service

**Single responsibility:** own shared observable state and broadcast changes to any subscriber.

A Service is for data that multiple screens need simultaneously, or where a mutation in one screen must automatically reflect in another. It calls UseCases to do its work, holds the result, and makes it observable.

**The Service calls UseCases. It does not call Repositories directly.**

The Service is registered as a **singleton** in the DI container – one instance, shared app-wide.

### Observable state: choose based on your deployment target

The pattern is the same regardless of mechanism. What changes is how state is declared and observed.

#### Preferred: `@Observable` (iOS 17+)
Apple's current recommendation. No Combine required. Views automatically re-render when any property they read changes — no `@Published`, no `@StateObject`, no `.sink`.

```swift
@Observable
@MainActor
final class UserService {
    // State – any property read by a View is automatically tracked
    private(set) var profile: Loadable<UserProfile> = .initial
    var isLoggedIn: Bool { profile.wrappedValue != nil }

    private let getProfileUseCase: GetUserProfileUseCase
    private var isFetchInProgress = false

    func fetchProfile() {
        guard !isFetchInProgress else { return }
        isFetchInProgress = true
        profile = .loading

        Task { [weak self] in
            guard let self else { return }
            defer { Task { @MainActor [weak self] in self?.isFetchInProgress = false } }
            do {
                let result = try await getProfileUseCase.execute()
                self.profile = .data(result)
            } catch {
                self.profile = .error(error)
            }
        }
    }

    func updateProfile(_ update: ProfileUpdate) async throws {
        let updated = try await updateProfileUseCase.execute(update)
        profile = .data(updated)
    }
}
```

In SwiftUI, no wrapper needed – just reference the service and the view updates:

```swift
struct ProfileView: View {
    var service: UserService // no @ObservedObject, no @StateObject

    var body: some View {
        switch service.profile {
        case .loading: ProgressView()
        case .data(let profile): ProfileContent(profile: profile)
        case .error: ErrorView()
        case .initial: EmptyView()
        }
    }
}
```

#### Alternative: `ObservableObject` + Combine (iOS 13+)
Use in codebases that already use Combine extensively, or when targeting below iOS 17.

```swift
final class UserService: ObservableObject {
    @Published private(set) var profile: Loadable<UserProfile> = .initial

    private let getProfileUseCase: GetUserProfileUseCase
    private var isFetchInProgress = false

    @MainActor
    func fetchProfile() {
        guard !isFetchInProgress else { return }
        isFetchInProgress = true
        profile = .loading

        Task { [weak self] in
            guard let self else { return }
            defer { Task { @MainActor [weak self] in self?.isFetchInProgress = false } }
            do {
                let result = try await getProfileUseCase.execute()
                await MainActor.run { self.profile = .data(result) }
            } catch {
                await MainActor.run { self.profile = .error(error) }
            }
        }
    }
}
```

ViewModels observe via Combine:
```swift
userService.$profile
    .sink { [weak self] loadable in self?.handle(loadable) }
    .store(in: &cancellables)
```

#### For non-UI consumers: `AsyncStream`
When a non-UI layer needs to observe state changes (e.g., a background processor, a logger), expose an `AsyncStream` instead of a Combine publisher or a SwiftUI binding:

```swift
protocol UserService {
    var profileStream: AsyncStream<Loadable<UserProfile>> { get }
    func fetchProfile() async
}
```

---

### When to use a Service vs calling a UseCase directly

| Situation | Use |
| :--- | :--- |
| Multiple screens observe the same data | Service |
| A mutation on one screen must update another | Service |
| Data must persist in memory across navigation | Service |
| One screen, one fetch, result not shared | UseCase directly from ViewModel |
| Fire-and-forget with observable completion | Service |
| One-shot async, caller awaits result | UseCase directly from ViewModel |

A ViewModel can use both in the same feature:

```swift
// With @Observable (iOS 17+)
@MainActor
final class ProfileViewModel {
    // Shared state – observed automatically
    private let userService: UserService

    // One-shot operation
    private let submitFeedback: SubmitFeedbackUseCase

    var state: ViewState = .loading

    func onSubmitFeedbackTapped() {
        Task {
            let confirmation = try await submitFeedback.execute(feedback: currentFeedback)
            state = .submitted(confirmation)
        }
    }
}
```

---

## Layer 5 - ViewModel

**Single responsibility:** own view state, translate user actions into state changes, and emit navigation intents.

### Observation mechanism – pick one based on deployment target

Throughout this document, every type that needs to be observable follows this same rule:
> **Prefer `@Observable` (Swift 5.9 / iOS 17+).** If the project targets below iOS 17, use `ObservableObject` + `@Published`.

Both approaches express the same intent – the mechanism differs.

```swift
// ✅ Preferred – Swift 5.9 / iOS 17+
@Observable
@MainActor
final class ProfileViewModel {
    private(set) var state: ViewState = .loading
    private let output: (Output) -> Void
}

// ✅ Fallback – iOS 13+
@MainActor
final class ProfileViewModel: ObservableObject {
    @Published private(set) var state: ViewState = .loading
    private let output: (Output) -> Void
}
```

**`@Observable` advantages over `ObservableObject`:**
* No `@Published` needed – any property read by a View is automatically tracked
* No `@StateObject` / `@ObservedObject` distinction – fewer lifecycle bugs
* More granular re-renders – Views only update for properties they actually read
* Works with value types and non-class types in some contexts

**Rules:**

* **Always `@MainActor`.** Annotate the class, not individual methods. All state mutations are automatically on the main thread.
* **Navigation is an output, not an action:**

```swift
// ❌ Wrong – ViewModel knows about navigation stack
func onEditTapped() {
    coordinator.push(EditProfileScreen(profile: profile))
}

// ✅ Correct – ViewModel emits intent, Coordinator decides
func onEditTapped() {
    output(.editProfile(profile))
}
```

* **Loading is triggered by the view lifecycle, never by `init`:**

```swift
// ❌ Wrong – fires before view exists, before delegates are set
init() {
    Task { await loadProfile() }
}

// ✅ Correct
func onAppear() {
    guard !hasAppeared else { return }
    hasAppeared = true
    Task { await loadProfile() }
}
```

* **State is a single enum, not multiple booleans:**

```swift
// ❌ Wrong – combinatorial explosion, most combinations are invalid
@Published var isLoading = false
@Published var hasError = false
@Published var profile: UserProfile?

// ✅ Correct – explicit, exhaustive, impossible to be in two states at once
@Published private(set) var state: ViewState = .loading
```

---

## Layer 6 - View

**Single responsibility:** declare layout. Read from ViewModel. Call ViewModel methods. Nothing else.

```swift
// @Observable (iOS 17+) – preferred
struct ProfileView: View {
    @State private var viewModel: ProfileViewModel

    var body: some View {
        switch viewModel.state {
        case .loading: LoadingView()
        case .loaded(let state): ContentView(state)
        case .error(let message): ErrorView(message)
        }
    }
}

// ObservableObject (iOS 13+)
struct ProfileView: View {
    @StateObject private var viewModel: ProfileViewModel

    var body: some View {
        switch viewModel.state {
        case .loading: LoadingView()
        case .loaded(let state): ContentView(state)
        case .error(let message): ErrorView(message)
        }
    }
}
```

* **No formatting logic in Views.** Date formatting, number formatting, string interpolation — these belong in the ViewModel or a dedicated formatting layer. The View receives display-ready strings.
* **No conditional business logic in Views.** `if user.role == .admin` does not belong in a View.

### ViewModel ownership rules vary by observation mechanism:

**With `@Observable` (iOS 17+), use `@State` for ViewModels the View owns. No `@StateObject` or `@ObservedObject` needed:**

```swift
// View owns the ViewModel
struct ProfileView: View {
    @State private var viewModel: ProfileViewModel

    init(output: @escaping (ProfileViewModel.Output) -> Void) {
        _viewModel = State(wrappedValue: ProfileViewModel(output: output))
    }
}

// ViewModel injected from outside – just a plain property, SwiftUI tracks it automatically
struct ProfileCardView: View {
    var viewModel: ProfileCardViewModel
}
```

**With `ObservableObject` (iOS 13+), the distinction matters and is a common source of bugs:**

```swift
// View CREATES the ViewModel -> @StateObject
struct ProfileView: View {
    @StateObject private var viewModel: ProfileViewModel

    init(output: @escaping (ProfileViewModel.Output) -> Void) {
        _viewModel = StateObject(wrappedValue: ProfileViewModel(output: output))
    }
}

// ViewModel INJECTED from outside -> @ObservedObject
struct ProfileCardView: View {
    @ObservedObject var viewModel: ProfileCardViewModel
}
```

> `@ObservedObject` on an inline-created `ObservableObject` ViewModel causes SwiftUI to recreate it on every render pass, destroying all state. This is one of the most common bugs in SwiftUI codebases targeting iOS 13-16.

---

## ViewModel Output pattern

The Output enum is how a ViewModel communicates intent upward without knowing what happens next. It is the only sanctioned way for a ViewModel to trigger navigation or cross-screen side effects.

### Anatomy
Every ViewModel that produces navigation or cross-screen events defines an Output enum and accepts a closure at init:

```swift
@Observable
@MainActor
final class OrderViewModel {
    enum Output {
        case dismiss
        case openConfirmation(Order)
        case openSupport(reason: String)
    }

    private(set) var state: ViewState = .loading
    private let output: (Output) -> Void

    init(output: @escaping (Output) -> Void) {
        self.output = output
    }

    func onConfirmTapped() {
        guard let order = currentOrder else { return }
        output(.openConfirmation(order))
    }

    func onDismissTapped() {
        output(.dismiss)
    }
}
```

### Rules
* **The Output enum carries domain values, not view types.** Pass a domain model or a primitive – never a View, a ViewController, or a ViewModel. The Coordinator decides what to construct from the value.

```swift
// ❌ Wrong – ViewModel knows about the next screen
case openDetail(DetailViewModel)

// ✅ Correct – ViewModel passes the data, Coordinator builds the screen
case openDetail(OrderItem)
```

* **Output cases are user intents, not commands.** Name them from the user's perspective, not the navigation stack's. `openConfirmation` not `pushConfirmationViewController`. `dismiss` not `popToRoot`.
* **The output closure is called on the main actor.** Since the ViewModel is `@MainActor`, all methods – including those that call `output(...)` – run on the main actor. The Coordinator's handler will also be called on the main actor. Do not dispatch inside the closure.
* **The output closure is stored as a strong reference.** The ViewModel stores `output` as a plain `@escaping` closure. The Coordinator creates the ViewModel and passes a closure that captures `self` weakly:

```swift
// Coordinator creates the ViewModel – weak self in the closure
let viewModel = OrderViewModel(
    output: { [weak self] output in
        self?.handle(output)
    }
)
```

The ViewModel does not need `[weak self]` when calling its own stored closure – it doesn't create a cycle by holding a closure that it itself passes to no one else.

* **Not every ViewModel needs an Output enum.** A leaf screen that only dismisses itself, or a component that only affects local state, may not need one. Add Output when there is a genuine cross-screen intent. Do not add it preemptively.

### Closure vs delegate protocol
Use a closure (shown above) when:
- The ViewModel has one listener (the Coordinator)
- The output is simple and doesn't need optional methods

Use a `weak` delegate protocol when:
- Multiple objects need to respond to the same output
- The output has many cases and optional handling makes the callsite cleaner

```swift
protocol OrderViewModelDelegate: AnyObject {
    func orderViewModelDidConfirm(_ order: Order)
    func orderViewModelDidDismiss()
}

@Observable
@MainActor
final class OrderViewModel {
    weak var delegate: OrderViewModelDelegate?
    // ...
}
```

**Prefer the closure.** It is simpler, requires no protocol declaration, and makes the wiring visible at the Coordinator callsite. Switch to a delegate only when the closure becomes unwieldy.

### Full wiring example

```swift
// Coordinator
final class OrderCoordinator {
    private let nav: UINavigationController

    func showOrder(_ order: Order) {
        let viewModel = OrderViewModel(order: order) { [weak self] output in
            switch output {
            case .dismiss:
                self?.nav.popViewController(animated: true)
            case .openConfirmation(let order):
                self?.showConfirmation(for: order)
            case .openSupport(let reason):
                self?.showSupport(reason: reason)
            }
        }
        nav.push(OrderView(viewModel: viewModel))
    }
}

// View – @Observable (iOS 17+)
struct OrderView: View {
    @State private var viewModel: OrderViewModel

    init(viewModel: OrderViewModel) {
        _viewModel = State(wrappedValue: viewModel)
    }

    var body: some View {
        content
            .onAppear { viewModel.onAppear() }
    }
}
```

---

## The Coordinator

The Coordinator owns the navigation flow for a feature. It creates ViewModels, connects their outputs to navigation actions, and manages the lifecycle of child coordinators.

```swift
final class ProfileCoordinator {
    private let navigationController: UINavigationController
    private let userService: UserService

    func start() {
        let viewModel = ProfileViewModel(
            output: { [weak self] output in
                self?.handle(output)
            }
        )
        navigationController.push(ProfileView(viewModel: viewModel))
    }

    private func handle(_ output: ProfileViewModel.Output) {
        switch output {
        case .dismiss:
            navigationController.pop()
        case .editProfile(let profile):
            showEditProfile(profile)
        case .openSettings:
            showSettings()
        }
    }
}
```

**Rules:**
* Coordinators are the only objects that know which screen comes next
* ViewModels emit intents – Coordinators execute them
* Avoid deep coordinator hierarchies – keep flows shallow and composable
* Child coordinators are retained by the parent, not by ViewModels

---

## State management: Loadable

Use `Loadable<T>` for any async data that drives UI state.

```swift
enum Loadable<T> {
    case initial    // not yet requested
    case loading    // fetch in progress
    case data(T)    // success
    case error(Error) // failure
}
```

The `Equatable` conformance must be complete. The most commonly broken implementation only handles `.loading`, which silently breaks any equality check on `.data` states:

```swift
// ❌ Wrong – .data(x) == .data(x) returns false
extension Loadable: Equatable where T: Equatable {
    static func == (lhs: Loadable<T>, rhs: Loadable<T>) -> Bool {
        switch (lhs, rhs) {
        case (.loading, .loading): return true
        default: return false // ⚠️ bug: data states are never equal
        }
    }
}

// ✅ Correct
extension Loadable: Equatable where T: Equatable {
    static func == (lhs: Loadable<T>, rhs: Loadable<T>) -> Bool {
        switch (lhs, rhs) {
        case (.initial, .initial), (.loading, .loading): return true
        case (.data(let a), .data(let b)): return a == b
        case (.error, .error): return true
        default: return false
        }
    }
}
```

With `@Observable`, broken equality causes missed view updates since SwiftUI's tracking depends on value changes. With Combine, it breaks `removeDuplicates()`. Both cases produce silent bugs that are hard to trace.

---

## Concurrency

**1. ViewModels and Services are `@MainActor`.**
Annotate the class, not individual methods.

**2. Network and repository calls happen off the main actor.**
Do not call `await MainActor.run` inside DataSources or Repositories.

**3. State mutations inside Tasks must return to the main actor:**
```swift
Task { [weak self] in
    let result = try await useCase.execute() // off main actor
    await MainActor.run { self?.state = .loaded(result) }
}
```

**4. Fetch guards must be actor-safe.**
Read and write any "in progress" flag on the same actor:
```swift
@MainActor
func fetch() {
    guard !isFetchInProgress else { return }
    isFetchInProgress = true
}
```

**5. `defer` inside an unstructured `Task` runs off the main actor.**
Use an explicit `Task { @MainActor in ... }` for cleanup instead.

**6. If using Combine: sinks in `@MainActor` classes do not need `.receive(on: DispatchQueue.main)`.**
The sink already executes on the main actor. Adding `.receive(on:)` is redundant. Pick one pattern and apply it consistently. Prefer Swift Concurrency over Combine for new code.

**7. Inject time.**
Accept `dateProvider: () -> Date` instead of calling `Date()` directly. Required for deterministic tests.

---

## Dependency injection

**Register protocols, not implementations:**
```swift
container.register(UserRepository.self) { UserRepositoryImpl(...) }
```

**Scope deliberately:**
* **Singleton**: Services and session-level state
* **Shared/Cached**: Repositories, DataSources, UseCases
* **Transient**: ViewModels

**Scopes must be consistent across a dependency chain.** A singleton Service that holds a transient UseCase will hold a stale reference after the UseCase is reset in tests.

**Reset the container in `tearDown`:**
```swift
override func setUp() {
    Container.userService.register { MockUserService() }
}
override func tearDown() {
    Container.userService.reset()
}
```

---

## Caching

**Cache eligibility scalars, not datasets.**
UserDefaults holds booleans or small values for pre-fetch eligibility. Never serialize full domain model arrays.

**Key caches per user.**
Always include the user ID: `"\(featureName)_\(userId)"`.

**Invalidate on every mutation.**
Every write operation (update, delete, cancel) must update the cache. The most common miss: a cancellation updates in-memory state but leaves the UserDefaults boolean stale.

**In-memory is the source of truth once loaded.**
```swift
var hasItems: Bool {
    if case .data(let list) = state { return !list.isEmpty }
    return userDefaults.bool(forKey: cacheKey)
}
```

---

## Dynamic / backend-driven surfaces

When the backend controls which components appear and in what order, use the two-tier factory pattern on top of the standard architecture.

* **Tier 1 - SectionRouter**: maps a section identifier to a module that owns layout.
* **Tier 2 - ViewFactory**: maps an item type identifier to a builder that renders one item.

```swift
protocol SectionModule {
    var sectionId: String { get }
    func makeView(section: SectionData, factory: ViewFactoryProtocol) -> AnyView
}

protocol ContentBuilder {
    var typeId: String { get }
    func build(item: ContentItem) -> AnyView
}
```

Adding a new content type = one new file + one registration line. No existing code changes. Unknown identifiers always produce `EmptyView()` and a log — never a crash.

---

## Navigation actions from the backend

```swift
enum RemoteAction: Equatable {
    case openURL(url: URL, context: String)
    case navigate(destination: AppDestination, context: String)
    case dismiss(context: String)
}

enum AppDestination: String, CaseIterable {
    case settings = "app://settings"
    case upgrade = "app://upgrade"
}
```

Unknown action types are dropped gracefully. New destinations are one new enum case – no action handling logic changes.

---

## Testing

| Layer | What to test |
| :--- | :--- |
| **Mapper** | All required fields + correct output. Missing field + typed error. Boundary values. |
| **Repository** | Delegates to DataSource. Maps correctly. Propagates errors. |
| **UseCase** | Orchestrates repositories correctly. Applies business rules. Propagates errors. |
| **Service** | State transitions. Fetch guard. Mutation updates state and cache. Cache invalidated on mutation. |
| **ViewModel** | All state transitions. Output fired with correct payload. Guard conditions respected. |
| **Builder** | Required properties + correct config. Missing property -> no crash. Action resolved correctly. |

**Rules:**
* Test observable behavior, not private method calls
* Register mocks in `setUp`, reset in `tearDown`
* Never share container state between tests
* Services under test use injected UseCases – never the real container
* Time-dependent behavior uses `dateProvider` – no `sleep`, no real `Date()`

---

## Common mistakes

* **1. Leaking network types past the repository.** A GraphQL type in a ViewModel means any schema change forces ViewModel changes.
* **2. Starting async work in `init`.** Use `onAppear` instead. `init` fires before the view exists and before DI properties resolve.
* **3. Wrong ViewModel ownership wrapper.** With `ObservableObject`: using `@ObservedObject` on an inline-created ViewModel causes SwiftUI to recreate it on every render pass – use `@StateObject` instead. With `@Observable`: using a plain `var viewModel = MyViewModel()` (no `@State`) has the same effect.
* **4. Broken `Loadable` equality.** `.data(x) == .data(x)` returning `false` silently breaks `removeDuplicates()` in Combine pipelines and causes missed view updates in `@Observable` tracking.
* **5. Multiple boolean flags instead of a state enum.** `isLoading + hasError + data?` produces invalid combinations. Use an explicit enum.
* **6. Business logic in Views.** Role checks, date formatting, string construction – all belong in the ViewModel.
* **7. Navigation in ViewModels.** ViewModels emit intents. Coordinators execute them.
* **8. Service calling Repository directly.** Services call UseCases. Business rules belong in UseCases, not scattered across Service implementations.
* **9. Cache not invalidated on mutation.** Every write must update the cache, including cancellation and deletion.
* **10. Duplicate utilities across files.** One canonical location per shared helper. Copy-pasted helpers diverge silently.
* **11. Debug surfaces in production targets.** `#if DEBUG` or build target exclusion. Naming conventions are not sufficient.
* **12. `defer` off the main actor.** `defer` inside `Task { [weak self] in ... }` runs off the main actor.
* **13. Analytics computed in tap handlers.** Build analytics payloads at mapping time. Tap handlers read from a pre-built struct.

---

## Quick reference

**Which layer owns it?**

| What | Layer |
| :--- | :--- |
| GraphQL / REST response types | Network |
| Domain model structs | Repository |
| Mapping logic | Repository (Mapper enum) |
| Protocol contracts | Repository |
| Business rules | UseCase |
| Shared observable state | Service |
| View state enum | ViewModel |
| Navigation intents | ViewModel (Output enum) |
| Layout constants | View |
| Accessibility identifiers | View extension |
| DI registrations | Container |

**Which pattern?**

| Situation | Pattern |
| :--- | :--- |
| Multiple screens observe the same data | Service |
| One screen, one operation | UseCase from ViewModel |
| Both in same feature | Both – ViewModel uses Service + UseCase |
| View creates its ViewModel (`@Observable`) | `@State` + `_vm = State(wrappedValue:)` |
| View creates its ViewModel (`ObservableObject`) | `@StateObject` + `_vm = StateObject(wrappedValue:)` |
| ViewModel injected from outside (`@Observable`) | plain `var` property – SwiftUI tracks it automatically |
| ViewModel injected from outside (`ObservableObject`) | `@ObservedObject` |
| Pre-fetch eligibility check | Cache scalar in UserDefaults |
| Backend controls which views render | Two-tier factory |
| Backend specifies navigation on tap | Typed 'RemoteAction' enum |
