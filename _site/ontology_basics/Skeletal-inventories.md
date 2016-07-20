## Creating skeletal inventories

An initial step in any osteological study is the creation of skeletal inventories that record what bones are present, how complete they are and - optionally - the degree of taphonomic damage. The basis of skeletal inventories might be different, depending on the nature of the skeletal material that is to be studied. Here are some examples:

* skeletal remains that are stored under one signature in a collection registry
* commingled skeletal remains that have been recovered from one archaeological structure
* skeletal remains that were recovered from one grave
* bones that belong to one individual skeleton

[[/ontology_basics/images/RDFBones-O_SkeletalInventory.png]]

**Figure**: General structure of skeletal inventories (cf. [[key to symbols in network graphs | Network graph legend]]).

Skeletal inventories (:SkeletalInventory) are instances of the class obo:IAO\_0000100 ('data set') and contain data of two types: about completeness (:CompletenessDatum) and about taphonomic preservation (:TaphonomicStateDatum). Both are subclasses of obo:OBI_0000305 ('Measurement datum') and can be realised both as categorical or as scalar measurement data (cf. [[How data are represented in OBI | Data-in-OBI]]).

Depending on the type of research that is to be carried out, it might be necessary to record completeness and taphonomic damage for parts of bones or for specific bone features that bear a certain diagnostic value. To implement this, data items about material completeness and preservation refer not to bones as such (obo:FMA_5018 'Bone organ') but to instances of the class :SegmentOfSkeletalElement or one of its subclasses. These are declared as constitutional elements of some skeletal element through the property fma:regional_part_of. For each Subclass of :SegmentOfSkeletalElement, there is a particular specification of how much of the bone it represents. By combining this information with the information from the instance of :CompletenessDatum, it can be calculated how much of a bone is preserved. Accordingly, instances of :TaphonomicStateDatum can also be aggregated on bone level.

Note that while a skeletal inventory most likely will take more than one proportional value for a measurement datum of type :CompletenessDatum, it might have several defined measurement data of type :TaphonomicStateDatum for recording different types of taphonomic damage.

Ontology extensions can define new types of skeletal inventories by defining additional subclasses of :SkeletalInventory, :CompletenessDatum, :TaphonomicStateDatum and :SegmentOfSkeletalElement.

### Fresh vs. Dry Bone

If a skeletal inventory is compiled, it is important to consider the qualities of the material to be catalogued. The [[Foundational Model of Anatomy | FMA]] distinguishes between various [[bone components | Skeletal elements in the FMA]]. With fresh bones, these include perishable materials like bone marrow. Such might be the subject of forensic investigations, anatomical preparations and other use cases involving bone from recently died carcasses. With material from historical and archaeological contexts, only the bony part of bone organs (consisting of cortical, compact and spongy bone) is preserved.

Skeletal inventories for fresh bone are composed of measurement data that are about instances of class :BoneSegment or of one of its subclasses. These are constitutional parts of instances of class obo:FMA_5018 ('Bone organ') or one of its subclasses. These instances represent complete bones, including all substances of a bone organ in a living body. The measurement data in skeletal inventories for dry bone, on the other hand, are about instances of class :SegmentOfBonyPartOfBone or one of its subclasses. These are constitutional parts of instances of class obo:FMA_83129 ('Bony part of bone organ') or one of its subclasses, all representing just those parts of a bone organ that is made of bone tissue.

Before compiling a skeletal inventory, users should verify that they use a subclass of class :SkeletalInventory that is appropriate for the material that is under investigation.

### Skeletal inventories as parts of CRIDs

In most cases, skeletal inventories are organised according to some reference system (cf. [[Identification and referencing systems | CRIDs]]). They are referenced by a centrally registered identifier (CRID), that is part of such a system. CRIDs are linked to the entities they reference by the obo:IAO_0000136 ('is about') property.

### Primary skeletal inventories

Analogous to the concept of primary registries (cf. [[Identification and referencing systems | CRIDs]]), there is a special type of skeletal inventory: primary skeletal inventories. Their purpose is to create data instances for the skeletal elements in a collection which then can be referenced in various studies. To make sure that all primary data is directly compatible, primary skeletal inventories record material on bone level, i.e. no bone segments can be addressed. It is necessary to discern if a bone is present in its entirety or just in parts. With incomplete bones, there is a danger of registering various fragments of the same bone as separate bone instances. This is particularly relevant for commingled bone assemblages. Primary skeletal inventories do not record information on material preservation.

[[/ontology_basics/images/RDFBones-O_PrimarySkeletalInventory.png]]

**Figure**: General structure of primary skeletal inventories (cf. [[key to symbols in network graphs | Network graph legend]]).

Primary skeletal inventories (:PrimarySkeletalInventory) are referenced by a centrally registered identifier (obo:IAO_0000577 'Centrally registered identifier') that denotes a registry (obo:IAO_0000579 'centrally registered identifier registry') which acts as primary registry (:PrimaryRegistry) for a collection (cf. [[Identification and referencing systems | CRIDs]]). They are composed of categorical data items (:Completeness2State) that can have either of the two categorical labels 'complete' and 'partly present' (cf. [[How data are represented in OBI | Data-in-OBI]]). All data refer to subclasses of either :EntireBoneOrgan or :EntireBonyPartOfBoneOrgan or their subclasses, implying the values for :bonePortion and :bonyPartOfBonePortion, respectively, to be 1.0.

#### Worked Example

The following graph illustrates classes and instances in a simple primary skeletal inventory. The rectangle contains data instances (edged boxes), outside the rectangle the containing classes (rounded edges) and their relations are depicted. The example contains two bones, a frontal bone and a right parietal bone, from a batch of skeletal material, referenced by the 'Material-ID' identifier 0815. The frontal bone is complete, the right parietal bone only partially present.

[[/ontology_basics/images/RDFBones-O_PrimarySkeletalInventory-example.png]]
