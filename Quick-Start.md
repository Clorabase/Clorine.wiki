Clorine is a Java cache with a bounded in-memory LRU tier and an optional disk-backed tier. It supports reflected POJOs as well as standalone values and `Map<String, Object>` data.

By the end of this guide, you'll be able to:
* Create a disk-backed or memory-only cache.
* Store and retrieve POJOs.
* Store scalars such as `Integer`, `Boolean`, and `String` directly.
* Store and retrieve `Map<String, Object>` values.
* Wait for pending disk operations and close the cache cleanly.
### 1. Add Clorine to a Gradle project

### 2. Create a cache
Use `Clorine.create(File)` for a disk-backed cache:
```java
import com.clorabase.clorine.Cache;
import com.clorabase.clorine.CacheConfig;
import com.clorabase.clorine.Clorine;

import java.io.File;

Cache cache = Clorine.create(new File("cache-data"));
```
For a production application, configure capacity explicitly. `CacheConfig` values are expressed in KB units (each unit is converted using 1,024 bytes):
```java
CacheConfig config = new CacheConfig(
    10 * 1024L,  // 10 MiB memory capacity
    100 * 1024L  // 100 MiB disk capacity
);

Cache cache = Clorine.create(new File("cache-data"), config);
```
The third `CacheConfig` argument controls the maximum number of queued disk operations:
```java
CacheConfig config = new CacheConfig(
    10 * 1024L,
    100 * 1024L,
    1024
);
```

### 3. Store and retrieve a POJO
A model must be a public, concrete class with a public no-argument constructor. Persisted fields may be private or inherited, but must use supported field types and cannot be `final`.
```java
public final class User {
    private String name;
    private int age;
    private boolean active;

    public User() {
    }

    public User(String name, int age, boolean active) {
        this.name = name;
        this.age = age;
        this.active = active;
    }

    public String getName() {
        return name;
    }
}
```
Store it with a key and retrieve it using the same model class:
```java
cache.put("user:42", new User("Ada", 37, true));

User user = cache.get("user:42", User.class);
if (user != null) {
    System.out.println(user.getName());
}
```
Clorine serializes supported fields when `put()` is called. Mutating a POJO after `put()` does not update the persisted snapshot; call `put()` again after changing the model.
### 4. Store standalone values
You do not need a wrapper class for simple values:
```java
cache.put("version", 5);
cache.put("feature:enabled", true);
cache.put("app:name", "Clorine");
cache.put("timeout:millis", 3_000L);

Integer version = cache.get("version", Integer.class);
Boolean enabled = cache.get("feature:enabled", Boolean.class);
String appName = cache.get("app:name", String.class);
```
A missing key returns `null`. Use wrapper types such as `Integer` when a key may be absent, rather than immediately unboxing to a primitive.

### 5. Store a map
Maps must use `String` keys. Their values may be `null`, nested string-keyed maps, or supported standalone scalar/array values.
```java
import java.util.HashMap;
import java.util.Map;

Map<String, Object> settings = new HashMap<>();
settings.put("theme", "dark");
settings.put("retryCount", 3);
settings.put("notifications", true);
settings.put("lastUser", null);

cache.put("settings", settings);

@SuppressWarnings("unchecked")
Map<String, Object> restored =
        (Map<String, Object>) cache.get("settings", Map.class);

String theme = (String) restored.get("theme");
```
Clorine copies maps and arrays when storing and retrieving standalone values. Changing `settings` after `put()`, or changing `restored`, does not mutate Clorine's cached map.
See Supported Datatypes for the full allow-list and limits.
### 6. Use asynchronous reads and flush writes
`getAsync()` returns a `Future`. POJO disk reads are performed by the cache worker; standalone values are already in the in-memory global map and are returned using a completed future.
```java
User user = cache.getAsync("user:42", User.class).get();
Integer version = cache.getAsync("version", Integer.class).get();
```
Disk-backed writes are queued. Use `flushAsync()` when the application needs to wait until all disk operations submitted before that call have completed:
```java
cache.flushAsync().get();
```
`Future.get()` can throw `InterruptedException` or `ExecutionException`; handle these using your application's normal error policy. A failed asynchronous disk operation is reported through the flush future.

### 7. Use a memory-only cache
For data that does not need to survive process restarts:
```java
Cache memoryCache = Clorine.createMemoryOnly();
```
Or supply a configuration:
```java
Cache memoryCache = Clorine.createMemoryOnly(
    new CacheConfig(1024, 1)
);
```
A memory-only cache has no disk worker or persistence fallback. Entries larger than the available memory capacity are rejected, and entries may disappear when evicted from L1.

### 8. Remove entries and close the cache
```java
cache.remove("user:42"); // remove one key
cache.clear();            // remove every key
cache.close();            // stop accepting work and finish queued disk operations
```
A disk-backed cache can be used with try-with-resources:
```java
try (Cache cache = Clorine.create(new File("cache-data"), config)) {
    cache.put("version", 5);
    cache.flushAsync().get();
}
```
`close()` does not delete cache data. It shuts down the worker and waits for pending operations and active readers. Call `flushAsync().get()` before closing when you need to observe failures from queued writes.