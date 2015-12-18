## Creating skeletal inventories

An initial step in any osteological study is the creation of skeletal inventories that record what bones are present, how complete they are and - optionally - the degree of taphonomic damage. The basis of skeletal inventories might be different, depending on the nature of the skeletal material that is to be studied. Here are some examples:

* skeletal remains that are stored under one signature in a collection registry
* commingled skeletal remains that have been recovered from one archaeological structure
* skeletal remains that were recovered from one grave
* bones that belong to one individual skeleton

[[/ontology_basics/images/RDFBones-O_SkeletalInventory.png]]

Skeletal inventories are instances of the class obo:IAO_0000100 ('data set') and contain data of two types: about completeness (:CompletenessDatum) and about taphonomic preservation (:TaphonomicStateDatum). Depending on the type of research that is to be carried out, it might be necessary to record completeness and taphonomic damage for parts of bones or for specific bone features that bear a certain diagnostic value. To implement this, data items about material completeness and preservation refer not to bones as such (obo:FMA_5018 'Bone organ') but to instances of the class :BoneSegment. Each Subclass of :BoneSegment is associated with an instance of :BonePortion, specifying how much of the bone is represented by the segment. Bone portions can be expressed with values from >0 to 1. By combining this information with the information from the instance of :CompletenessDatum, it can be calculated how much of a bone is preserved. Accordingly, instances of :TaphonomicStateDatum can be aggregated on bone level.

 **Note**  
 The datasets of type :SkeletalInventory form a compound object with the data items of types :CompletenessDatum and :TaphonomicDatum, held together by the obo:BFO_0000050 ('part of') property. Depending on the definitions of specific types of skeletal inventories, they may contain several subclasses of :TaphonomicStateDatum.  Accordingly, bones - represented by obo:FMA_5018 ('Bone organ') - and their segments of type :BoneSegment form a unit bound by the fma:regional_part_of property.

Ontology extensions can define new types of skeletal inventories by creating subclasses of :SkeletalInventory, :CompletenessDatum, :TaphonomicStateDatum, :BoneSegment and :BonePortion.

### Skeletal inventories as parts of CRIDs

[[/ontology_basics/images/RDFBones-O_SkeletalInventory.png]]

In most cases, skeletal inventories are organised according to some reference system (cf. [[Identification and referencing systems | CRIDs]]). They are referenced by some centrally registered identifier (CRID), that is part of such a system. CRIDs are linked to the entities they reference by the obo:IAO_0000136 ('is about') property. The skeletal inventory 'hands on' this relation to the skeletal material.

### Primary skeletal inventories

[[/ontology_basics/images/RDFBones-O_PrimarySkeletalInventory.png]]

A problem imposed by the open structure of RDF models is the possibility of multiple instances representing the same object being created by different users and in different types of situations. RDFBones deals with this problem by differentiating between objects from the collections that are managed by the database system and objects from outside these collections. The only way to create instances representing collection objects is through so-called [primary registries](https://github.com/RDFBones/RDFBones-O/wiki/CRIDs#primary-crid), a special type of CRID registries linked to the respective collections. Collection material has to be referenced from these primary registries and there is no option to otherwise create instances representing collection objects.

The process of registrering skeletal material from collections that are represented by the database system is aided by subclass of :SkeletalInventory, :PrimarySkeletalInventory. Primary skeletal inventories are designed to provide basic information on the availability of skeletal material on the basis of individual bones, i.e. they use a subclass of :BoneSegment called :EntireBone, which is associated with a :BonePortion of 1. The completeness of bones is rated according to a very basic three-stage scale called :Completeness3State, comprising the following options:

* complete
* partially available
* absent

This information allows to ascertain if a certain bone is present in a body of skeletal material or not. The option 'partially available' creates a simple basis for searching matching fragments, especially useful with commingled remains. This functionality can be improved by more detailed segmentation of bones, which has to be implemented by defining more specialised skeletal inventories with extensions.

Primary skeletal inventories do not record any information on material preservation because this is a type of information specific to individual studies. The main objectives of primary inventories is to define if a certain instance is to be created or not.
