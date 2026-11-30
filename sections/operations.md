## Operations

[=CRDTs=] work essentially by declaring each change in the data as an individual operation.

For example, let's say that we are working on a Recipes Manager with Solid, and we have the following recipe:

<aside class="example" title="Our basic recipe">

```turtle
@prefix schema: <https://schema.org/>.

<#it> a schema:Recipe ;
  schema:name "Ramen" .
```

</aside>

Normally, changing the name would cause the following update:

<aside class="example" title="Updating the recipe's name">

```sparql
PREFIX schema: <https://schema.org/>

DELETE DATA {
  # Delete the previous value
  <#it> schema:name "Ramen" .
} ;
INSERT DATA {
  # Insert the new value
  <#it> schema:name "Tonkotsu Ramen" .
}
```

</aside>

In a local-first application, we would also need to record the changes themselves:

<aside class="example" title="Updating the recipe's name with CRDTs">

```sparql
PREFIX schema: <https://schema.org/>
PREFIX crdt: <http://www.w3.org/ns/solid/crdt#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

DELETE DATA {
  <#it> schema:name "Ramen" .

  # Also delete the previous updatedAt value
  <#it-metadata> crdt:updatedAt "2026-11-27T10:00:00Z"^^xsd:dateTime .
} ;
INSERT DATA {
  <#it> schema:name "Tonkotsu Ramen" .
  <#it-metadata> crdt:updatedAt "2026-11-27T12:00:00Z"^^xsd:dateTime .

  # Write the entire operation
  <#it-operation-1>
    a crdt:SetPropertyOperation ;
    crdt:date "2026-11-27T12:00:00Z"^^xsd:dateTime ;
    crdt:property schema:name ;
    crdt:resource <#it> ;
    crdt:value "Tonkotsu Ramen" .
}
```

</aside>

### Minting operations

Operations should be written in the same document as the resource they are affecting, in order to allow clients to obtain the full history by dereferencing the authoritative document.

Other than that, operation urls should be minted using the same resource url with the fragment set to `<resource-hash>-operation-<md5>` (or `operation-<md5>` if the resource url has no fragment), where `<md5>` is an md5 hash of the following details:

- Resource url
- Date (ISO format)
- Operation class
- Property url (only for operations that extend `crdt:PropertyOperation`)
- Sorted serialized values (only for operations that extend `crdt:PropertyValueOperation`)

### Available operations

These are all the possible operations:

#### SetPropertyOperation

Operation that replaces the triples of a resource with the given property. This can be used to replace all the values of a property in a single operation, instead of using separate [AddPropertyOperation](#addpropertyoperation) and [RemovePropertyOperation](#removepropertyoperation):

<aside class="example" title="Replacing ingredients">

```sparql
PREFIX schema: <https://schema.org/>
PREFIX crdt: <http://www.w3.org/ns/solid/crdt#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

DELETE DATA {
  <#it> schema:recipeIngredient "Broth", "Noodles", "Toppings" .
  <#it-metadata> crdt:updatedAt "2026-11-27T10:00:00Z"^^xsd:dateTime .
} ;
INSERT DATA {
  <#it> schema:recipeIngredient "Instant Ramen Cup", "Hot Water" .
  <#it-metadata> crdt:updatedAt "2026-11-27T12:00:00Z"^^xsd:dateTime .

  # This operation indicates that all the previous values were overwritten
  <#it-operation-1>
    a crdt:SetPropertyOperation ;
    crdt:date "2026-11-27T12:00:00Z"^^xsd:dateTime ;
    crdt:property schema:recipeIngredient ;
    crdt:resource <#it> ;
    crdt:value "Instant Ramen Cup", "Hot Water" .
}
```

</aside>

#### UnsetPropertyOperation

Operation that removes all the triples of a resource with the given property. If you only want to remove a specific set of values, use [RemovePropertyOperation](#removepropertyoperation) instead.

#### AddPropertyOperation

Operation that adds triples to a resource with the given property. In contrast with [SetPropertyOperation](#setpropertyoperation), this operation will not remove the pre-existing triples with the same property:

<aside class="example" title="Adding ingredients">

```sparql
PREFIX schema: <https://schema.org/>
PREFIX crdt: <http://www.w3.org/ns/solid/crdt#>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

DELETE DATA {
  <#it-metadata> crdt:updatedAt "2026-11-27T10:00:00Z"^^xsd:dateTime .
} ;
INSERT DATA {
  <#it> schema:recipeIngredient "Tare" .
  <#it-metadata> crdt:updatedAt "2026-11-27T12:00:00Z"^^xsd:dateTime .

  # This operation indicates that the previous values are maintained
  <#it-operation-1>
    a crdt:AddPropertyOperation ;
    crdt:date "2026-11-27T12:00:00Z"^^xsd:dateTime ;
    crdt:property schema:recipeIngredient ;
    crdt:resource <#it> ;
    crdt:value "Tare" .
}
```

</aside>

#### RemovePropertyOperation

Operation that removes triples from a resource with the given property. In contrast with [UnsetPropertyOperation](#unsetpropertyoperation), the values that are not included in this operation are maintained.

#### DeleteOperation

Operation that soft deletes a resource. If you want to delete the resource completely, use [Tombstones](#deletions) instead.

#### RestoreOperation

Operation that restores a soft-deleted resource.
