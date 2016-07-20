Assays are processes, carried out to assess a certain quality of a specimen in an investigation. This includes observations, measurements, analyses and similar actions. Assays are part of an [[investigation's | Investigations]] [[study design execution process | Investigation-execution]].

The [[OBI | OBI]] defines an assay (obo:OBI_0000070) as follows:

> A planned process with the objective to produce information about the material entity that is the evaluant, by physically examining it or its proxies.
	
The evaluant, in this case, is the [[specimen | Investigation-execution#specimen]] under investigation.

# Assay types

The broad definition of 'assay' (see above) incorporates all kinds of assessments from simple observations to analytic procedures. The [[OBI | OBI]] defines a number of subclasses of obo:OBI_0000070 ('Assay'), some of which might be relevant in the context of RDFBones:

* obo:OBI_0001158 ('Age measurement assay')
* obo:OBI_0000443 ('Analyte assay')
    * obo:OBI_0000435 ('Genotyping assay')
	
# Semantic relations

[[/ontology_basics/images/RDFBones-O_Assays.png]]  
**Figure**: Class obo:OBI_0000070 ('Assay') and its relations to other classes (cf. [[key to symbols in network graphs | Network graph legend]]).

Assays (obo:OBI_0000070) are sub-processes (obo:BFO_0000050 'part of') of an [[investigation's | Investigations]] [[study design execution | Investigation-execution]] (obo:OBI_0000471). They take a specimen (obo:OBI_0100051) as their input and produce a number of information content entities (obo:IAO_0000030) as output. Specimen and assay are additionally related through the evaluant role (obo:OBI_0000067) which inheres in (obo:RO_0000052) the specimen and is realised in (obo:BFO_0000054) the assay.

How an assay is to be carried out exactly is described by the instance of class obo:BFO_0001896 ('Investigation assay specification') that is about (obo:IAO_0000136) the assay and which is part of an [[investigation's | Investigations]]  [[study design | Study-designs]].

Instruments used in carrying out an assay can be specified as instances of class obo:OBI_0000968 ('Device') that are declared to participate in (obo:RO_0000056) the assay. Devices have (obo:RO_0000085 #has function') a specific function (obo:BFO_0000034).
