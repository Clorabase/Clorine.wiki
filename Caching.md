# Caching

Clorine provides two storage paths behind a single `Cache` API:

- **POJO caching:** Reflection-based serialization with L1 memory and L2 disk storage.
- **Standalone caching:** Direct storage of supported values and `Map<String, Object>`.

## Storage Architecture

| Data Type | Memory | Disk |
|---|---|---|
| POJO | L1 object reference | Individual `.clor` file |
| Standalone values | Global in-memory map | `standalone.clor` |
| `Map<String, Object>` | Same global map | Same `standalone.clor` |

A cache key can belong to only one storage category at a time.

## 1. Adding Data

### POJO

```java
cache.put("user:42", new User("Rahil", 22));
```

POJOs use Clorine's reflection-based `PayloadCodec`.

Requirements:
- Public, concrete model class.
- Public no-argument constructor.
- Supported persisted field types.
- No persisted `final` fields.

Private and inherited fields are supported. Static, transient, and synthetic fields are ignored.

### Standalone Values

No wrapper model is required.

```java
cache.put("version", 5);
cache.put("enabled", true);
cache.put("name", "Clorine");
cache.put("timeout", 3000L);
```

### Maps

```java
Map<String, Object> settings = new HashMap<>();

settings.put("theme", "dark");
settings.put("notifications", true);
settings.put("retryCount", 3);

cache.put("settings", settings);
```

Nested string-keyed maps are supported.

Map values can also contain supported scalars, arrays, and `null`.

## 2. How `put()` Works Internally

### POJO Write Pipeline

1. Validate the key, model, constructor, and field types.
2. Serialize fields using `PayloadCodec`.
3. Check available memory and disk capacity.
4. Accept the required disk operation into the bounded worker queue.
5. Publish the new in-memory state.
6. Apply eviction if a capacity limit is exceeded.

Serialization and validation errors are reported synchronously.

Disk errors occurring after queue acceptance are reported through `flushAsync()`.

### Standalone Write Pipeline

1. Validate the standalone value.
2. Make defensive copies of mutable data.
3. Build a replacement global map.
4. Serialize the complete map.
5. Check memory and disk capacity.
6. Queue the `standalone.clor` snapshot.
7. Publish the replacement map.

**Important:** Every standalone `put()` rewrites the complete standalone snapshot, not just the modified key.

## 3. Retrieving Data

### POJO

```java
User user = cache.get("user:42", User.class);
```

### Standalone Value

```java
Integer version = cache.get("version", Integer.class);
Boolean enabled = cache.get("enabled", Boolean.class);
```

### Map

```java
Map<String, Object> settings = (Map<String, Object>) cache.get("settings", Map.class);
```

A missing key returns `null`. Type mismatches throw `CacheException`.

## 4. How `get()` Works Internally

### POJO Read Pipeline

1. Check the L1 lookup index.
2. Return the object immediately on an L1 hit.
3. On a miss, resolve the key's disk state.
4. Read and validate the `.clor` file.
5. Verify its embedded key and checksum.
6. Reconstruct the object using its public no-argument constructor.
7. Promote it into L1 if capacity permits.

POJO files are loaded lazily rather than deserialized during startup.

### Standalone Read Pipeline

Standalone data follows a simpler path:

1. The global `standalone.clor` file is loaded during disk-backed cache initialization.
2. Its contents remain in the global in-memory map.
3. Reads retrieve values directly from that map.
4. Mutable values are returned as defensive copies.

## 5. Asynchronous Operations

```java
Future<User> future = cache.getAsync("user:42", User.class);

User user = future.get();
```

`getAsync()` is particularly useful for POJO disk reads.

- L1 hits return completed futures.
- Standalone reads return completed futures.
- POJO disk reads are scheduled on the worker queue.

The worker queue is bounded. Queue saturation is reported through `CacheException`.

## 6. Disk Structure

A disk-backed cache uses this structure:

```text
cache-data/
├── standalone.clor
├── entries/
│   ├── <sha256-key>.clor
│   └── ...
└── temporary/
```

- `standalone.clor` stores all standalone data.
- `entries/` stores individual POJO entries.
- POJO filenames use SHA-256 hashes of cache keys.
- The original key is embedded in each file.
- Writes use temporary files and atomic replacement where supported.

## 7. Thread Safety

- Public cache operations support concurrent access.
- Disk mutations use one ordered worker.
- Consistency is scoped to one cache instance in one process.
- Multiple processes or independent instances sharing the same directory are not supported.
- POJOs are stored by reference in L1.
- Maps and arrays are defensively copied on insertion and retrieval.

**Important:** If you modify a cached POJO, call `put()` again to persist its updated state.

```java
User user = cache.get("user:42", User.class);

user.setName("Updated Name");

cache.put("user:42", user);
cache.flushAsync().get();
```

## 8. Waiting for Persistence

```java
cache.put("user:42", user);

cache.flushAsync().get();
```

`flushAsync()` waits for disk operations submitted before the flush call and reports asynchronous failures.

## 9. Switching Key Categories

To change a key from POJO to standalone data, or vice versa, remove it and wait for persistence:

```java
cache.remove("shared:key");
cache.flushAsync().get();

cache.put("shared:key", 5);
```

This prevents an older disk representation from resurfacing.