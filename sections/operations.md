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

Here, `<md5>` is the lowercase hexadecimal MD5 digest computed over the UTF-8 serialization of a compact JSON array [[!RFC8259]] (with no insignificant whitespace) containing the following strings in order:

1. The [=tracked resource=] IRI.
2. The `crdt:date` timestamp serialized in UTC ISO 8601 format truncated to millisecond precision (`YYYY-MM-DDTHH:mm:ss.sssZ`).
3. The concrete [=operation=] class IRI.
4. The `crdt:property` IRI, if the [=operation=] is a subclass of `crdt:PropertyOperation`.
5. Each `crdt:value` RDF term serialized in canonical form and sorted in ascending lexicographical order (by Unicode code point), if the [=operation=] is a subclass of `crdt:PropertyValueOperation`.

For step 5, each RDF term MUST be serialized using the canonical N-Quads term representation defined in [[!RDF-CANON]] (Appendix A), with language tags normalized to lowercase:

- **IRIs**: `<iri>`
- **`xsd:string` literals**: `"value"` (omitting the `xsd:string` datatype)
- **Language-tagged literals**: `"value"@lang` (with `lang` in lowercase)
- **Other typed literals**: `"value"^^<datatype>`

Literal values MUST be escaped as specified in [[!RDF-CANON]] (Appendix A), which covers `"`, `\`, control characters, and characters outside the XML 1.1 `Char` production. Literals MUST use their lexical form as it appears in the RDF data, without any datatype-specific normalization (for example, `"007"^^xsd:integer` is serialized as `"007"^^<http://www.w3.org/2001/XMLSchema#integer>`, not `"7"^^<http://www.w3.org/2001/XMLSchema#integer>`).

<aside class="example" title="Hash input for a crdt:SetPropertyOperation">

For a `crdt:SetPropertyOperation` on `https://example.org/recipes/ramen#it` at `2026-11-27T12:00:00Z` setting `schema:recipeIngredient` to `"Hot Water"` and `"Instant Ramen Cup"`, the JSON array passed to MD5 is (formatted across multiple lines below for readability; insignificant whitespace is omitted before hashing):

```json
[
    "https://example.org/recipes/ramen#it",
    "2026-11-27T12:00:00.000Z",
    "http://www.w3.org/ns/solid/crdt#SetPropertyOperation",
    "https://schema.org/recipeIngredient",
    "\"Hot Water\"",
    "\"Instant Ramen Cup\""
]
```

This produces the operation IRI `https://example.org/recipes/ramen#it-operation-ccb712f2b61a0c12284f728f408911e9`.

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
    <#it-metadata> crdt:updatedAt "2026-11-27T11:00:00Z"^^xsd:dateTime .
  } ;
  solid:inserts {
    <#it> schema:recipeIngredient "Instant Ramen Cup", "Hot Water" .
    <#it-metadata> crdt:updatedAt "2026-11-27T12:00:00Z"^^xsd:dateTime .

    <#it-operation-ccb712f2b61a0c12284f728f408911e9>
      a crdt:SetPropertyOperation ;
      crdt:date "2026-11-27T12:00:00Z"^^xsd:dateTime ;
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
    <#it-metadata> crdt:updatedAt "2026-11-27T11:00:00Z"^^xsd:dateTime .
  } ;
  solid:inserts {
    <#it> schema:recipeIngredient "Tare" .
    <#it-metadata> crdt:updatedAt "2026-11-27T12:00:00Z"^^xsd:dateTime .

    <#it-operation-e12707330e02005fa41e7f5a83c10eaa>
      a crdt:AddPropertyOperation ;
      crdt:date "2026-11-27T12:00:00Z"^^xsd:dateTime ;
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
