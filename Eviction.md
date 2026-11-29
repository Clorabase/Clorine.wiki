Clorine uses separate capacity policies for memory and disk. Both tiers use **approximate LRU (Least Recently Used)** eviction. Eviction from one tier does not automatically delete an entry from the other.

## 1. Capacity Model

| Tier | Capacity Accounting | Eviction |
|---|---|---|
| L1 Memory | Serialized POJO payloads + standalone reservation | Oldest-observed POJO entries |
| L2 Disk | POJO `.clor` files + `standalone.clor` | Oldest eligible POJO files |

Memory accounting uses serialized payload sizes, not actual JVM heap measurements.

`CacheConfig` accepts capacities in KiB, with 1 KiB = 1,024 bytes.

## 2. L1 Memory Eviction

### How It Works

Clorine tracks approximate access recency:

1. A successful POJO `put()` inserts an L1 entry when it fits.
2. A successful L1 `get()` updates its access timestamp.
3. When capacity is exceeded, the least-recently-used observed candidates are selected.
4. Entries are removed until memory usage is within the configured limit.

The implementation uses:
- Concurrent lookup index.
- Bounded eviction-candidate window.
- Access ticks for recency tracking.

Recency is approximate because concurrent reads can race while publishing access timestamps.

### What Happens After Eviction?

If the POJO has a valid disk copy:

- Its L1 object reference is removed.
- Its disk file remains available.
- A later `get()` reloads the object from disk.

If no disk copy exists:

- The entry is removed from memory.
- A later `get()` returns `null`.

## 3. Standalone Data and Memory

Standalone values and maps share one global in-memory map.

Its serialized size is reserved from the memory budget before POJO L1 entries use the remaining capacity.

Unlike POJOs, standalone keys are not independently LRU-evicted.

If the complete standalone map exceeds its memory reservation, the standalone `put()` fails with `CacheException`.

## 4. L2 Disk Eviction

### How Recency Is Tracked

Disk recency is based on `.clor` file modification times.

- Successful POJO writes update modification time.
- Successful disk reads refresh modification time.
- Read-time refreshes are limited to once per key per 60 seconds.
- When disk capacity is exceeded, the oldest eligible files are deleted.

Clorine uses a bounded candidate window and rescans the entries directory when necessary.

### What Gets Deleted?

Disk eviction removes POJO files from:

```text
cache-data/entries/
```

It does not directly remove an existing L1 object.

The root-level `standalone.clor` file contributes to disk usage but is not an ordinary POJO eviction candidate.

If the standalone snapshot cannot fit the configured disk capacity, the standalone write is rejected.

## 5. Where Does an Entry Go?

POJO storage depends on available capacity:

| Fits in L1 | Fits in L2 | Result |
|---|---|---|
| Yes | Yes | Memory + disk |
| No | Yes | Disk only |
| Yes | No | Memory only |
| No | No | `put()` fails |

Memory-only caches have no disk fallback.

Standalone data follows different rules: its complete global map must fit the standalone memory reservation and, in disk-backed mode, the disk capacity.

## 6. Explicit Removal

Eviction is automatic. Applications can also explicitly remove entries.

### Remove One Key

```java
cache.remove("user:42");
```

- Removes the key from memory immediately.
- Queues deletion of its POJO disk file.
- For standalone data, creates and persists a replacement global snapshot.
- Deletes `standalone.clor` when the last standalone key is removed.

A subsequent lookup must not return the removed value while disk deletion is pending.

### Clear Everything

```java
cache.clear();
```

`clear()` empties in-memory state and queues removal of persisted entries, including the standalone snapshot.

Operations submitted after `clear()` can still be stored normally.

### Wait for Removal

```java
cache.remove("user:42");

cache.flushAsync().get();
```

Use `flushAsync()` when disk completion and asynchronous error reporting matter.

## 7. No TTL Expiration

Clorine v2 does not implement TTL-based expiration.

Entries remain until they are:

- Replaced.
- Explicitly removed.
- Invalidated as corrupt.
- Evicted because of capacity limits.

## 8. Quick Reference

| Requirement | Method |
|---|---|
| Remove one entry | `remove(key)` |
| Remove everything | `clear()` |
| Wait for disk operations | `flushAsync().get()` |
| Close cache resources | `close()` |
| Create memory-only cache | `Clorine.createMemoryOnly()` |
