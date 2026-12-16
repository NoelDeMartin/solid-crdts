## Operations

State changes to a [=tracked resource=] are recorded as individual [=operations=]. Each [=operation=] is an immutable RDF description of a mutation applied to a [=tracked resource=] at a specific point in time.

### Storage and Co-location

A [=client=] MUST store all [=operations=] targeting a [=tracked resource=] in that resource's [=authoritative document=]. Co-locating [=operations=] with the [=tracked resource=] allows any [=client=] to retrieve the complete operation history by dereferencing a single Solid document.

[=Clients=] MUST locate [=operations=] for a [=tracked resource=] by matching `crdt:resource` triples within the [=authoritative document=] rather than relying on fragment naming conventions.

### Common Data Model

Every [=operation=] MUST be an RDF resource identified by an IRI within the [=authoritative document=] and MUST include the following properties:

| Property        | Requirement | Cardinality | Value Type                            | Description                                                    |
| --------------- | ----------- | ----------- | ------------------------------------- | -------------------------------------------------------------- |
| `rdf:type`      | MUST        | 1           | Concrete subclass of `crdt:Operation` | Identifies the kind of mutation (see [](#operation-types)).    |
| `crdt:resource` | MUST        | 1           | IRI                                   | The IRI of the [=tracked resource=] affected by the operation. |
| `crdt:date`     | MUST        | 1           | `xsd:dateTime` [[!XMLSCHEMA11-2]]     | Timestamp indicating when the operation was performed.         |

All `crdt:date` values MUST include an explicit timezone offset (such as UTC `Z`).

Operations whose type is a subclass of `crdt:PropertyOperation` MUST additionally include:

| Property        | Requirement | Cardinality | Value Type | Description                                  |
| --------------- | ----------- | ----------- | ---------- | -------------------------------------------- |
| `crdt:property` | MUST        | 1           | IRI        | The RDF predicate affected by the operation. |

The value of `crdt:property` MUST NOT be `rdf:type`. The types of a [=tracked resource=] are not part of the state recorded by [=operations=], so they are not tracked, merged, or backfilled.

Operations whose type is a subclass of `crdt:PropertyValueOperation` MUST additionally include:

| Property     | Requirement | Cardinality | Value Type                | Description                                          |
| ------------ | ----------- | ----------- | ------------------------- | ---------------------------------------------------- |
| `crdt:value` | MUST        | 1..*        | RDF Term (IRI or Literal) | One or more object values affected by the operation. |

Abstract classes in the CRDT vocabulary—`crdt:Operation`, `crdt:PropertyOperation`, and `crdt:PropertyValueOperation`—define the class hierarchy for vocabulary inference and MUST NOT be used as the sole `rdf:type` of a concrete [=operation=].

### Minting Operation IRIs

To enable deterministic deduplication when multiple [=clients=] independently derive identical [=operations=] (for example, during [](#inception-operations) or [](#backfilling-untracked-changes)), a [=client=] SHOULD mint each [=operation=] IRI using the [=authoritative document=] IRI with a fragment identifier of the form:

- `<resource-fragment>-operation-<md5>`, when the [=tracked resource=] IRI has a fragment identifier `<resource-fragment>`; or
- `operation-<md5>`, when the [=tracked resource=] IRI has no fragment identifier.

Here, `<md5>` is the lowercase hexadecimal MD5 digest [[!RFC1321]] of the canonical form of the [=operation=]'s identifying statements, which are those with these predicates:

1. `rdf:type`, with the concrete [=operation=] class.
2. `crdt:resource`.
3. `crdt:date`.
4. `crdt:property`, if the [=operation=] is a subclass of `crdt:PropertyOperation`.
5. Each `crdt:value`, if the [=operation=] is a subclass of `crdt:PropertyValueOperation`.

Other statements about the [=operation=] are left out, so that they never change its IRI. The subject of these statements is the [=operation=] IRI without its digest: the [=authoritative document=] IRI with the fragment identifier `<resource-fragment>-operation`, or `operation`, since the [=operation=]'s own IRI depends on the digest.

The canonical form of the statements is their canonical N-Quads, as produced by RDF Dataset Canonicalization [[!RDF-CANON]] and encoded in UTF-8.

<aside class="example" title="Hash input for a crdt:SetPropertyOperation">

For a `crdt:SetPropertyOperation` on `https://example.org/recipes/ramen#it` at `2026-11-27T12:00:00.000Z` setting `schema:recipeIngredient` to `"Hot Water"` and `"Instant Ramen Cup"`, the canonical form passed to MD5 is:

```
<https://example.org/recipes/ramen#it-operation> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.w3.org/ns/solid/crdt#SetPropertyOperation> .
<https://example.org/recipes/ramen#it-operation> <http://www.w3.org/ns/solid/crdt#date> "2026-11-27T12:00:00.000Z"^^<http://www.w3.org/2001/XMLSchema#dateTime> .
<https://example.org/recipes/ramen#it-operation> <http://www.w3.org/ns/solid/crdt#property> <https://schema.org/recipeIngredient> .
<https://example.org/recipes/ramen#it-operation> <http://www.w3.org/ns/solid/crdt#resource> <https://example.org/recipes/ramen#it> .
<https://example.org/recipes/ramen#it-operation> <http://www.w3.org/ns/solid/crdt#value> "Hot Water" .
<https://example.org/recipes/ramen#it-operation> <http://www.w3.org/ns/solid/crdt#value> "Instant Ramen Cup" .
```

This produces the operation IRI `https://example.org/recipes/ramen#it-operation-ef09d2579d26149f275b04f2de98ee35`.

</aside>

[=Clients=] MUST NOT parse [=operation=] IRIs to infer operation metadata; [=clients=] MUST read the RDF properties of the [=operation=] directly.

### Operation Types

This specification defines six concrete [=operation=] classes: four property operations and two resource lifecycle operations.

<p class="note">
  For brevity, the examples below assume that earlier [=operations=] already exist for the [=tracked resource=] and omit [=inception operations=] (see <a href="#inception-operations"></a>).
</p>

#### `crdt:SetPropertyOperation` {#setpropertyoperation}

A `crdt:SetPropertyOperation` replaces all triples of the [=tracked resource=] having the predicate specified by `crdt:property` with the values specified by `crdt:value`.

A [=client=] SHOULD use `crdt:SetPropertyOperation` when replacing the complete value set of a property, rather than emitting separate `crdt:RemovePropertyOperation` and `crdt:AddPropertyOperation` instances.

<aside class="example" title="Replacing all values of a property with crdt:SetPropertyOperation">

```n3
@prefix solid: <http://www.w3.org/ns/solid/terms#> .
@prefix schema: <https://schema.org/> .
@prefix crdt: <http://www.w3.org/ns/solid/crdt#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

_:patch a solid:InsertDeletePatch ;
  solid:deletes {
    <#it> schema:recipeIngredient "Broth", "Noodles", "Toppings" .
    <#it-metadata> crdt:updatedAt "2026-11-27T11:00:00.000Z"^^xsd:dateTime .
  } ;
  solid:inserts {
    <#it> schema:recipeIngredient "Instant Ramen Cup", "Hot Water" .
    <#it-metadata> crdt:updatedAt "2026-11-27T12:00:00.000Z"^^xsd:dateTime .

    <#it-operation-ef09d2579d26149f275b04f2de98ee35>
      a crdt:SetPropertyOperation ;
      crdt:date "2026-11-27T12:00:00.000Z"^^xsd:dateTime ;
      crdt:property schema:recipeIngredient ;
      crdt:resource <#it> ;
      crdt:value "Instant Ramen Cup", "Hot Water" .
  } .
```

</aside>

#### `crdt:UnsetPropertyOperation` {#unsetpropertyoperation}

A `crdt:UnsetPropertyOperation` removes all triples of the [=tracked resource=] having the predicate specified by `crdt:property`. A `crdt:UnsetPropertyOperation` MUST NOT include `crdt:value` triples.

To remove only a subset of values while preserving others, a [=client=] MUST use [](#removepropertyoperation) instead.

#### `crdt:AddPropertyOperation` {#addpropertyoperation}

A `crdt:AddPropertyOperation` adds one or more triples to the [=tracked resource=] for the predicate specified by `crdt:property` using the values specified by `crdt:value`. Unlike [](#setpropertyoperation), existing triples with the same predicate are preserved.

<aside class="example" title="Adding a value to a property with crdt:AddPropertyOperation">

```n3
@prefix solid: <http://www.w3.org/ns/solid/terms#> .
@prefix schema: <https://schema.org/> .
@prefix crdt: <http://www.w3.org/ns/solid/crdt#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

_:patch a solid:InsertDeletePatch ;
  solid:deletes {
    <#it-metadata> crdt:updatedAt "2026-11-27T11:00:00.000Z"^^xsd:dateTime .
  } ;
  solid:inserts {
    <#it> schema:recipeIngredient "Tare" .
    <#it-metadata> crdt:updatedAt "2026-11-27T12:00:00.000Z"^^xsd:dateTime .

    <#it-operation-e1d03add326eb0a01621f2652cb303f0>
      a crdt:AddPropertyOperation ;
      crdt:date "2026-11-27T12:00:00.000Z"^^xsd:dateTime ;
      crdt:property schema:recipeIngredient ;
      crdt:resource <#it> ;
      crdt:value "Tare" .
  } .
```

</aside>

#### `crdt:RemovePropertyOperation` {#removepropertyoperation}

A `crdt:RemovePropertyOperation` removes only the triples of the [=tracked resource=] whose predicate matches `crdt:property` and whose object matches one of the values specified by `crdt:value`. Unlike [](#unsetpropertyoperation), all other values for that predicate are preserved.

#### `crdt:DeleteOperation` {#deleteoperation}

A `crdt:DeleteOperation` performs a [=soft deletion=] of the [=tracked resource=], as specified in [](#soft-deletions). A `crdt:DeleteOperation` MUST NOT include `crdt:property` or `crdt:value` triples.

To erase a [=tracked resource=] and its history irreversibly, a [=client=] MUST perform a [=permanent deletion=] using a [=tombstone=] instead (see [](#permanent-deletions)).

#### `crdt:RestoreOperation` {#restoreoperation}

A `crdt:RestoreOperation` reverses a prior [=soft deletion=] of the [=tracked resource=], as specified in [](#soft-deletions). A `crdt:RestoreOperation` MUST NOT include `crdt:property` or `crdt:value` triples.
