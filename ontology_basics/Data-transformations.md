# Data transformations

The [[OBI | OBI]] defines data transformations (in the sense of class obo:OBI\_0200000) bluntly as follows:

> A planned process that produces output data from input data.

Data transformations are part of the [[execution | Investigation-execution]] of some [[investigation | Investigations]] and incorporate manipulations like changing individual data items by application of some algorithm or merging several data items into one calculation.

[[/ontology_basics/images/RDFBones-O_DataTransformations_GeneralStructure.png]]  
**Figure**: General structure of data transformations (cf. [[key to symbols in network graphs | Network graph legend]]).

Data transformations take instances of class obo:IAO\_0000109 ('Measurement datum') as input and produce instances of class obo:IAO\_0000027 ('Data item') as output. The objectives of individual types of data transformation are specified (obo:OBI\_0000417 'achieves\_planned\_objective') by the respective instances of class obo:OBI\_0200166 ('Data transformation objective'), which are part of the [[study design | Study-designs]].