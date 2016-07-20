## Identification and reference systems

Skeletal material and other [[objects | Physical-objects]] are commonly referenced in or related to various systems of ordering:

* archival and museum signatures
* specimen identifiers
* lists of individual skeletons
* site numbers
* planum, quadrant, profile,find or feature (e.g. grave) numbers from archaeological excavations
* forensic case numbers

Objects can be referenced by several reference systems simultaneously. A femur, for example, can carry an archival signature as well as an older signature of the collection from where it was transferred into the archive. In addition, the same bone can be part of a specific skeleton that also consists of bones from other archival units and come from a grave (with a grave number) that was excavated at an archaeological site (with a site number). Any project or investigation that would like to rearrange material according to their specific needs has an incentive to create a reference system of its own.

This page explains how to describe and set up such systems.

### CRIDs

[[/ontology_basics/images/RDFBones_CRIDs.png]]

Drawing on a solution from the [[OBO | OBO]] Information Artefact Ontology (IAO), all these systems are represented by 'centrally registered identifiers' (CRIDs). An [[obo | OBO]]:IAO\_0000578 ('centrally registered identifier') is defined by an [[obo | OBO]]:IAO_0000579 ('centrally registered identifier registry') and has an [[obo | OBO]]:IAO\_0000577 ('centrally registered identifier symbol'). It represents an abstract entity that might be constituted of various objects. This relation is expressed with the [[obo | OBO]]:[[IAO_0000136 | is-about]] ('is about') property.

### Material categories

[[/ontology_basics/images/RDFBones-O_CRIDTypes.png]]

A centrally registered identifier registry might organise items that can be grouped according to the objects they refer to. This would be the case with a skeletal collection that might, in addition to skeletal remains, contain replica of skeletal elements, moulages, anatomical models or other types of objects.

To represent such a case, the [[OBI | OBI]] introduces subclasses of [[obo | OBO]]:IAO\_0000577 ('centrally registered identifier symbol') to mark specific types of Identifiers. Their range has been expanded to represent the following types of objects:

* human remains (:HumanRemainsIdentifier)
  * human skeletal material (:HumanSkeletalRemainsIdentifier)
    * individual human skeletons (:HumanSkeletonIdentifier)
* artefacts (:ArtefactIdentifier)
* specimen (e.g. mounted thin sections, obo:OBI_0001616 'specimen identifier')
* documents (:DocumentIdentifier)

In addition, there is an identifier for investigations (obo:OBI_0001628 'investigation identifier').

### Primary CRID

To ensure that each object in the database system is represented by one single class instance, CRID systems should reference existing instances rather than creating new ones, if possible. If a new instance is created, there is a risk that the object that it represents was previously entered as part of another CRID, probably even as an instance of a different class. While this problem inevitably arises with objects outside the collections that are managed by the database system, measures have been taken to ensure that collection objects are represented by unique instances.

To avoid the creation of duplicates, collections have to define their preferred centrally registered identifier registry which should be the only way to register new material. Such a preferred registry is called a 'primary register' and defined through an instance of the class :PrimaryRegistry, which is a subclass of vivo:Relationship. As with many other relationships modelled in VIVO, the existence of a primary registry refers to an instance of vivo:DateTimeInterval, i.e. it has a certain duration. This cares for the fact that collections might change the way they organise their materials. As a consequence, there might be old collection catalogues that functioned as a primary registry for some time, while this function is currently served by a different reference system. The current primary registry of a collection has a :PrimaryRegistry relation the end of which (vivo:end) has is not defined.
