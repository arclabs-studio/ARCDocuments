# 💾 Data Layer

**The Data Layer implements data access, manages persistence, and handles communication with external services. It's the gateway between the application and the outside world.**

---

## 🎯 Layer Purpose

The Data Layer is responsible for:
1. **Repository Implementations** - Concrete implementations of Domain protocols
2. **Data Sources** - API clients and in-memory caches
3. **Local Persistence** - SwiftData, written only through a `@ModelActor` repository
4. **DTOs** - Data Transfer Objects for API mapping
5. **Data Transformation** - Converting DTOs to Domain entities, or to `@Model` types at the persistence boundary

**Critical Rule**: Data Layer implements Domain protocols but never contains business logic.

---

## 🏗️ Layer Structure

```
Data/
├── Repositories/
│   ├── UserRepositoryImpl.swift
│   ├── RestaurantRepositoryImpl.swift
│   └── ReviewRepositoryImpl.swift
│
├── DataSources/
│   ├── Remote/
│   │   ├── UserRemoteDataSource.swift
│   │   ├── RestaurantRemoteDataSource.swift
│   │   └── APIClient.swift
│   │
│   └── Local/
│       ├── RestaurantStore.swift        # @ModelActor repository (SwiftData)
│       └── CacheManager.swift           # in-memory cache, nothing persisted
│
└── Models/
    ├── UserDTO.swift
    ├── RestaurantDTO.swift
    └── ReviewDTO.swift
```

---

## 🗄️ Repository Implementations

### What are Repository Implementations?

Repository Implementations:
- Implement Domain repository protocols
- Coordinate between data sources (remote, in-memory cache)
- Handle error mapping
- Transform DTOs to Domain entities

