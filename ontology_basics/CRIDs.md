## Identification and referencing systems

[[/ontology_basics/images/RDFBones_CRIDs.png]]

Skeletal material and other [[objects | Physical-objects]] are commonly referenced in or related to various systems of ordering:

* archival and museum signatures
* specimen identifiers
* lists of individual skeletons
* site numbers
* planum, quadrant, profile,find or feature (e.g. grave) numbers from archaeological excavations
* forensic case numbers

Drawing on a solution from the [[OBO | OBO]] Information Artefact Ontology (IAO), all these systems are represented by 'centrally registered identifiers' (CRIDs). An [[obo | OBO]]:IAO\_0000578 ('centrally registered identifier') is defined by an [[obo | OBO]]:IAO_0000579 ('centrally registered identifier registry') and has an [[obo | OBO]]:IAO\_0000577 ('centrally registered identifier symbol'). It represents an abstract entity that might be constituted of various objects. This relation is expressed with the [[obo | OBO]]:[[IAO\_0000136 | is-about]] ('is about') property.

The [[OBI | OBI]] introduces subclasses of [[obo | OBO]]:IAO\_0000577 ('centrally registered identifier symbol') to mark specific types of Identifiers.

Objects can be referenced by several CRID systems simultaneously. A femur, for example, can carry an archival signature as well as an older signature of the collection from where it was transferred into the archive. In addition, the same bone can be part of a specific skeleton that also consists of bones from other archival units and come from a grave (with a grave number) that was excavated at an archaeological site (with a site number). Any project or investigation that would like to rearrange material according to their specific needs can register a new centrally identifier registry and assign their own CRIDs.

To ensure that each object in the database system is represented by one single instance, CRID systems should reference existing instances of objects, if possible. To avoid the creation of duplicates, skeletal collections should define their preferred centrally registered identifier registry which should be the only way to register new material.
