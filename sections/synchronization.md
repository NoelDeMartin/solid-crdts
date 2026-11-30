## Synchronization

There are many ways to implement [=CRDTs=], but this spec uses a simple Last-Write-Wins mechanism (LWW) applied per resource/property pair. This comes with some tradeoffs, like the fact that we have to rely on local device clocks, or the good will of all the clients. However, given the intended use-cases, it is definitely good enough.

With that, the basic synchronization mechanism is straightforward. It consists of sorting operations by timestamp and replaying them from the beginning to reach the final state:

- [SetPropertyOperation](#setpropertyoperation) and [UnsetPropertyOperation](#unsetpropertyoperation) act as resets for the resource/property pair, replacing or clearing all previous values for that property.
- [AddPropertyOperation](#addpropertyoperation) and [RemovePropertyOperation](#removepropertyoperation) act incrementally on individual values on top of the latest reset operation, preserving other values for that property.
- [DeleteOperation](#deleteoperation) and [RestoreOperation](#restoreoperation) are resolved per resource, where the latest lifecycle operation determines whether `crdt:deletedAt` is set on the resource's [Metadata](#metadata) to indicate that a resource is soft-deleted.

### Inception operations

In order to reduce data overhead, the first time a resource is created we should only include the [Metadata](#metadata) resource and no operations. This means that resources that are never updated won't need to write any operations in the document.

However, on the first update, we should write the operations for the new updates, as well as one [SetPropertyOperation](#setpropertyoperation) for each initial property (including all of its initial values), using the `crdt:createdAt` value for their dates. These are called the "inception operations".

### Backfilling untracked changes

As mentioned in the abstract, one explicit goal of this spec is to remain interoperable with applications that don't use CRDTs. In order to do that, each local-first participant should make sure to backfill any missing operations for changes that have been caused without leaving any trace.

Untracked changes can be detected by comparing the values of all properties produced after applying the operation algorithm in the document against the actual values present in the canonical resource, and emitting operations to reconcile any differences.

### Tie-breaks

When two operations have the exact same timestamp, sort them alphabetically using their urls.
