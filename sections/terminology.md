## Terminology

This specification uses the following terms:

<dl>
  <dt><dfn data-lt="CRDT|CRDTs">CRDT</dfn></dt>
  <dd>
    Conflict-free Replicated Data Type: a data structure that enables replicas in a distributed system to be updated independently and merged deterministically without coordination [[?LOCAL-FIRST]].
  </dd>

  <dt><dfn data-lt="local-first">Local-first</dfn></dt>
  <dd>
    A software architecture in which applications operate primarily on local data replicas—enabling offline use—and synchronize changes asynchronously with remote replicas [[?LOCAL-FIRST]].
  </dd>

  <dt><dfn data-lt="authoritative document|authoritative documents">Authoritative document</dfn></dt>
  <dd>
    The Solid RDF resource [[!SOLID-PROTOCOL]] (document IRI, excluding any fragment identifier) that contains the canonical RDF statements describing a [=tracked resource=].
  </dd>

  <dt><dfn data-lt="tracked resource|tracked resources">Tracked resource</dfn></dt>
  <dd>
    An RDF resource [[!RDF11-CONCEPTS]] identified by an IRI whose state is synchronized according to this specification via an associated [=metadata resource=] and [=operations=] within its [=authoritative document=].
  </dd>

  <dt><dfn data-lt="metadata resource|metadata resources">Metadata resource</dfn></dt>
  <dd>
    An RDF resource of type `crdt:Metadata` that records lifecycle timestamps for a single [=tracked resource=], as specified in <a href="#metadata"></a>.
  </dd>

  <dt><dfn data-lt="operation|operations">Operation</dfn></dt>
  <dd>
    An RDF resource of a concrete subclass of `crdt:Operation` that represents a single timestamped mutation applied to a [=tracked resource=], as specified in <a href="#operations"></a>.
  </dd>

  <dt><dfn data-lt="tombstone|tombstones">Tombstone</dfn></dt>
  <dd>
    An RDF resource of type `crdt:Tombstone` left in an [=authoritative document=] to indicate that a [=tracked resource=] has undergone [=permanent deletion=], as specified in <a href="#permanent-deletions"></a>.
  </dd>

  <dt><dfn data-lt="soft deletion|soft deletions|soft-deleted|soft-deleting">Soft deletion</dfn></dt>
  <dd>
    Marking a [=tracked resource=] as deleted via a `crdt:DeleteOperation` while retaining its RDF triples, [=metadata resource=], and [=operation=] history so that it may later be restored.
  </dd>

  <dt><dfn data-lt="permanent deletion|permanent deletions|permanently deleted">Permanent deletion</dfn></dt>
  <dd>
    Removing all RDF triples of a [=tracked resource=], its [=metadata resource=], and its [=operations=] from the [=authoritative document=] and recording a [=tombstone=] in their place.
  </dd>

  <dt><dfn data-lt="inception operation|inception operations">Inception operation</dfn></dt>
  <dd>
    A `crdt:SetPropertyOperation` generated upon the first [=operation=] on a [=tracked resource=] to record the initial values of a property at `crdt:createdAt`, as specified in <a href="#inception-operations"></a>.
  </dd>

  <dt><dfn data-lt="untracked change|untracked changes">Untracked change</dfn></dt>
  <dd>
    A modification to a [=tracked resource=]'s canonical RDF triples made without recording corresponding [=operations=], typically by a Solid application that does not implement this specification.
  </dd>
</dl>
