## Deletions

This specification supports two deletion mechanisms: [=permanent deletion=] using [=tombstones=] and [=soft deletion=] using lifecycle [=operations=].

### Permanent Deletions

In order to comply with user privacy expectations and data erasure requirements in Solid [[!SOLID-PROTOCOL]], [=clients=] MAY support [=permanent deletion=] of [=tracked resources=].

When performing a [=permanent deletion=] of a [=tracked resource=], a [=client=] MUST:

1. Remove all RDF triples in the [=authoritative document=] whose subject is the [=tracked resource=].
2. Remove all RDF triples belonging to the resource's [=metadata resource=].
3. Remove all RDF triples belonging to all [=operations=] targeting the [=tracked resource=].
4. Write a [=tombstone=] resource in the [=authoritative document=].

A [=client=] SHOULD NOT delete the [=authoritative document=] via HTTP `DELETE` to perform a [=permanent deletion=]; doing so prevents other [=clients=] from distinguishing a deleted resource from one that never existed, which can cause offline replicas to inadvertently recreate the resource during synchronization.

A [=tombstone=] MUST be an RDF resource identified by an IRI within the [=authoritative document=] and MUST satisfy the following constraints:

| Property         | Requirement | Cardinality | Value Type                        | Description                                                    |
| ---------------- | ----------- | ----------- | --------------------------------- | -------------------------------------------------------------- |
| `rdf:type`       | MUST        | 1           | `crdt:Tombstone`                  | Identifies the resource as a deletion tombstone.               |
| `crdt:resource`  | MUST        | 1           | IRI                               | The IRI of the [=permanently deleted=] resource.               |
| `crdt:deletedAt` | MUST        | 1           | `xsd:dateTime` [[!XMLSCHEMA11-2]] | Timestamp indicating when the [=permanent deletion=] occurred. |

[=Clients=] MUST locate [=tombstones=] by matching triples of the form `?tombstone rdf:type crdt:Tombstone ; crdt:resource <tracked-resource>` rather than assuming a specific fragment naming convention.

<aside class="example" title="A tombstone left after permanently deleting a recipe">

```turtle
@prefix crdt: <http://www.w3.org/ns/solid/crdt#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

<#it-tombstone> a crdt:Tombstone ;
  crdt:resource <#it> ;
  crdt:deletedAt "2026-11-27T14:00:00.000Z"^^xsd:dateTime .
```

</aside>

### Soft Deletions

When performing a [=soft deletion=] of a [=tracked resource=], a [=client=] MUST:

1. Retain the [=tracked resource=]'s RDF triples, [=metadata resource=], and [=operation=] history in the [=authoritative document=].
2. Record a `crdt:DeleteOperation` targeting the [=tracked resource=] with `crdt:date` set to the deletion timestamp.
3. Set `crdt:deletedAt` on the [=metadata resource=] to the `crdt:date` of the `crdt:DeleteOperation` and update `crdt:updatedAt` accordingly.

When restoring a [=soft-deleted=] resource, a [=client=] MUST:

1. Record a `crdt:RestoreOperation` targeting the [=tracked resource=] with `crdt:date` set to the restoration timestamp.
2. Remove the `crdt:deletedAt` triple from the [=metadata resource=] and update `crdt:updatedAt` accordingly.

<aside class="example" title="Soft-deleting a recipe with crdt:DeleteOperation">

```n3
@prefix solid: <http://www.w3.org/ns/solid/terms#> .
@prefix crdt: <http://www.w3.org/ns/solid/crdt#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

_:patch a solid:InsertDeletePatch ;
  solid:deletes {
    <#it-metadata> crdt:updatedAt "2026-11-27T12:00:00.000Z"^^xsd:dateTime .
  } ;
  solid:inserts {
    <#it-metadata>
      crdt:updatedAt "2026-11-27T14:00:00.000Z"^^xsd:dateTime ;
      crdt:deletedAt "2026-11-27T14:00:00.000Z"^^xsd:dateTime .

    <#it-operation-9d28a6a72ab09ca612bf8ac955acc29d>
      a crdt:DeleteOperation ;
      crdt:date "2026-11-27T14:00:00.000Z"^^xsd:dateTime ;
      crdt:resource <#it> .
  } .
```

</aside>
