---
name: arc-data-layer
description: |
  Implements the Data layer using Repository pattern, DTOs, API clients, and
  SwiftData persistence. Use when "creating a repository", "implementing API
  client", "setting up SwiftData", "designing caching", "mapping DTOs to
  domain entities", or "handling data layer errors". Covers caching strategies,
  error mapping, and data transformation.
user-invocable: true
metadata:
  author: ARC Labs Studio
  version: "3.0.0"
---

# ARC Labs Studio - Data Layer Patterns

## Instructions

### Data Layer Structure

```
Data/
├── Repositories/
│   ├── UserRepositoryImpl.swift
│   └── RestaurantRepositoryImpl.swift
├── DataSources/
│   ├── Remote/
│   │   ├── UserRemoteDataSource.swift
│   │   └── APIClient.swift
│   └── Local/
│       ├── RestaurantStore.swift        # @ModelActor repository (SwiftData)
│       └── CacheManager.swift           # in-memory cache, nothing persisted
└── Models/
    ├── UserDTO.swift
    └── RestaurantDTO.swift
```

### Repository Implementation Pattern

```swift
final class UserRepositoryImpl {

    // MARK: Private Properties

    private let remoteDataSource: UserRemoteDataSourceProtocol
    private let cacheManager: CacheManagerProtocol

    // MARK: Initialization

    init(remoteDataSource: UserRemoteDataSourceProtocol,
         cacheManager: CacheManagerProtocol) {
        self.remoteDataSource = remoteDataSource
        self.cacheManager = cacheManager
    }
}

// MARK: - UserRepositoryProtocol

extension UserRepositoryImpl: UserRepositoryProtocol {
    func getUser(by id: UUID) async throws -> User {
        // 1. Check the in-memory cache first
        let cacheKey = "user:\(id.uuidString)"
        if let cached = await cacheManager.get(key: cacheKey) as? UserDTO {
            return cached.toDomain()
        }

        // 2. Fetch from remote
        let dto = try await remoteDataSource.fetchUser(by: id)

        // 3. Cache the result
        await cacheManager.set(dto, for: cacheKey)

        return dto.toDomain()
    }
}
```

This shape is for data that is not persisted. Data persisted with SwiftData goes through a `@ModelActor` repository and is read with `@Query` (see Local Persistence below).

### Remote Data Source

```swift
protocol UserRemoteDataSourceProtocol: Sendable {
    func fetchUser(by id: UUID) async throws -> UserDTO
    func updateUser(_ user: UserDTO) async throws
}

final class UserRemoteDataSource: UserRemoteDataSourceProtocol {
    private let apiClient: APIClientProtocol

    init(apiClient: APIClientProtocol) {
        self.apiClient = apiClient
    }

    func fetchUser(by id: UUID) async throws -> UserDTO {
        try await apiClient.request(endpoint: .user(id),
                                    method: .get,
                                    responseType: UserDTO.self)
    }
}
```

### Local Persistence (SwiftData)

`swiftdata-architecture` is the binding rule. In short:

- The `@Model` is the domain model. No parallel entity and no `@Model` ↔ DTO conversion for persisted data; the DTO → `@Model` mapping lives at the boundary with the remote data source.
- The repository implementation is a `@ModelActor actor`, created off the main actor, never wrapping `mainContext`. It is the single write point.
- Only `Sendable` values or `PersistentIdentifier` cross actors.
- Views read with `@Query`. Every write goes through a Use Case and the repository.
- `ModelContainer` is configured once at the app entry point; in-memory in previews and tests.
- Migrations are versioned (`VersionedSchema` + `SchemaMigrationPlan`), tested before shipping, never destructive without approval.

```swift
protocol FavoritesRepositoryProtocol: Sendable {
    func setFavorite(_ isFavorite: Bool, restaurantID: PersistentIdentifier) async throws
}

@ModelActor
actor RestaurantStore {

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

extension RestaurantStore {
    /// Creates the store off the main actor.
    @concurrent
    static func make(modelContainer: ModelContainer) async -> RestaurantStore {
        RestaurantStore(modelContainer: modelContainer)
    }
}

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

The `@Query` note for deployment targets earlier than 27 and the migration classification table are in `Layers/data.md`.

### DTO Structure

```swift
struct UserDTO: Codable {
    let id: String
    let email: String
    let name: String
    let avatarUrl: String?
    let createdAt: String

    enum CodingKeys: String, CodingKey {
        case id
        case email
        case name
        case avatarUrl = "avatar_url"
        case createdAt = "created_at"
    }
}

// MARK: - Domain Mapping

