# Abraxas guides

Abraxas is an embedded, .NET-native recordbase for applications that maintain substantial local repositories of structured data. It persists ordinary .NET objects and reads back complete objects or selected values. Asset and engineering repositories, analysis datasets, and legal or technical reference libraries are examples—not industry boundaries. Smaller application-data uses fit too. These guides cover the open-source edition.

Start with [Getting started](Getting-started), then read [Queries and indexes](Queries-and-indexes). The other guides cover the controls and operational details you need as the application grows.

## Guides

- [Getting started](Getting-started) — Open a RecordBase and store ordinary objects without persistence attributes or an identity property.
- [Queries and indexes](Queries-and-indexes) — Conditions, property paths, optional indexes, text profiles, parameters, and deferred bindings.
- [Object shapes and hydration](Object-shapes-and-hydration) — Member selection, exclusions, aliases, activation hooks, and compatibility diagnostics.
- [Binary readers and codecs](Binary-readers-and-codecs) — Selective reads, alternative hydration shapes, borrowed data, custom bytes, and codecs.
- [Performance and threading](Performance-and-threading) — Execution diagnostics, allocation-conscious access, concurrency, and durability policies.
- [Maintenance and recovery](Maintenance-and-recovery) — Maintenance, compaction, relocation, backups, restore, and recovery boundaries.
- [Open-source edition](Open-source-edition) — Structural capacity, record-identity exhaustion, and edition exclusions.
- [Design and use cases](Design-and-use-cases) — The object-first approach, useful workloads, and the components underneath.

## Example conventions

Examples that use `customers` or `id` continue from the first-record example in [Getting started](Getting-started). They demonstrate individual API operations, not a requirement to configure every feature before storing the first record.

Read the [threading and durability guidance](Performance-and-threading#threading-and-durability) and [OSS limits](Open-source-edition) before choosing the deployment and write policy.
