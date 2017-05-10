Skeletal inventories are datasets describing bodies of skeletal material in terms of completeness and state of preservation. The basis of skeletal inventories might be different, depending on the nature of the skeletal material that is to be studied. Here are some examples:

* skeletal remains that are stored under one signature in a collection registry
* skeletal remains that were recovered from one archaeological structure, e.g. a grave
* bones that belong to one individual skeleton

[[/ontology_basics/images/RDFBones-O_SkeletalInventory_GeneralStructure.png]]

**Figure**: General structure of skeletal inventories (cf. [[key to symbols in network graphs | Network graph legend]]).

## General structure of skeletal inventories

Skeletal inventories (:SkeletalInventory) are instances of the class _obo:IAO\_0000100 ('Data set')_ and contain specific types of measurement data (_obo:OBI\_0000305 'Measurement datum'_):

* data on phenotypic expression of body features (_rdfbones:PhenotypicExpressionDatum_)
* data on obliteration of body features, e.g. during ontogeny (_rdfbones:ObliterationDatum_)
* data on completeness of skeletal elements (_rdfbones:CompletenessDatum_)
* data on taphonomic preservation (_rdfbones:TaphonomicStateDatum_).

The measurement data that make up a skeletal inventory are linked to the inventory they belong to through the object property _obo:BFO\_0000051 ('has part')_. They can be realised both as categorical or as scalar measurement data (cf. [[How data are represented in OBI | Data-in-OBI]]).

Each measurement datum is defined to relate to a specific [[skeletal region of interest | Skeletal-region-of-interest]] (_rdfbones:SkeletalRegionOfInterest_). This relation is expressed through the object property _obo:IAO\_0000136 ('is about')_. As definitions of regions of interest are arbitrary, skeletal inventories can be defined to collect data on any level of detail.

In a skeletal inventory, any skeletal region of interest will typically not have more than one measurement datum of types _rdfbones:PhenotypicExpressionDatum_, _rdfbones:ObliterationDatum_ or _rdfbones:CompletenessDatum_ related to it. On the other hand, more than one measurement datum of type _rdfbones:TaphonomicStateDatum_ are likely to record different types of taphonomic damage.

### Fresh vs. Dry Bone

If a skeletal inventory is compiled, it is important to consider the qualities of the material to be catalogued. The [[Foundational Model of Anatomy | FMA]] distinguishes between various [[bone components | Skeletal elements in the FMA]]. With fresh bones, these include perishable materials like bone marrow. Such might be the subject of forensic investigations, anatomical preparations and other use cases involving bone from recently died carcasses. With material from historical and archaeological contexts, only the bony part of bone organs (consisting of cortical, compact and spongy bone) is preserved.

Skeletal inventories for fresh bone are composed of measurement data that are about instances of class _rdfbones:BoneSegment_ or of one of its subclasses. These are constitutional parts of instances of class _obo:FMA\_5018 ('Bone organ')_ or one of its subclasses. These instances represent complete bones, including all substances of a bone organ in a living body. The measurement data in skeletal inventories for dry bone, on the other hand, are about instances of class _rdfbones:SegmentOfBonyPartOfBone_ or one of its subclasses. These are constitutional parts of instances of class _obo:FMA\_83129 ('Bony part of bone organ')_ or one of its subclasses, all representing just those parts of a bone organ that is made of bone tissue.

Before compiling a skeletal inventory, users should verify that they use a subclass of class _rdfbones:SkeletalInventory_ that is appropriate for the material to be investigated.

### Skeletal inventories as parts of CRIDs

In most cases, skeletal inventories are organised according to some reference system (cf. [[Identification and referencing systems | CRIDs]]). They are referenced by a centrally registered identifier (CRID), that is part of such a system. CRIDs are linked to the entities they reference by the obo:IAO_0000136 ('is about') property.

<!--

### Primary skeletal inventories

Analogous to the concept of primary registries (cf. [[Identification and referencing systems | CRIDs]]), there is a special type of skeletal inventory: primary skeletal inventories. Their purpose is to create data instances for the skeletal elements in a collection which then can be referenced in various studies. To make sure that all primary data is directly compatible, primary skeletal inventories record material on bone level, i.e. no bone segments can be addressed. It is necessary to discern if a bone is present in its entirety or just in parts. With incomplete bones, there is a danger of registering various fragments of the same bone as separate bone instances. This is particularly relevant for commingled bone assemblages. Primary skeletal inventories do not record information on material preservation.

[[/ontology_basics/images/RDFBones-O_PrimarySkeletalInventory.png]]

**Figure**: General structure of primary skeletal inventories (cf. [[key to symbols in network graphs | Network graph legend]]).

Primary skeletal inventories (:PrimarySkeletalInventory) are referenced by a centrally registered identifier (obo:IAO_0000577 'Centrally registered identifier') that denotes a registry (obo:IAO_0000579 'centrally registered identifier registry') which acts as primary registry (:PrimaryRegistry) for a collection (cf. [[Identification and referencing systems | CRIDs]]). They are composed of categorical data items (:Completeness2State) that can have either of the two categorical labels 'complete' and 'partly present' (cf. [[How data are represented in OBI | Data-in-OBI]]). All data refer to subclasses of either :EntireBoneOrgan or :EntireBonyPartOfBoneOrgan or their subclasses, implying the values for :bonePortion and :bonyPartOfBonePortion, respectively, to be 1.0.

#### Worked Example

The following graph illustrates classes and instances in a simple primary skeletal inventory. The rectangle contains data instances (edged boxes), outside the rectangle the containing classes (rounded edges) and their relations are depicted. The example contains two bones, a frontal bone and a right parietal bone, from a batch of skeletal material, referenced by the 'Material-ID' identifier 0815. The frontal bone is complete, the right parietal bone only partially present.

[[/ontology_basics/images/RDFBones-O_PrimarySkeletalInventory-example.png]]

-->
