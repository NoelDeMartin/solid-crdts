## Metadata

Each [=tracked resource=] MUST have exactly one associated [=metadata resource=] stored in its [=authoritative document=]. A [=metadata resource=] records lifecycle timestamps for the [=tracked resource=], including creation, last modification, and [=soft deletion=].

### Data Model

A [=metadata resource=] MUST be an RDF resource identified by an IRI within the [=authoritative document=] and MUST satisfy the following constraints:

| Property         | Requirement | Cardinality | Value Type                        | Description                                                                                                                                                     |
| ---------------- | ----------- | ----------- | --------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `rdf:type`       | MUST        | 1           | `crdt:Metadata`                   | Identifies the resource as CRDT metadata.                                                                                                                       |
| `crdt:resource`  | MUST        | 1           | IRI                               | The IRI of the [=tracked resource=] described by this metadata.                                                                                                 |
| `crdt:createdAt` | MUST        | 1           | `xsd:dateTime` [[!XMLSCHEMA11-2]] | Timestamp indicating when the [=tracked resource=] was created.                                                                                                 |
| `crdt:updatedAt` | MUST        | 1           | `xsd:dateTime` [[!XMLSCHEMA11-2]] | Timestamp of the most recent [=operation=] applied to the [=tracked resource=], or equal to `crdt:createdAt` if no [=operations=] exist.                        |
| `crdt:deletedAt` | Conditional | 0..1        | `xsd:dateTime` [[!XMLSCHEMA11-2]] | Timestamp indicating when the [=tracked resource=] was [=soft-deleted=]. MUST be present if and only if the [=tracked resource=] is currently [=soft-deleted=]. |

All `xsd:dateTime` literals MUST include an explicit timezone offset (such as UTC, denoted by `Z`) to ensure unambiguous chronological comparison across [=clients=].

<aside class="example" title="A tracked recipe resource with CRDT metadata">

```turtle
@prefix schema: <https://schema.org/> .
@prefix crdt: <http://www.w3.org/ns/solid/crdt#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

<#it> a schema:Recipe ;
  schema:name "Ramen" .

<#it-metadata> a crdt:Metadata ;
  crdt:resource <#it> ;
  crdt:createdAt "2026-11-27T10:00:00.000Z"^^xsd:dateTime ;
  crdt:updatedAt "2026-11-27T10:00:00.000Z"^^xsd:dateTime .
```

</aside>

### Locating and Updating Metadata

[=Clients=] MUST locate a [=tracked resource=]'s [=metadata resource=] by matching triples of the form `?metadata rdf:type crdt:Metadata ; crdt:resource <tracked-resource>` within the [=authoritative document=]. [=Clients=] MUST NOT assume a specific fragment identifier convention (such as `#it-metadata`) when reading metadata written by other [=clients=].

Whenever [=operations=] are applied or synchronized for a [=tracked resource=], the [=client=] MUST update `crdt:updatedAt` on the [=metadata resource=] to equal the `crdt:date` of the latest [=operation=] for that [=tracked resource=]. If no [=operations=] exist for the [=tracked resource=], `crdt:updatedAt` MUST remain equal to `crdt:createdAt`.

If a [=client=] receives an [=operation=] whose `crdt:date` precedes the `crdt:createdAt` of the [=metadata resource=] (for example, because another [=client=] created the [=tracked resource=] independently with an earlier timestamp), the [=client=] MAY set `crdt:createdAt` to that `crdt:date`.
