## Deletions

In a pure [=local-first=] context, it wouldn't be possible to delete any data. However, given the privacy concerns of Solid [[!SOLID-PROTOCOL]], we allow deleting data for good.

When deleting a resource permanently, all triples belonging to the resource, its [](#metadata), and all of its [](#operations) should be removed from the document. In order to signal that the resource has been removed (instead of seeing it as missing data that needs to be synchronized), we should leave a Tombstone behind:

<aside class="example" title="A deleted recipe leaving a tombstone behind">

```turtle
@prefix crdt: <http://www.w3.org/ns/solid/crdt#>.
@prefix xsd: <http://www.w3.org/2001/XMLSchema#>.

<#it-tombstone> a crdt:Tombstone ;
  crdt:resource <#it> ;
  crdt:deletedAt "2026-11-27T14:00:00Z"^^xsd:dateTime .
```

</aside>

### Soft deletions

The spec also supports soft-deletes, using a [DeleteOperation](#deleteoperation) and restoring them later with [RestoreOperation](#restoreoperation).

Soft-deleting a resource keeps its triples and operation history intact, and sets `crdt:deletedAt` on its [](#metadata) resource to the date of the `DeleteOperation`. Restoring the resource with a `RestoreOperation` removes `crdt:deletedAt` from its `Metadata`:

<aside class="example" title="Soft-deleting a recipe">

```sparql
PREFIX crdt: <http://www.w3.org/ns/solid/crdt#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

DELETE DATA {
  <#it-metadata> crdt:updatedAt "2026-11-27T12:00:00Z"^^xsd:dateTime .
} ;
INSERT DATA {
  <#it-metadata>
    crdt:updatedAt "2026-11-27T14:00:00Z"^^xsd:dateTime ;
    crdt:deletedAt "2026-11-27T14:00:00Z"^^xsd:dateTime .

  <#it-operation-2>
    a crdt:DeleteOperation ;
    crdt:date "2026-11-27T14:00:00Z"^^xsd:dateTime ;
    crdt:resource <#it> .
}
```

</aside>
