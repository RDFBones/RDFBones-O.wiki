### Primary skeletal inventories

Analogous to the concept of primary registries (cf. [[Identification and referencing systems | CRIDs]]), there is a special type of skeletal inventory: primary skeletal inventories. Their purpose is to create data instances for the skeletal elements in a collection which then can be referenced in various studies. To make sure that all primary data is directly compatible, primary skeletal inventories record material on bone level, i.e. no bone segments can be addressed. It is necessary to discern if a bone is present in its entirety or just in parts. With incomplete bones, there is a danger of registering various fragments of the same bone as separate bone instances. This is particularly relevant for commingled bone assemblages. Primary skeletal inventories do not record information on material preservation.

[[/ontology_basics/images/RDFBones-O_PrimarySkeletalInventory.png]]

**Figure**: General structure of primary skeletal inventories (cf. [[key to symbols in network graphs | Network graph legend]]).

Primary skeletal inventories (:PrimarySkeletalInventory) are referenced by a centrally registered identifier (obo:IAO_0000577 'Centrally registered identifier') that denotes a registry (obo:IAO_0000579 'centrally registered identifier registry') which acts as primary registry (:PrimaryRegistry) for a collection (cf. [[Identification and referencing systems | CRIDs]]). They are composed of categorical data items (:Completeness2State) that can have either of the two categorical labels 'complete' and 'partly present' (cf. [[How data are represented in OBI | Data-in-OBI]]). All data refer to subclasses of either :EntireBoneOrgan or :EntireBonyPartOfBoneOrgan or their subclasses, implying the values for :bonePortion and :bonyPartOfBonePortion, respectively, to be 1.0.

#### Worked Example

The following graph illustrates classes and instances in a simple primary skeletal inventory. The rectangle contains data instances (edged boxes), outside the rectangle the containing classes (rounded edges) and their relations are depicted. The example contains two bones, a frontal bone and a right parietal bone, from a batch of skeletal material, referenced by the 'Material-ID' identifier 0815. The frontal bone is complete, the right parietal bone only partially present.

[[/ontology_basics/images/RDFBones-O_PrimarySkeletalInventory-example.png]]