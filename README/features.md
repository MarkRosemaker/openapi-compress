- **Deduplicates identical component schemas**, keeping one canonical definition
- **Merges similar schemas** above a configurable similarity threshold
- **Rewrites every `$ref`** throughout the document, including deep inside nested schemas
- **Deduplicates parameters** that are written exactly the same, description included
- **Shortens the names** of merged schemas, dropping generated noise like `OkJSONResponse`. Where the short
  name is another schema's, `Response`, `Request` or `Body` stays (`PetByPetIDResponse` beside `PetByPetID`), and
  where that is taken too, the name stays as it is rather than gaining a number

### How similarity works

At the default threshold of `1.0` only equivalent schemas merge. Below that, object
schemas are scored by a weighted Jaccard index over their property names:

```
score = Σ weight(p) / |union of property names|
```

where a property present in both with the same shape scores `1.0`, and one that is an
integer in one and a number in the other, but the same otherwise, scores `0.5`. The
threshold steps down gradually, running each level until no further merges are found, so
the most confident merges always happen first.

The merged schema has the properties of both, requires only what both require, and holds
a number where one had an integer. Two objects that differ in anything else, such as a
property that is a string in one and a list in the other, `readOnly`, `allOf` or what
other properties they allow, never merge, however much they share: the result would claim
of one what is only true of the other.

A bare scalar is never merged: a string, number, integer or boolean with nothing
but a type and documentation, such as a component `idRequest` that is only
`{"type": "string"}`. Its name and description are all it carries, and merging by
shape would erase exactly those, giving IDs, emoji names and time zones one type.
A scalar with a constraint, such as a `format` or an `enum`, merges like any other
schema.

### What a merge keeps

Of the schemas that merge, the one kept is one the specification named, else the
one with the most references, else the one with the shortest name, else the
alphabetically first: the `{id}` object a specification defines keeps its own
name rather than taking one derived from a single place that also used it. A
schema `openapi-flatten` moved out of the document and named itself carries
`x-flattened-from`, given its `MarkOrigin`; compress reads and removes it before
comparing anything, so it never keeps two schemas apart.

Examples are kept from every schema that merges, down to each property, item and
alternative: where the one kept has none, it takes one from those merged into it.

A description says what a schema is used for in one place, not what shape it
has. When the schemas that merge disagree on it, each one's description moves
beside the `$ref`s that pointed at it, and the schema kept has none, so no
reference shows another's. A reference with a description of its own keeps it.
Within the schema kept, a property, item or alternative that has no description
takes one from those merged into it, as examples do: what a property is for is
the same in both. Where both describe it, the one kept says what it does.

A default is the same: what a value is when left out is the operation's. Where
the schemas that merge disagree on it, as two enums of views one request
defaults to `high top-down` and another to `low top-down`, each one's default
moves beside the `$ref`s that pointed at it, and the schema kept has none.

