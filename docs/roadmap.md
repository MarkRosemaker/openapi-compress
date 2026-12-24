# Roadmap

Work not yet done. An entry is deleted once it is.

- **A default within a schema that merges is lost** where the two disagree: of
  two objects alike but for a property `limit`, which defaults to 10 in one and
  to 50 in the other, the one kept says 10 for both. A default of the schema
  itself moves beside the references to it instead, which a property written
  inline has none of. Such schemas could stay apart, or the property could lose
  its default.
- **The same fields required in another order keep two schemas apart** at a
  similarity of 1, as `required: [a, b]` and `required: [b, a]`. The comparison
  is openapi-compare's `SameShape`, which would have to ignore the order.
