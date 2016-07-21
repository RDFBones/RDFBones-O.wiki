# Data transformations

The [[OBI | OBI]] defines data transformations (in the sense of class obo:OBI\_0200000) bluntly as follows:

> A planned process that produces output data from input data.

Data transformations are part of the [[execution | Investigation-execution]] of some [[investigation | Investigations]] and incorporate manipulations like changing individual data items by application of some algorithm or merging several data items into one calculation.

[[/ontology_basics/images/RDFBones-O_DataTransformations_GeneralStructure.png]]  
**Figure**: General structure of data transformations (cf. [[key to symbols in network graphs | Network graph legend]]).

Data transformations take instances of class obo:IAO\_0000109 ('Measurement datum') as input and produce instances of class obo:IAO\_0000027 ('Data item') as output. The objectives of individual types of data transformation are specified (obo:OBI\_0000417 'achieves\_planned\_objective') by the respective instances of class obo:OBI\_0200166 ('Data transformation objective'), which are part of the [[study design | Study-designs]].

It is possible to specify the algorithm(s) (obo:IAO\_0000064) which are employed in a certain type of data transformation. However, the relationship is not direct. Algorithms need an objective specification (obo:IAO\_0000005) defined as their part (obo:BFO\_0000051). They are concretised (obo:RO\_0000059) by an instance of type obo:BFO\_0000017 ('Realizable entity'). It is this concretisation that is realised (obo:BFO\_0000055 'realizes') by the data transformation, not the algorithm itself.

NOTE:  
This pattern, requiring an objective specification for algorithms and relating them to a data transformation via some concretisation, is prescribed by the following restriction with class obo:OBI\_0200000 ('Data transformation'):

    realizes some
        (concretizes some
            (algorithm and ('has part' some 'objective specification'))
        )

It cannot be skipped without loosing compatibility with the [[OBI | OBI]].

The [[OBI | OBI]] defines a large number of subclasses for class obo:OBI\_0200000 ('Data transformation'), some of which might be relevant in the context of RDFBones.