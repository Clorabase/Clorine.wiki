## 1. Does Clorine store data only in memory?

No.

Clorine provides two modes:

- `Clorine.create(directory)` — memory + disk caching.
- `Clorine.createMemoryOnly()` — memory-only caching.

## 2. Does the cache survive application restarts?

Disk-backed caches reuse their supplied directory.

- Standalone data is loaded from `standalone.clor` during initialization.
- POJO files are loaded lazily when requested.
- Memory-only caches do not survive process shutdown.

## 3. What is the difference between POJOs and standalone values?

**POJOs:**
- Use reflection-based serialization.
- Have individual `.clor` files.
- May be retained as object references in L1.

**Standalone values:**
- Can be stored directly without a model class.
- Share one global in-memory map.
- Persist together in `standalone.clor`.

See [Supported Datatypes](Supported-Datatypes).

## 4. Can I store primitive values directly?

Yes.

```java
cache.put("version", 5);
cache.put("enabled", true);

Integer version = cache.get("version", Integer.class);
Boolean enabled = cache.get("enabled", Boolean.class);
```

A missing key returns `null`.

## 5. Can I store nested maps?

Yes. Nested `Map<String, Object>` structures are supported.

Map values can contain supported scalars, arrays, nested maps, and `null`.

Lists, sets, and arbitrary objects are not supported.

## 6. Why does `get()` throw a type error?

Clorine does not automatically convert values between types.

Use the correct class:

```java
Integer version = cache.get("version", Integer.class);

@SuppressWarnings("unchecked")
Map<String, Object> settings =
        (Map<String, Object>) cache.get("settings", Map.class);
```

A key cannot simultaneously represent a POJO and standalone value.

To change categories:

```java
cache.remove("shared:key");
cache.flushAsync().get();

cache.put("shared:key", 5);
```

## 7. Are `put()` operations synchronous?

Validation, copying, and serialization happen on the calling thread.

In disk-backed mode, disk mutations are queued on a single worker.

`put()` returns after the operation is accepted and the logical in-memory state is published. It does not mean the disk write has completed.

## 8. When should I call `flushAsync()`?

When you need to wait for queued disk operations or detect asynchronous disk failures.

```java
cache.flushAsync().get();
```

It is especially important when reusing a key for another storage category after removal.

## 9. Does `close()` delete cache files?

No.

`close()` stops accepting operations, drains queued work, and releases worker resources.

Existing cache files remain available for a later cache instance.

## 10. What happens when memory or disk is full?

POJO entries can be stored in:

- Memory and disk.
- Disk only.
- Memory only.

If an entry fits neither tier, `put()` fails.

Standalone data follows different rules: the complete global map must fit its memory reservation and, in disk-backed mode, disk capacity.

Clorine does not independently LRU-evict standalone keys.

See [Eviction](Eviction).

## 11. Does Clorine use exact LRU?

No. Both tiers use approximate LRU.

- Memory recency uses access ticks.
- Disk recency uses `.clor` modification times.
- Disk read-time refreshes are throttled to once per key per 60 seconds.

## 12. Does Clorine support TTL?

No. Clorine r42 does not implement time-to-live expiration.

Entries remain until replaced, explicitly removed, invalidated, or evicted because of capacity limits.

## 13. What happens if a POJO file is corrupt?

Missing, invalid, truncated, wrong-key, checksum-invalid, or unsupported-version POJO files are treated as cache misses and discarded when possible.

An invalid global `standalone.clor` file causes disk-backed initialization to fail with `CacheException`.

## 14. Are POJOs copied?

No.

POJOs are stored by reference in L1.

If you modify a POJO, call `put()` again to persist the updated fields.

Standalone maps and arrays are defensively copied on insertion and retrieval.

## 15. Why are the default capacities so small?

The r42 source defines:

```java
DEFAULT_MEMORY_CAPACITY_KB = 10;
DEFAULT_DISK_CAPACITY_KB = 100;
```

The actual defaults are:

| Tier | Default |
|---|---:|
| Memory | 10 KiB |
| Disk | 100 KiB |

The constructor JavaDoc in the r42 archive incorrectly describes these as MiB.

For 10 MiB memory and 100 MiB disk, configure:

```java
CacheConfig config = new CacheConfig(
    10 * 1024L,
    100 * 1024L
);
```

## 16. Which Java version does Clorine require?

Use **JDK 21 or newer**.

The source uses Java 21 language/API features.

## 17. Can multiple processes share one cache directory?

No.

Thread safety and consistency are scoped to one `Cache` instance in one process.

Multiple independent instances or processes sharing the same directory are not supported.

## 18. Does `flushAsync()` guarantee power-loss durability?

No.

It waits for queued operations to complete and makes them visible to a reopened cache on the same machine.

It is not a transactional database durability guarantee and does not guarantee survival of power loss or operating-system crashes.

## 19. Where should I start?

Follow this reading order:

1. [Quick Start](Quick-Start)
2. [Caching](Caching)
3. [Eviction](Eviction)
4. [Supported Datatypes](Supported-Datatypes)

---

**More information:** [Clorine GitHub Repository](https://github.com/Clorabase/Clorine)