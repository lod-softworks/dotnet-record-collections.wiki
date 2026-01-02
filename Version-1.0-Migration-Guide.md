# Version 1.0 Release
The release of version 1.0 includes improvements in API design, equality comparison, and library extensibility.
While many of the changes were below the surface or additive, some breaking changes were introduced. The guide below will explain changes and provide directions on migrating.

## Changes since `0.4.0`

### Breaking changes (API surface)
- **`IReadOnlyRecordCollection` moved + reshaped**
  - In `0.4.0`, `IReadOnlyRecordCollection` lived under `System.Collections.Generic`.
  - Now, non-generic `IReadOnlyRecordCollection` is in `System.Collections` and includes a required `Comparer` property.
- **`IRecordCollectionComparer` contract changed**
  - In `0.4.0`, `IRecordCollectionComparer` required `GetHashCode(IReadOnlyRecordCollection? collection, int startingHash, out int rollovers)`.
  - Now it only requires `Equals(IReadOnlyRecordCollection? x, object? y)` (hashing is handled via the standard `IEqualityComparer` members).
  - Any custom comparer implementations must be updated.

### New features / additions (non-breaking)
- **New collection types (drop-in replacements)**
  - `System.Collections.Generic.RecordStack<T>` (inherits `Stack<T>`)
  - `System.Collections.Generic.RecordQueue<T>` (inherits `Queue<T>`)
- **LINQ-style creation helpers**
  - `System.Linq.RecordEnumerable` with extension methods:
    - `ToRecordList`, `ToRecordSet`, `ToRecordStack`, `ToRecordQueue`
    - `ToRecordDictionary(...)` overloads
- **Comparer configurability**
  - Per-instance: constructors on record collections accept `IRecordCollectionComparer`.
  - Global default comparer supported (see migration section for best practice per TFM).
- **Element cloning configurability**
  - Global element-clone behavior is now configurable (see migration section for best practice per TFM).
- **Target frameworks expanded**
  - Now multi-targeting: `netstandard2.0`, `net4.8`, `net8.0`, `net10.0`.

### Behavior changes (observable, not necessarily API-breaking)
- **Equality semantics are more correct**
  - Previously, equality could devolve to “same count + same hashcode” which is collision-prone.
  - Now, comparison uses **collection-type strategies** (ordered vs set vs dictionary) and enforces the record equality contract.
- **Hash code algorithm changed**
  - Hash codes are combined/mixed differently than earlier versions.

## Migration guide (from `0.4.0` → `1.0.0`)

### 1) Update namespaces for `IReadOnlyRecordCollection`
- If you reference the *non-generic* `IReadOnlyRecordCollection`, update imports:
  - **Before**: `using System.Collections.Generic;`
  - **After**: `using System.Collections;`
- Generic `IReadOnlyRecordCollection<T>` remains in `System.Collections.Generic`.

### 2) Update custom `IRecordCollectionComparer` implementations
If you implemented a custom comparer:
- Remove the old method:
  - `GetHashCode(IReadOnlyRecordCollection? collection, int startingHash, out int rollovers)`
- Implement (or ensure you implement) the new minimum surface:
  - `bool Equals(IReadOnlyRecordCollection? x, object? y)`
  - plus the standard `IEqualityComparer` / `IEqualityComparer<IReadOnlyRecordCollection>` `GetHashCode(...)` members.

### 3) Configure custom comparers if desired
- **.NET 6+**
  - Prefer: `System.Collections.IReadOnlyRecordCollection.DefaultComparer = new MyComparer();`
- **.NET Framework 4.8 / .NET Standard 2.0**
  - Use: `System.Collections.RecordCollectionComparer.Default = new MyComparer();`

### 4) Customize collection cloning behaviors if desired
- **.NET 6+**
  - Prefer: `System.Collections.IReadOnlyRecordCollection.ElementCloner = obj => /* your clone logic */;`
- **.NET Framework 4.8 / .NET Standard 2.0**
  - Use: `System.Collections.RecordCollectionCloner.ElementCloner = obj => /* your clone logic */;`

### 5) Validate behavior changes
After upgrading, re-run tests focusing on:
- Records containing collections comparing equal across instances with identical contents.
- Ordered vs unordered behavior:
  - Lists/queues/stacks are ordered
  - sets are order-insensitive
  - dictionaries compare by key/value entries
