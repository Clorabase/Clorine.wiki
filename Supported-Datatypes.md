Clorine supports two serialization paths:

1. **StandaloneCodec** — standalone values and `Map<String, Object>`.
2. **PayloadCodec** — reflected POJO fields.

A type supported as a standalone value is not necessarily supported as a POJO field.

## 1. Standalone Scalar Types

These values can be stored directly:

| Java Type | Example |
|---|---|
| `String` | `"Clorine"` |
| `Boolean` | `true` |
| `Integer` | `42` |
| `Long` | `42L` |
| `Float` | `0.5f` |
| `Double` | `0.5d` |
| `Short` | `(short) 7` |
| `Byte` | `(byte) 7` |
| `Character` | `'C'` |

### Example

```java
cache.put("version", 5);
cache.put("enabled", true);
cache.put("name", "Clorine");

Integer version = cache.get("version", Integer.class);
Boolean enabled = cache.get("enabled", Boolean.class);
String name = cache.get("name", String.class);
```

Primitive class tokens are also supported:

```java
int version = cache.get("version", int.class);
```

Wrapper classes are preferable when a missing key must be distinguished from a primitive default value.

## 2. Standalone Arrays

Supported one-dimensional arrays:

| Array Type |
|---|
| `byte[]` |
| `boolean[]` |
| `int[]` |
| `long[]` |
| `float[]` |
| `String[]` |

`String[]` elements may be `null`.

Arrays are copied on both `put()` and `get()`.

## 3. Map<String, Object>

Clorine supports nested string-keyed maps.

```java
Map<String, Object> data = new HashMap<>();

data.put("title", "Clorine");
data.put("count", 12);
data.put("visible", true);
data.put("optional", null);

data.put("tags", new String[] {"cache", "java"});

cache.put("metadata", data);

Map<String, Object> restored = (Map<String, Object>) cache.get("metadata", Map.class);
```

### Supported Map Values

- `null`
- Supported standalone scalars.
- Supported standalone arrays.
- Nested `Map<String, Object>` structures.

### Map Restrictions

- Keys must be non-null strings.
- Keys must be valid Unicode.
- Keys cannot exceed 1,024 UTF-8 bytes.
- Arbitrary POJOs, lists, and sets are not supported.

The top-level value passed to `cache.put()` cannot be `null`, although map values can be.

Maps and nested mutable values are defensively copied.

## 4. POJO Field Types

POJO models can contain only supported persisted field types.

### Scalar Fields

| Java Type | Primitive | Wrapper |
|---|---|---|
| `String` | — | Yes |
| `boolean` | Yes | `Boolean` |
| `int` | Yes | `Integer` |
| `long` | Yes | `Long` |
| `float` | Yes | `Float` |
| `byte` | Yes | `Byte` |

### Array Fields

| Supported Array |
|---|
| `String[]` |
| `boolean[]` |
| `int[]` |
| `long[]` |
| `float[]` |
| `byte[]` |

POJO arrays must be one-dimensional. Unlike standalone `String[]`, POJO `String[]` fields cannot contain null elements.

## 5. POJO Requirements

A model class must be:

- Public and concrete.
- Equipped with a public no-argument constructor.
- Built using supported persisted field types.

Field handling:

| Field Type | Behavior |
|---|---|
| Private instance | Supported |
| Inherited instance | Supported |
| Static | Ignored |
| Transient | Ignored |
| Synthetic | Ignored |
| Final persisted field | Rejected |
| Unsupported field | Rejected |
| Null reference field | Rejected |

Clorine caches field and constructor metadata per model class.

**Android note:** Preserve persisted field names when using R8/ProGuard. Renaming fields can make previously cached values incompatible.

## 6. Unsupported Types

The following are not supported by the current codecs:

- `List`, `Set`, and collections other than `Map<String, Object>`.
- Arbitrary nested POJO fields.
- `Date`, `UUID`, `BigDecimal`, enums, and custom standalone classes.
- `double[]`, `short[]`, and `char[]`.
- Multidimensional arrays.
- Unsupported POJO field types, including `Double`, `Short`, and `Character`.
- Non-string map keys.

Clorine does not use Java native object serialization as a fallback.

Unsupported values throw `CacheException`.

## 7. Serialization Limits

| Limit | Maximum |
|---|---:|
| Cache/map key length | 1,024 UTF-8 bytes |
| Encoded payload | 64 MiB |
| Standalone string | 16 MiB UTF-8 |
| Entries per map | 65,536 |
| Elements per array | 1,048,576 |
| Nested map depth | 32 |
| Persisted fields per POJO | 4,096 |

Configured cache capacities may be lower than these codec limits.

## 8. Copying Behavior

| Value | On `put()` | On `get()` |
|---|---|---|
| POJO | Encodes fields; retains reference in L1 | Returns cached reference on L1 hit |
| Scalar | Stores immutable value | Returns value |
| Array | Copies array | Returns copy |
| Map | Copies supported structure | Returns copy, including nested arrays/maps |

**Important:** POJOs are not deep-copied. Coordinate concurrent mutation yourself and call `put()` again to persist changes.