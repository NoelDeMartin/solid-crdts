## Metadata

Besides [](#operations), CRDTs also hold a single `Metadata` resource in the same document as the resource it describes. It tracks when a resource was created, last updated, and when [soft-deleted](#soft-deletions):

<aside class="example" title="A recipe with CRDT metadata">

```turtle
@prefix schema: <https://schema.org/>.
@prefix crdt: <http://www.w3.org/ns/solid/crdt#>.
@prefix xsd: <http://www.w3.org/2001/XMLSchema#>.

<#it> a schema:Recipe ;
  schema:name "Ramen" .

<#it-metadata> a crdt:Metadata ;
  crdt:resource <#it> ;
  crdt:createdAt "2026-11-27T10:00:00Z"^^xsd:dateTime ;
  crdt:updatedAt "2026-11-27T12:00:00Z"^^xsd:dateTime .
```

</aside>

Whenever operations are applied or synchronized, `crdt:updatedAt` should be updated to equal the date of the last known operation for that resource.
