## Introduction

Solid applications [[SOLID-PROTOCOL]] read and write RDF data [[RDF11-CONCEPTS]] hosted on decentralized Solid servers. While the Solid Protocol defines how clients interact with servers over HTTP, it does not prescribe how multiple clients reconcile concurrent or offline modifications to the same RDF resources.

A [=local-first=] architecture [[LOCAL-FIRST]] allows applications to operate against a local replica of user data and synchronize changes asynchronously in the background. To support this workflow without requiring server-side extensions, this specification defines an opt-in, client-to-client [=CRDT=] mechanism represented directly as RDF triples co-located in the [=authoritative document=] of each [=tracked resource=].

### Design Goals

This specification is guided by the following goals:

- **Server agnosticism**: All CRDT state is expressed as standard RDF triples and manipulated using standard Solid Protocol HTTP requests. No server-side CRDT support is required.
- **Interoperability with non-CRDT clients**: Canonical RDF triples describing a [=tracked resource=] remain directly readable and writable by Solid applications that do not implement this specification. Conforming [=clients=] detect and reconcile [=untracked changes=] made by such applications.
- **Minimal storage overhead for static resources**: Resources that are created and never modified do not require an operation log until their first update (see [](#inception-operations)).
- **Support for permanent deletion**: In contrast to append-only CRDT logs where historical data can never be erased, this specification supports both [=soft deletion=] and [=permanent deletion=] via [=tombstones=] to accommodate user privacy requirements.

### Scope and Limitations

This specification is designed for asynchronous, multi-device [=local-first=] synchronization of structured RDF resources—such as personal productivity or domain-specific Solid applications—rather than real-time collaborative rich-text editing:

- **Property-level granularity**: Conflict resolution operates at the granularity of `(resource, property)` pairs and individual RDF terms. Literal values (such as long text fields) are treated as atomic values: concurrent edits to the same literal resolve via Last-Write-Wins rather than character-level merging. Because the operation history is retained, applications may optionally surface previous values to users for manual recovery.
- **Real-time delivery**: This specification defines how replicas reconcile state, not how changes are pushed or discovered. Applications requiring near-real-time updates can pair this specification with Solid Notifications or polling to trigger synchronization when an [=authoritative document=] changes.

### Overview

When a [=client=] modifies a [=tracked resource=], it updates the resource's canonical RDF triples alongside a co-located [=metadata resource=] and one or more [=operations=] recording the change.

<aside class="example" title="A recipe resource before CRDT tracking">

```turtle
@prefix schema: <https://schema.org/> .

<#it> a schema:Recipe ;
  schema:name "Ramen" .
```

</aside>

A Solid application that does not implement this specification updates the recipe's name by replacing the triple directly:

<aside class="example" title="Updating a recipe without CRDTs">

```n3
@prefix solid: <http://www.w3.org/ns/solid/terms#> .
@prefix schema: <https://schema.org/> .

_:patch a solid:InsertDeletePatch ;
  solid:deletes {
    <#it> schema:name "Ramen" .
  } ;
  solid:inserts {
    <#it> schema:name "Tonkotsu Ramen" .
  } .
```

</aside>

A [=client=] implementing this specification performs the same update to the canonical triple while also updating the [=metadata resource=] and recording a `crdt:SetPropertyOperation`:

<aside class="example" title="Updating a recipe with CRDTs">

```n3
@prefix solid: <http://www.w3.org/ns/solid/terms#> .
@prefix schema: <https://schema.org/> .
@prefix crdt: <http://www.w3.org/ns/solid/crdt#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

_:patch a solid:InsertDeletePatch ;
  solid:deletes {
    <#it> schema:name "Ramen" .
    <#it-metadata> crdt:updatedAt "2026-11-27T11:00:00.000Z"^^xsd:dateTime .
  } ;
  solid:inserts {
    <#it> schema:name "Tonkotsu Ramen" .
    <#it-metadata> crdt:updatedAt "2026-11-27T12:00:00.000Z"^^xsd:dateTime .

    <#it-operation-bc319ef7a91463e6b858974c806b3b54>
      a crdt:SetPropertyOperation ;
      crdt:date "2026-11-27T12:00:00.000Z"^^xsd:dateTime ;
      crdt:property schema:name ;
      crdt:resource <#it> ;
      crdt:value "Tonkotsu Ramen" .
  } .
```

</aside>

<p class="note">
  For brevity, the update examples in this specification assume that earlier [=operations=] already exist for the [=tracked resource=] and therefore omit [=inception operations=]. When a [=managed property=] present on the [=tracked resource=] is not yet targeted by any `crdt:PropertyOperation`, [=clients=] also emit an [=inception operation=] for it as specified in <a href="#inception-operations"></a>.
</p>