extension UserDTO {
    func toDomain() -> User {
        User(id: UUID(uuidString: id) ?? UUID(),
             email: email,
             name: name,
             avatarURL: avatarUrl.flatMap { URL(string: $0) },
             createdAt: (try? Date(createdAt, strategy: .iso8601)) ?? Date())
    }

    static func fromDomain(_ user: User) -> UserDTO {
        UserDTO(id: user.id.uuidString,
                email: user.email,
                name: user.name,
                avatarUrl: user.avatarURL?.absoluteString,
                createdAt: user.createdAt.formatted(.iso8601))
    }
}
```

### API Client

```swift
protocol APIClientProtocol: Sendable {
    func request<T: Decodable>(endpoint: Endpoint,
                               method: HTTPMethod,
                               body: Encodable?,
                               responseType: T.Type) async throws -> T
}

final class APIClient: APIClientProtocol {
    private let baseURL: URL
    private let session: URLSession

    func request<T: Decodable>(endpoint: Endpoint,
                               method: HTTPMethod = .get,
                               body: Encodable? = nil,
                               responseType: T.Type) async throws -> T {
        let url = baseURL.appendingPathComponent(endpoint.path)
        var request = URLRequest(url: url)
        request.httpMethod = method.rawValue

        if let body = body {
            request.httpBody = try JSONEncoder().encode(body)
            request.setValue("application/json", forHTTPHeaderField: "Content-Type")
        }

        let (data, response) = try await session.data(for: request)

        guard let httpResponse = response as? HTTPURLResponse,
              (200...299).contains(httpResponse.statusCode) else {
            throw NetworkError.httpError((response as? HTTPURLResponse)?.statusCode ?? 0)
        }

        return try JSONDecoder().decode(T.self, from: data)
    }
}
```

### Error Mapping

```swift
func getUser(by id: UUID) async throws -> User {
    do {
        let dto = try await remoteDataSource.fetchUser(by: id)
        return dto.toDomain()
    } catch let error as NetworkError {
        throw mapNetworkError(error)
    } catch {
        throw RepositoryError.unknown(error)
    }
}

private func mapNetworkError(_ error: NetworkError) -> RepositoryError {
    switch error {
    case .notFound: return .notFound
    case .unauthorized: return .unauthorized
    case .networkUnavailable: return .networkError
    default: return .unknown(error)
    }
}
```

### Caching Strategies

**Cache-First (fastest)**
```swift
if let cached = await cache.get(key) { return cached }
let remote = try await remote.fetch()
await cache.set(remote)
```

**Network-First (freshest)**
```swift
if let remote = try? await remote.fetch() {
    await cache.set(remote)
    return remote
}
return try await cache.get(key)  // Fallback to cache
```

**Offline-First (reliable)** — the SwiftData store is the source of truth; the Use Case writes through the `@ModelActor` repository first and syncs to the remote as a separate step.
```swift
try await favoritesRepository.setFavorite(isFavorite, restaurantID: restaurantID)
try await remoteRepository.syncFavorite(isFavorite, restaurantID: restaurantID)
```

## References

For complete patterns:
- **@references/data.md** - Complete Data layer guide with examples

## Common Mistakes

- Putting business logic in repositories (filtering, sorting, validation)
- Returning DTOs to Domain layer
- Exposing network errors directly
- Building a parallel entity or `@Model` ↔ DTO layer for data persisted with SwiftData
- Writing to SwiftData outside the `ModelActor` repository, or wrapping `mainContext`
- Tight coupling to specific data source

## Examples

### Creating a repository for restaurants
User says: "Create a repository for restaurants"

1. Define `RestaurantRepositoryProtocol` in Domain layer
2. Implement `RestaurantRepositoryImpl` in Data layer with a remote data source and an in-memory cache
3. Create `RestaurantDTO` with `toDomain()` mapper
4. Add cache-first strategy for list endpoints
5. Result: Complete repository with protocol, implementation, DTO, and error mapping

### Adding SwiftData persistence
User says: "Add local persistence for user favorites"

1. Read `swiftdata-architecture`
2. Create `Favorite` as a SwiftData `@Model`; it is the domain model
3. Create a `@ModelActor actor` repository implementing the Domain protocol, created off the main actor
4. Add the Use Case that calls it; views read with `@Query`
5. Result: Offline-capable favorites with a single write point

## Related Skills

| If you need...              | Use                       |
|-----------------------------|---------------------------|
| Architecture patterns       | `/arc-swift-architecture` |
| Testing data layer          | `/arc-tdd-patterns`       |
| Presentation layer          | `/arc-presentation-layer` |
| Code quality standards      | `/arc-quality-standards`  |