Data persisted with SwiftData does not follow this shape: its repository is a `@ModelActor actor` and views read it with `@Query`. See [Local Persistence (SwiftData)](#local-persistence-swiftdata).

### Repository Implementation Structure

```swift
import ARCLogger
import Foundation

/// Concrete implementation of RestaurantRepositoryProtocol.
///
/// This implementation:
/// - Checks the in-memory cache first
/// - Falls back to remote API
/// - Caches results for future use
/// - Maps DTOs to domain entities
final class RestaurantRepositoryImpl {
    
    // MARK: Private Properties
    
    private let remoteDataSource: RestaurantRemoteDataSourceProtocol
    private let cacheManager: CacheManagerProtocol
    
    // MARK: Initialization
    
    init(remoteDataSource: RestaurantRemoteDataSourceProtocol,
         cacheManager: CacheManagerProtocol) {
        self.remoteDataSource = remoteDataSource
        self.cacheManager = cacheManager
    }
}

// MARK: - RestaurantRepositoryProtocol

extension RestaurantRepositoryImpl: RestaurantRepositoryProtocol {
    func getRestaurants() async throws -> [Restaurant] {
        ARCLogger.shared.debug("Fetching restaurants")
        
        // Try cache first (fastest)
        if let cached = await cacheManager.get(key: "restaurants") as? [RestaurantDTO],
           !cached.isEmpty {
            ARCLogger.shared.debug("Returning \(cached.count) cached restaurants")
            return cached.map { $0.toDomain() }
        }
        
        // Fetch from remote (slow)
        ARCLogger.shared.info("Fetching restaurants from API")
        let dtos = try await remoteDataSource.fetchRestaurants()
        
        // Cache for next time
        await cacheManager.set(dtos, for: "restaurants")
        
        ARCLogger.shared.info("Fetched and cached \(dtos.count) restaurants")
        
        return dtos.map { $0.toDomain() }
    }
    
    func getRestaurant(by id: UUID) async throws -> Restaurant {
        ARCLogger.shared.debug("Fetching restaurant", metadata: ["id": id.uuidString])
        
        // Check cache
        let cacheKey = "restaurant:\(id.uuidString)"
        if let cached = await cacheManager.get(key: cacheKey) as? RestaurantDTO {
            return cached.toDomain()
        }
        
        // Fetch from remote
        let dto = try await remoteDataSource.fetchRestaurant(by: id)
        
        // Cache
        await cacheManager.set(dto, for: cacheKey)
        
        return dto.toDomain()
    }
    
    func searchRestaurants(query: String) async throws -> [Restaurant] {
        ARCLogger.shared.debug("Searching restaurants", metadata: ["query": query])
        
        let dtos = try await remoteDataSource.searchRestaurants(query: query)
        return dtos.map { $0.toDomain() }
    }
}
```

Favorites are persisted, so they are not part of this repository: they go through the `@ModelActor` repository shown in [Local Persistence (SwiftData)](#local-persistence-swiftdata).

### Repository Patterns

#### 1. Cache-First Strategy

```swift
func getData() async throws -> [Item] {
    // 1. Check memory cache
    if let cached = await memoryCache.get() {
        return cached
    }
    
    // 2. Fetch from network
    let data = try await remoteSource.fetch()
    
    // 3. Update cache
    await memoryCache.set(data)
    
    return data
}
```

#### 2. Offline-First Strategy

With SwiftData the local store is the source of truth. The Use Case writes through the `@ModelActor` repository first; the view updates through `@Query`. Syncing to the remote is a separate step of the same Use Case, and its failure does not undo the local write.

```swift
func execute(restaurantID: PersistentIdentifier, isFavorite: Bool) async throws {
    // 1. Save locally first
    try await favoritesRepository.setFavorite(isFavorite, restaurantID: restaurantID)

    // 2. Sync to remote
    try await remoteRepository.syncFavorite(isFavorite, restaurantID: restaurantID)
}
```

#### 3. Error Mapping

```swift
func getUser(by id: UUID) async throws -> User {
    do {
        let dto = try await remoteDataSource.fetchUser(by: id)
        return dto.toDomain()
    } catch let error as NetworkError {
        // Map network errors to repository errors
        throw mapNetworkError(error)
    } catch {
        throw RepositoryError.unknown(error)
    }
}

private func mapNetworkError(_ error: NetworkError) -> RepositoryError {
    switch error {
    case .notFound:
        return .notFound
    case .unauthorized:
        return .unauthorized
    case .networkUnavailable:
        return .networkError
    default:
        return .unknown(error)
    }
}
```

---

## 🌐 Data Sources

### Remote Data Sources

Handle network communication:

```swift
import Foundation

protocol RestaurantRemoteDataSourceProtocol: Sendable {
    func fetchRestaurants() async throws -> [RestaurantDTO]
    func fetchRestaurant(by id: UUID) async throws -> RestaurantDTO
    func searchRestaurants(query: String) async throws -> [RestaurantDTO]
}

final class RestaurantRemoteDataSource {

    // MARK: Private Properties
    
    private let apiClient: APIClientProtocol
    
    // MARK: Initialization

    init(apiClient: APIClientProtocol) {
        self.apiClient = apiClient
    }
}

// MARK: - RestaurantRemoteDataSourceProtocol

extension RestaurantRemoteDataSource: RestaurantRemoteDataSourceProtocol {
    func fetchRestaurants() async throws -> [RestaurantDTO] {
        try await apiClient.request(
            endpoint: .restaurants,
            method: .get,
            responseType: [RestaurantDTO].self
        )
    }
    
    func fetchRestaurant(by id: UUID) async throws -> RestaurantDTO {
        try await apiClient.request(
            endpoint: .restaurant(id),
            method: .get,
            responseType: RestaurantDTO.self
        )
    }
    
    func searchRestaurants(query: String) async throws -> [RestaurantDTO] {
        try await apiClient.request(
            endpoint: .searchRestaurants(query: query),
            method: .get,
            responseType: [RestaurantDTO].self
        )
    }
}
```

### Local Persistence (SwiftData)

The binding rules live in the `swiftdata-architecture` skill. This section shows their shape in the Data Layer.

- **The `@Model` is the domain model.** In a local-first SwiftData app there is no parallel entity and no `@Model` ↔ DTO conversion for persisted data. The DTO → `@Model` mapping happens once, at the boundary with the remote data source. `toDomain()` in the DTO section below applies to data that is not persisted locally.
- **One write point.** The repository implementation is a `@ModelActor actor`, created off the main actor. It never wraps `mainContext`.
- **Only `Sendable` values or `PersistentIdentifier` cross actors.** A `@Model` instance never leaves the actor that fetched it.
- **Views read with `@Query`.** Every write goes through a Use Case and the repository. A ViewModel never touches a `ModelContext`.
- **Remote data sources stay persistence-free.** They return DTOs and know nothing about SwiftData.

#### Model and repository protocol (Domain)

```swift
import Foundation
import SwiftData

/// A restaurant, persisted locally. Fields shortened for the example.
@Model
final class Restaurant {
    var remoteID: String
    var name: String
    var isFavorite: Bool

    init(remoteID: String,
         name: String,
         isFavorite: Bool = false) {
        self.remoteID = remoteID
        self.name = name
        self.isFavorite = isFavorite
    }
}

protocol FavoritesRepositoryProtocol: Sendable {
    func setFavorite(_ isFavorite: Bool, restaurantID: PersistentIdentifier) async throws
}
```

#### Repository implementation (Data)

```swift
import Foundation
import SwiftData

/// The single write point for restaurants.
@ModelActor
actor RestaurantStore {

    // MARK: Internal Functions

    /// Maps DTO → `@Model` at the boundary. Idempotent: keyed by the remote id.
    func upsert(_ dtos: [RestaurantDTO]) throws {
        for dto in dtos {
            let remoteID = dto.id
            let descriptor = FetchDescriptor<Restaurant>(predicate: #Predicate { $0.remoteID == remoteID })

            if let existing = try modelContext.fetch(descriptor).first {
                existing.name = dto.name
            } else {
                modelContext.insert(Restaurant(remoteID: dto.id, name: dto.name))
            }
        }

        try modelContext.save()
    }
}

// MARK: - Factory

extension RestaurantStore {
    /// Creates the store off the main actor.
    @concurrent
    static func make(modelContainer: ModelContainer) async -> RestaurantStore {
        RestaurantStore(modelContainer: modelContainer)
    }
}

// MARK: - FavoritesRepositoryProtocol

extension RestaurantStore: FavoritesRepositoryProtocol {
    func setFavorite(_ isFavorite: Bool, restaurantID: PersistentIdentifier) throws {
        guard let restaurant = self[restaurantID, as: Restaurant.self] else {
            throw RepositoryError.notFound
        }

        restaurant.isFavorite = isFavorite
        try modelContext.save()
    }
}
```

`@ModelActor` generates `init(modelContainer:)`, `modelContainer` and `modelExecutor`. `modelContext` is the actor's own context.

The component that refreshes from the network fetches DTOs from the remote data source and hands them to `upsert(_:)`. It is the only place that touches both sides:

```swift
/// Domain
protocol RestaurantSyncRepositoryProtocol: Sendable {
    func refresh() async throws
}

/// Data
struct RestaurantSync: RestaurantSyncRepositoryProtocol {

    // MARK: Internal Attributes

    let remote: RestaurantRemoteDataSourceProtocol
    let store: RestaurantStore

    // MARK: Internal Functions

    func refresh() async throws {
        let dtos = try await remote.fetchRestaurants()
        try await store.upsert(dtos)
    }
}
```

#### Reading in views

```swift
import SwiftData
import SwiftUI

struct FavoriteRestaurantsList: View {

    // MARK: Private Attributes

    @Query(filter: #Predicate<Restaurant> { $0.isFavorite },
           sort: \Restaurant.name)
    private var favorites: [Restaurant]

    // MARK: View

    var body: some View {
        List(favorites) { restaurant in
            Text(restaurant.name)
        }
    }
}
```

The view never inserts, deletes or saves. To change a favorite it calls the ViewModel, the ViewModel calls the Use Case, and the Use Case calls the repository with `restaurant.persistentModelID`.

> **`@Query` after a save on a `ModelActor`.** The iOS 27 and macOS 27 release notes list as fixed a deadlock in `@Query` when a `ModelContext` saves on a background actor while new async tasks are scheduled for a `ModelActor` (178113288). On deployment targets earlier than 27, check in the running app that the list refreshes after a write before closing the screen.

#### Container

Configure the `ModelContainer` once, at the app entry point. The initial load runs once from there, never from a screen's `.task`. Previews and tests use an in-memory container.

```swift
// App entry point
let container = try ModelContainer(for: Restaurant.self,
                                   migrationPlan: RestaurantMigrationPlan.self)

// Previews and tests
let configuration = ModelConfiguration(isStoredInMemoryOnly: true)
let container = try ModelContainer(for: Restaurant.self,
                                   configurations: configuration)
```

When widgets or extensions share the store, the container lives in an App Group. Verify the group id on every target.

#### Migrations

Every schema is a `VersionedSchema` and every change is a stage in a `SchemaMigrationPlan`. A migration is tested before it ships.

| Kind | When | Requires |
|------|------|----------|
| **Lightweight** | SwiftData migrates the store with no code of ours, for example a rename declared with `@Attribute(originalName:)` | New `VersionedSchema`, `.lightweight(fromVersion:toVersion:)` stage, migration test |
| **Custom** | Existing values must be transformed before or after the schema changes | New `VersionedSchema`, `.custom(fromVersion:toVersion:willMigrate:didMigrate:)` stage, migration test against a store in the old schema |
| **Destructive** | The change drops user data: removing an attribute or model, deleting the store | All of the above, plus explicit approval before it is written |

### API Client

```swift
import Foundation

protocol APIClientProtocol: Sendable {
    func request<T: Decodable>(
        endpoint: Endpoint,
        method: HTTPMethod,
        body: Encodable?,
        responseType: T.Type
    ) async throws -> T
}

final class APIClient {

    // MARK: Private Properties
    
    private let baseURL: URL
    private let session: URLSession
    
    // MARK: Initialization

    init(baseURL: URL, session: URLSession = .shared) {
        self.baseURL = baseURL
        self.session = session
    }
}

// MARK: - APIClientProtocol

extension APIClient: APIClientProtocol {
    func request<T: Decodable>(
        endpoint: Endpoint,
        method: HTTPMethod = .get,
        body: Encodable? = nil,
        responseType: T.Type
    ) async throws -> T {
        let url = baseURL.appendingPathComponent(endpoint.path)
        var request = URLRequest(url: url)
        request.httpMethod = method.rawValue
        
        if let body = body {
            request.httpBody = try JSONEncoder().encode(body)
            request.setValue("application/json", forHTTPHeaderField: "Content-Type")
        }
        
        let (data, response) = try await session.data(for: request)
        
        guard let httpResponse = response as? HTTPURLResponse else {
            throw NetworkError.invalidResponse
        }
        
        guard (200...299).contains(httpResponse.statusCode) else {
            throw NetworkError.httpError(httpResponse.statusCode)
        }
        
        return try JSONDecoder().decode(T.self, from: data)
    }
}

enum HTTPMethod: String {
    case get = "GET"
    case post = "POST"
    case put = "PUT"
    case delete = "DELETE"
}

enum Endpoint {
    case restaurants
    case restaurant(UUID)
    case searchRestaurants(query: String)
    
    var path: String {
        switch self {
        case .restaurants:
            return "/restaurants"
        case .restaurant(let id):
            return "/restaurants/\(id)"
        case .searchRestaurants(let query):
            return "/restaurants/search?q=\(query)"
        }
    }
}

enum NetworkError: Error {
    case invalidResponse
    case httpError(Int)
    case decodingError
    case networkUnavailable
}
```

---

## 📦 DTOs (Data Transfer Objects)

### What are DTOs?

DTOs are data structures that:
- Match API/Database schema
- Handle serialization/deserialization
- Map to/from Domain entities
- Live only in Data Layer

### DTO Structure

```swift
import Foundation

/// Data Transfer Object for Restaurant API responses.
///
/// This structure matches the API schema and handles JSON encoding/decoding.
struct RestaurantDTO: Codable {
    let id: String
    let name: String
    let cuisine: String
    let rating: Double
    let priceLevel: Int
    let address: String
    let latitude: Double
    let longitude: Double
    let imageUrl: String?
    let phoneNumber: String?
    let website: String?
    let openingHours: [String]?
    let isFavorite: Bool?
    
    enum CodingKeys: String, CodingKey {
        case id
        case name
        case cuisine
        case rating
        case priceLevel = "price_level"
        case address
        case latitude = "lat"
        case longitude = "lng"
        case imageUrl = "image_url"
        case phoneNumber = "phone_number"
        case website
        case openingHours = "opening_hours"
        case isFavorite = "is_favorite"
    }
}

// MARK: - Domain Mapping

extension RestaurantDTO {
    /// Converts DTO to Domain entity.
    func toDomain() -> Restaurant {
        Restaurant(
            id: UUID(uuidString: id) ?? UUID(),
            name: name,
            cuisine: cuisine,
            rating: rating,
            priceLevel: priceLevel,
            address: address,
            location: Location(latitude: latitude, longitude: longitude),
            imageURL: imageUrl.flatMap { URL(string: $0) },
            phoneNumber: phoneNumber,
            website: website.flatMap { URL(string: $0) },
            openingHours: openingHours ?? [],
            isFavorite: isFavorite ?? false
        )
    }
    
    /// Converts Domain entity to DTO.
    static func fromDomain(_ restaurant: Restaurant) -> RestaurantDTO {
        RestaurantDTO(
            id: restaurant.id.uuidString,
            name: restaurant.name,
            cuisine: restaurant.cuisine,
            rating: restaurant.rating,
            priceLevel: restaurant.priceLevel,
            address: restaurant.address,
            latitude: restaurant.location.latitude,
            longitude: restaurant.location.longitude,
            imageUrl: restaurant.imageURL?.absoluteString,
            phoneNumber: restaurant.phoneNumber,
            website: restaurant.website?.absoluteString,
            openingHours: restaurant.openingHours,
            isFavorite: restaurant.isFavorite
        )
    }
}

// MARK: - Mock Data

#if DEBUG
extension RestaurantDTO {
    static var mock: RestaurantDTO {
        RestaurantDTO(
            id: UUID().uuidString,
            name: "The Italian Kitchen",
            cuisine: "Italian",
            rating: 4.5,
            priceLevel: 2,
            address: "123 Main St",
            latitude: 37.7749,
            longitude: -122.4194,
            imageUrl: "https://example.com/image.jpg",
            phoneNumber: "+1-555-0123",
            website: "https://example.com",
            openingHours: ["Mon-Fri: 11:00-22:00"],
            isFavorite: false
        )
    }
}
#endif
```

### DTO Best Practices

#### 1. Match API Schema Exactly

```swift
// ✅ Good: Matches API field names
struct UserDTO: Codable {
    let userId: String
    let emailAddress: String
    let createdAt: String
    
    enum CodingKeys: String, CodingKey {
        case userId = "user_id"
        case emailAddress = "email_address"
        case createdAt = "created_at"
    }
}
```

#### 2. Handle Optional Fields

```swift
struct RestaurantDTO: Codable {
    let id: String
    let name: String
    let imageUrl: String?  // Optional in API
    let phoneNumber: String?  // Optional in API
}
```

#### 3. Type Safety in Mapping

```swift
func toDomain() -> User {
    User(
        id: UUID(uuidString: id) ?? UUID(),  // Safe UUID conversion
        email: email,
        createdAt: (try? Date(createdAt, strategy: .iso8601)) ?? Date()  // Safe date conversion
    )
}
```

---

## ✅ Data Layer Checklist

Before considering Data Layer complete:

### Repository Implementations
- [ ] Implements Domain protocols
- [ ] Coordinates data sources (remote, in-memory cache); persisted data goes through the `@ModelActor` repository
- [ ] Maps DTOs to Domain entities
- [ ] Handles errors properly
- [ ] Logs important operations
- [ ] No business logic

### Data Sources
- [ ] Remote data source for API calls, with no persistence code
- [ ] Cache manager for performance
- [ ] Error handling implemented
- [ ] Sendable conformance (structs are Sendable by default, not necessary to write it)

### Local Persistence (SwiftData)
- [ ] `@Model` types are the domain model; no parallel entity or `@Model` ↔ DTO conversion for persisted data
- [ ] Repository implementation is a `@ModelActor actor`, created off the main actor, never wrapping the main context
- [ ] Only `Sendable` values or `PersistentIdentifier` cross actors
- [ ] Views read with `@Query`; every write goes through a Use Case and the repository
- [ ] `ModelContainer` configured once at the app entry point; in-memory in previews and tests
- [ ] Schema is a `VersionedSchema` with a `SchemaMigrationPlan`; migration tested; nothing destructive without approval
- [ ] On deployment targets earlier than 27, `@Query` refresh after a write checked in the running app

### DTOs
- [ ] Matches the API schema
- [ ] Codable conformance
- [ ] CodingKeys for snake_case mapping
- [ ] DTO → `@Model` mapping at the repository boundary for persisted data; `toDomain()` for data that is not persisted
- [ ] fromDomain() static method (if needed)
- [ ] Mock data for testing

---

## 🚫 Common Mistakes

### Mistake 1: Business Logic in Repository

```swift
// ❌ WRONG: Business logic in repository
func getRestaurants() async throws -> [Restaurant] {
    let dtos = try await remote.fetch()
    
    // Business logic!
    return dtos
        .filter { $0.rating > 4.0 }
        .sorted { $0.rating > $1.rating }
        .map { $0.toDomain() }
}

// ✅ RIGHT: Only data access
func getRestaurants() async throws -> [Restaurant] {
    let dtos = try await remote.fetch()
    return dtos.map { $0.toDomain() }
}
```

### Mistake 2: A Parallel Entity Layer for Persisted Data

```swift
// ❌ WRONG: a second model and a conversion for data SwiftData already persists
func save(_ restaurant: Restaurant) async throws {
    let model = RestaurantModel.from(RestaurantDTO.fromDomain(restaurant))
    modelContext.insert(model)
    try modelContext.save()
}

// ✅ RIGHT: the @Model is the domain model; the @ModelActor repository writes it
func setFavorite(_ isFavorite: Bool, restaurantID: PersistentIdentifier) throws {
    guard let restaurant = self[restaurantID, as: Restaurant.self] else {
        throw RepositoryError.notFound
    }

    restaurant.isFavorite = isFavorite
    try modelContext.save()
}
```

### Mistake 3: No Error Mapping

```swift
// ❌ WRONG: Exposing network errors
func getUser() async throws -> User {
    try await apiClient.fetch()  // Throws NetworkError!
}

// ✅ RIGHT: Map to repository errors
func getUser() async throws -> User {
    do {
        return try await apiClient.fetch()
    } catch {
        throw RepositoryError.networkError
    }
}
```

---

## 📚 Further Reading

- Clean Architecture by Robert C. Martin
- Repository Pattern documentation
- Swift Concurrency guidelines

---

**Remember**: Data Layer is about **data access**, not business logic. Fetch, cache, map, return. Keep it simple. 💾
