### Changed

- A cross-field rule names a vocabulary concept as a reference from
  `ghfdb.vocabularies.concepts`, such as `concepts.tc_source["core-samples"]`, an
  `rdflib.URIRef` that is the concept's URI. `concepts.<column name>` is the namespace of the
  concept scheme of the field with that published column name, built from the packaged field
  schema without the network, and it raises `AttributeError` naming a column name that has no
  vocabulary. The references fill `Condition`, `Domain` and `Example`, and the
  `(field code, concept)` pairs `Rule.concepts()` returns. `DatasetCheck.terms` is replaced by
  `DatasetCheck.concepts`, the concepts the rules name resolved for their fields with
  `ghfdb.fields.schema.FieldConcepts.resolve`. A reference that is neither an allowed value of its
  field nor a collection of the field's scheme is refused when the check is built, naming the
  rule, the field and the reference. The same references name the concepts of the quality scheme,
  and the two domains and the laboratory conductivity methods are the collections the
  vocabularies publish.
