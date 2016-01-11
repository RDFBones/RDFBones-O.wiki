## Creating skeletal inventories

An initial step in any osteological study is the creation of skeletal inventories that record what bones are present, how complete they are and - optionally - the degree of taphonomic damage. The basis of skeletal inventories might be different, depending on the nature of the skeletal material that is to be studied. Here are some examples:

* skeletal remains that are stored under one signature in a collection registry
* comingled skeletal remains that have been recovered from one archaological structure
* skeletal remains that were recovered from one grave
* bones that belong to one individual skeleton

[[/ontology_basics/images/RDFBones-O_SkeletalInventory.png]]

Skeletal inventories (:SkeletalInventory) are instances of the class obo:IAO\_0000100 ('data set') and contain data of two types: about completeness (:CompletenessDatum) and about taphonomic preservation (:TaphonomicStateDatum). Both are subclasses of obo:OBI_0000305 ('Measurement datum') and can be realised both as categorical or as scalar measurement data (cf. [[How data are represented in OBI | Data-in-OBI]]).

Depending on the type of research that is to be carried out, it might be necessary to record completeness and taphonomic damage for parts of bones or for specific bone features that bear a certain diagnostic value. To implement this, data items about material completeness and preservation refer not to bones as such (obo:FMA_5018 'Bone organ') but to instances of the class :BoneSegment. These are declared as constitutional elements of (obo:FMA_5018 'Bone organ') through the property fma:regional_part_of. For each Subclass of :BoneSegment, there is a particular specification of how much of the bone it represents (data property :bonePortion). By combining this information with the information from the instance of :CompletenessDatum, it can be calculated how much of a bone is preserved. Accordingly, instances of :TaphonomicStateDatum can be aggregated on bone level.

Note that while a skeletal inventory most likely will take one proportional value for a measurement datum of type :CompletenessDatum, it might have several defined measurement data of type :TaphonomicStateDatum for recording different types of taphonomic damage.

Ontology extensions can define new types of skeletal inventories by defining additional subclasses of :SkeletalInventory, :CompletenessDatum, :TaphonomicStateDatum and :BoneSegment.

### Skeletal inventories as parts of CRIDs

In most cases, skeletal inventories are organised according to some reference system (cf. [[Identification and referencing systems | CRIDs]]). They are referenced by a centrally registered identifier (CRID), that is part of such a system. CRIDs are linked to the entities they reference by the obo:IAO_0000136 ('is about') property.

### Primary skeletal inventories



[[/ontology_basics/images/RDFBones-O_PrimarySkeletalInventory.png]]
