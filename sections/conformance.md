### Conformance Classes

This specification defines a single conformance class:

<dl>
  <dt><dfn data-lt="client|clients|Solid CRDT client">Solid CRDT Client</dfn></dt>
  <dd>
    A Solid application [[!SOLID-PROTOCOL]] that reads, writes, and synchronizes [=tracked resources=] using the vocabulary, data model, and algorithms defined in this specification.
  </dd>
</dl>

A conforming [=client=] MUST satisfy all normative requirements stated in this specification.

### Namespaces

The following namespace prefixes are used throughout this specification:

| Prefix   | Namespace IRI                                 |
| -------- | --------------------------------------------- |
| `crdt`   | `http://www.w3.org/ns/solid/crdt#`            |
| `rdf`    | `http://www.w3.org/1999/02/22-rdf-syntax-ns#` |
| `rdfs`   | `http://www.w3.org/2000/01/rdf-schema#`       |
| `xsd`    | `http://www.w3.org/2001/XMLSchema#`           |
| `schema` | `https://schema.org/`                         |
| `solid`  | `http://www.w3.org/ns/solid/terms#`           |

Examples in this specification are serialized in Turtle [[?TURTLE]] or N3 Patch [[SOLID-PROTOCOL]].
