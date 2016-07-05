Study designs contain all specifications relating to a specific type of [[investigation | Investigations]]: which materials it is to be performed on, which analyses are to be performed and how, what data is produced and what they mean. The output of an investigation's [[planning process | Investigation planning]] is a study design and the fact that it puts all essential specifications in a package makes it the core component of any [[extension | Ontology extensions]] implementing a new investigation type (cf. [[Implementing investigation types | Implementing investigation types]]).

# General structure

As defined in the [[OBI | OBI]], a study design (class obo:OBI_0500000) is

> A plan specification comprised of protocols (which may specify how and what kinds of data will be gathered) that are executed as part of an investigation and is realized during a study design execution.

In fact, it is not just defined by a number of protocols (obo:OBI_0000272), but also by instances of other classes that are declared to be part of (obo:BFO_0000050) the design: obo:OBI_0001896 ('Investigation assay specification'), obo:OBI_0001892 ('Specification of data to be generated in an investigation'), obo:OBI_0000684 ('Specimen collection objective'), obo:OBI_0200166 ('Data transformation objective'), obo:OBI_0000750 ('Study design independent variable'), obo:OBI_0000751 ('Study design dependent variable') and obo:OBI_0000785 ('Study design controlled variable'). Most of these elements are related by some object property with elements that are relevant to the execution of the study design. In this way, the study design defines which elements will be available during that stage of investigation.

obo:OBI_0001896 ('Investigation assay specification'), obo:OBI_0001892 ('Specification of data to be generated in an investigation') and obo:OBI_0500000 ('Study design') itself are subclasses of obo:IAO_0000104 ('Plan specification'). This implies that their instances can have instances of obo:IAO_0000007 ('Action specification') as their parts (obo:BFO_0000050).

NOTE:  
obo:OBI_0500000 ('Study design') and all classes that define parts of it are subclasses of obo:IAO_0000033 ('Directive information entity'), which has a restriction on object property obo:IAO_0000136 ('is about') with obo:BFO_0000017 ('realizable entity') in the range. This narrows the restriction on the same property, inherited from superclass obo:IAO_0000030 ('Information content entity'), with obo:BFO_0000001 ('Entity') in the range. As a consequence, all of the classes listed above should adhere to the narrowest restriction and only be about realisable entities. This, however, is not the case. obo:OBI_0001896 ('Investigation assay specification') has a restriction on obo:IAO_0000136 ('is about') with obo:0000070 ('Assay') in the range - which is not a subclass of obo:BFO_0000017 ('realizable entity'). The same goes for obo:OBI_0001892 ('Specification of data to be generated in an investigation'), restricting obo:IAO_0000136 ('is about') with obo:IAO_0000027 ('Data item') in the range.

## Investigation assay specifications

Assays are understood to be the smallest units of scientific analysis; alternative terms provided by the [[OBI | OBI]] are 'measuring' or 'scientific observation'. They are represented by instances of the class obo:OBI_0000070 ('Assay') which are part of some study design execution. Instances of class obo:OBI_0001896 ('Investigation assay specification') provide an exact description of how the respective assays are to be carried out, possibly involving instances of class obo:IAO_0000007 ('Action specification', see above). They are related to the respective instances of class obo:OBI_0000070 ('Assay') by restrictions on the object property obo:IAO_0000136 ('is about').

## Protocols

'Protocols' are defined in the [[OBI | OBI]] as follows:

> A plan specification which has sufficient level of detail and quantitative information to communicate it between investigation agents, so that different investigation agents will reliably be able to independently reproduce the process.

Protocols can cover a wide range of issues from the composition of laboratory chemicals to instructions how to carry out a series of related observations on a skeleton. As with specifications, protocols should be as concise and specific as possible and several protocols can go into one research design.

## Variables

The declaration of variables is not just about defining the variables that are used in the investigation. This information is included in the documentation of data items used in study design execution. Most important is the information which are the independent and dependent variables in a specific research design and which variables are to be kept constant (controlled) during research design execution.

# Appropriation of the general structure to specific investigations



The [[OBI | OBI]] lists a number of types of study designs, some of which might be relevant to implementations in RDFBones. These describe different aspects of investigations. For example, the following are about research objectives:

* obo:OBI_0001337 ('Clinical history design')
* obo:OBI_0500001 ('Clinical study design')
* obo:OBI_0001293 ('Disease state design')
* obo:OBI_0001226 ('Environmental history design')
* obo:OBI_0001329 ('Family history design')
* obo:OBI_0001374 ('Injury design')
* obo:OBI_0001214 ('Normalization testing design')
* obo:OBI_0001195 ('Operator variation design')
* obo:OBI_0001328 ('Organism development design')
* obo:OBI_0001422 ('Organism part comparison design')
* obo:OBI_0001377 ('Organism status comparison design')
* obo:OBI_0001401 ('Protocol optimization design')
* obo:OBI_0001336 ('Quality control testing design')
* obo:OBI_0001426 ('Sex comparison design')
* obo:OBI_0001310 ('Species comparison design')
* obo:OBI_0001958 ('Systematic review study design')

The following are about the types of materials to be studied:

* obo:OBI_0001444 ('Genotyping design')
* obo:OBI_0001448 ('Individual genetic characteristics comparison design')

The following are about the formal strategies of investigations:

* obo:OBI_0001440 ('All pairs design')
* obo:OBI_0500017 ('Dye swap design')
* obo:OBI_0500014 ('Factorial design')
* obo:OBI_0500009 ('Loop design')
* obo:OBI_0500005 ('Matched pairs design')
* obo:OBI_0500006 ('Parallel groups design')
* obo:OBI_0500010 ('Reference design')
* obo:OBI_0500018 ('Replicate design')
* obo:OBI_0500019 ('Self vs self design')
* obo:OBI_0500020 ('Time series design')

These different aspects imply that any specific study design (instance of some subclass of obo:OBI_0500000 'Study design') might well have several superclasses.

# Implementation in RDFBones extensions

It should be possible to reuse instances of all these classes with multiple research designs. This should be taken in consideration when defining new instances. Specifications for objectives or actions should be formulated as specific and narrowly as possible. Several specifications of the same type might go into one research design, so there is no need to put all objectives or actions an investigation has or requires into one instance. 