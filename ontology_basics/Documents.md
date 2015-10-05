## Relating documents to other entities

### Properties in VIVO

If a new Instance of [[bibo | BIBO]]:[[Document | Document]] is created in VIVO, the following properties are offered on the profile page.

[[/ontology_basics/images/RDFBones_VivoDocument.png]]

Some of these properties relate to the [[bibo | BIBO]]:[[Document | Document]] class itself, others to its superclass [[obo | OBO]]:[[BFO_0000031 | Information-Content-Entity]] ('Information Content Entity'). Most of them are displayed because these two classes are defined as either as domain or range, or because restrictions on these properties define a class-subclass relation.

For the property [[vivo | VIVO]]:[[hasSubjectArea | hasSubjectArea]] no range is defined. However, VIVO only allows to use it for relations to instances of [[skos | SKOS]]:[[Concept | Concept]]. This is configured through a VIVO faux property that is also called "has subject area".

Actually, the object property [[obo | OBO]]:[[IAO_0000136 | is-about]] ('is about') also has [[obo | OBO]]:[[BFO_0000031 | Information-Content-Entity]] as its domain. However, in VIVO its display and update levels are set to 'root user'. The same holds true for its two subclasses [[obo | OBO]]:[[IAO_0000142 | mentions]] ('mentions') and [[obo | OBO]]:IAO_0000221 ('is quality measurement of'). These properties are only displayed to the root user and, therefore, quite non-existent for must users. For none of them is an inverse property defined in the [[VIVO Ontology | VIVO]].
