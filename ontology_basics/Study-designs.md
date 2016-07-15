Study designs contain all specifications relating to a specific type of [[investigation | Investigations]]: which materials it is to be performed on, which analyses are to be performed and how, what data is produced and what they mean. The output of an investigation's [[planning process | Investigation planning]] is a study design and the fact that it puts all essential specifications in a package makes it the core component of any [[extension | Ontology extensions]] implementing a new investigation type (cf. [[Implementing investigation types | Implementing investigation types]]).

# General structure

[[/ontology_basics/images/RDFBones-O_StudyDesigns_GeneralStructure.png]]  
**Figure**: General structure of study designs (cf. [[key to symbols in network graphs | Network graph legend]]).

As defined in the [[OBI | OBI]], a study design (class obo:OBI_0500000) is

> A plan specification comprised of protocols (which may specify how and what kinds of data will be gathered) that are executed as part of an investigation and is realized during a study design execution.

In fact, it is not just defined by a number of protocols (obo:OBI_0000272), but also by instances of other classes that are declared to be part of (obo:BFO_0000050) the design: obo:OBI_0001896 ('Investigation assay specification'), obo:OBI_0001892 ('Specification of data to be generated in an investigation'), obo:OBI_0000684 ('Specimen collection objective'), obo:OBI_0200166 ('Data transformation objective'), obo:OBI_0000750 ('Study design independent variable'), obo:OBI_0000751 ('Study design dependent variable') and obo:OBI_0000785 ('Study design controlled variable'). Most of these elements are related by some object property with elements that are relevant to the execution of the study design.

obo:OBI_0001896 ('Investigation assay specification'), obo:OBI_0000272 ('Protocol') and obo:OBI_0500000 ('Study design') itself are subclasses of obo:IAO_0000104 ('Plan specification'). This implies that their instances can have instances of obo:IAO_0000007 ('Action specification') as their parts (obo:BFO_0000050).

Instances of the classes obo:OBI_0001896 ('Investigation assay specification') and obo:OBI_0001892 ('Specification of data to be generated in an investigation'), by being part of a study design, define exactly which assays or data items play a role in an investigation. The other specifications that can be part of a study design characterise the design and help to identify designs that are based on similar requirements and assumptions. But which elements (e.g. types of specimen collection processes or data transformations) are part of an investigation is defined by which of these elements are defined to be part of the investigation's study design execution process, not in the study design. Note that this distinction is not determined by whether specification classes are subclasses of either obo:IAO_0000104 ('Plan specification') or obo:IAO_0000005 ('Objective specification'). Note also that all parts of an investigation's study design execution process, including those specified by the classes obo:OBI_0001896 ('Investigation assay specification') and obo:OBI_0001892 ('Specification of data to be generated in an investigation'), are also defined as such with that process itself. So, technically the study design is not needed for specifying an investigation's components, rather to document them.

## Investigation assay specifications

Assays are understood to be the smallest units of scientific analysis; alternative terms provided by the [[OBI | OBI]] are 'measuring' or 'scientific observation'. They are represented by instances of the class obo:OBI_0000070 ('Assay') which are part of some study design execution. Instances of class obo:OBI_0001896 ('Investigation assay specification') provide an exact description of how the respective assays are to be carried out, possibly involving instances of class obo:IAO_0000007 ('Action specification', see above). They are related to the respective instances of class obo:OBI_0000070 ('Assay') by restrictions on the object property obo:IAO_0000136 ('is about'). Technically, the restricted object property relation could refer to several assays but it makes more sense to have one specification for exactly one assay. So, which assay specifications are contained in a study design specifies which assays will be carried out during study design execution ([[see above | Study designs#general-structure]]).

## Specimen collection objectives

The [[OBI | OBI]] defines a specimen collection objective (obo:OBI_0000684) as

> A objective specification to obtain a material entity for potential use as an input during an investigation.

The examples of usage given there are rather generic:

> The objective to collect bits of excrement in the rainforest.  
> The objective to obtain a blood sample from a patient.

Several specimen collection procedures could fulfil these objectives. Which one is to be used in a specific type of investigation is specified by which subclass of obo:OBI_0000659 ('Specimen collection process') is part of the investigation type's study design execution process. These are related to the respective instances of obo:OBI_0000684 ('Specimen collection objective') by restrictions on the object property obo:OBI_0000417 ('achieves_planned_objective').

So specimen collection objectives do not specify which type of specimen collection process (obo:OBI_0000659) is to be carried out in an investigation. But they can be used to identify study designs that are based on the same requirements regarding the material to be studied ([[see above | Study designs#general-structure]]).

## Specification of data

The [[OBI | OBI]] defines a 'specification of data to be generated in an investigation' (obo:OBI_0001892) as

> An objective specification which indicates the type of data that will be generated and submitted to a database.

The term 'type of data', here, is rather narrowly defined, as obo:OBI_0001892 ('Specification of data to be generated in an investigation') has a restriction on the object property obo:IAO_0000136 ('is about') with the class obo:IAO_0000027 ('Data item') in the range. Technically, the restricted object property relation could refer to several data items but it makes more sense to have one specification for exactly one item. If this is so, the data specifications that are part of a study design also define which data items will be generated in an investigation's study design execution process ([[see above | Study designs#general-structure]]).

## Data transformation objectives

Class obo:OBI_0200166 ('Data transformation objective') is defined in the [[OBI | OBI]] as

> An objective specification [of a] transformation [of] input data into output data

(missing words added according to assumed meaning).

Data transformations (obo:OBI_0200000) are statistical operations that have one or more data items (obo:IAO_0000027) both as input and as output. In investigations, they describe how measurement data are to be aggregated and otherwise processed. Note that data items (in the sense of obo:IAO_0000027) include categorical data. So data transformations might also formulate conclusions drawn from state assessments (though this is not represented in the [[OBI | OBI]] subclasses of obo:OBI_0200166 ('Data transformation objective', [[see below | Study designs#types-of-data-transformation-objectives]]). With such processes, exact definitions of data transformation objectives is especially important.

Instances of the class obo:OBI_0200000 ('Data transformation') are related to their respective instances of the class obo:OBI_0200166 ('Data transformation objective') with restrictions on the object property obo:OBI_0000417 ('achieves_planned_objective'). So data transformation objectives help to identify study designs or data transformations that have the same objectives, but they do not define the types of data transformations that are performed in an investigation ([[see above | Study designs#general-structure]]).

## Protocols

'Protocols' are defined in the [[OBI | OBI]] as follows:

> A plan specification which has sufficient level of detail and quantitative information to communicate it between investigation agents, so that different investigation agents will reliably be able to independently reproduce the process.

Protocols can cover a wide range of issues from the composition of laboratory chemicals to instructions how to carry out a series of related observations on a skeleton. Protocols might be published and implemented by an investigation type. Several protocols can go into one research design.

## Variables

Instances of the classes obo:OBI_0000750 ('Study design independent variable'), obo:OBI_0000751 ('Study design dependent variable') and obo:OBI_0000785 ('Study design controlled variable') describe the variables used in a certain investigation type. The declaration of variables is not just about defining their meaning. This information is included in the documentation of data items used in study design execution. Most important is the information which are the independent and dependent variables in a specific research design and which variables are to be kept constant (controlled) during research design execution.

# Accommodation of the general structure to specific investigations

## Types of study designs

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

These different aspects imply that any specific study design (instance of some subclass of obo:OBI_0500000 'Study design') might well have several superclasses (e.g. in terms of research objectives, material requirements and formal strategies).

Additional subclasses need to be defined to cover the range required by osteological studies.

## Types of data transformation objectives

There are several subclasses, some of which are of interest in the context of RDFBones:

* obo:OBI_0000425 ('Averaging objective')
* obo:OBI_0200177 ('Center calculation objective')
* obo:OBI_0200178 ('Class discovery objective')
* obo:OBI_0200179 ('Class prediction objective')
* obo:OBI_0200168 ('Correction objective')
  * obo:OBI_0200173 ('Background correction objective')
  * obo:OBI_0200186 ('Error correction objective')
* obo:OBI_0200196 ('Correlation study objective')
* obo:OBI_0200174 ('Curve fitting objective')
* obo:OBI_0200167 ('Data normalization objective')
* obo:OBI_0200078 ('Descriptive statistical calculation objective')
* obo:OBI_0200005 ('Feature extraction objective')
* obo:OBI_0200091 ('Inter-rater reliability objective')
* obo:OBI_0200189 ('Merging objective')
* obo:OBI_0200172 ('Partitioning objective')
  * obo:OBI_0200188 ('Cross validation objective')
* obo:OBI_0200868 ('Pattern matching objective')
* obo:OBI_0200183 ('Scaling objective')
* obo:OBI_0200180 ('Spread calculation objective')
* obo:OBI_0000675 ('Statistical hypothesis test objective')
* obo:OBI_0200083 ('Survival analysis objective')

Other subclasses might also be relevant with specific research topics. Note that the subclass tree might be prone to revision. For example, obo:OBI_0000425 ('Averaging objective'), obo:OBI_0200177 ('Center calculation objective') and obo:OBI_0200180 ('Spread calculation objective') could be seen as subclasses of obo:OBI_0200078 ('Descriptive statistical calculation objective').

To cover objectives common in osteological research,  additional objectives about the processing of categorical data need to be defined.

# Implementation in RDFBones extensions

[[/ontology_basics/images/RDFBones-O_StudyDesigns_ExtensionsInstances.png]]  
**Figure**: Definition of instances in extensions (cf. [[key to symbols in network graphs | Network graph legend]]).

RDFBones [[extensions | Ontology extensions]] implement not more than one specific type of study design. This implies that both the study design and all elements that are part of the design need to appear as instances in the extension. While the instance representing the study design itself has to be defined by the extension, all the others can either be taken from other extensions or newly defined.

The fact that all instances concerned with describing research designs are to be reused should be taken in consideration when defining new such instances. Specifications for objectives or actions need to be formulated as specific and narrowly as possible. Several specifications of the same type can go into one research design, so there is no need to put all objectives or actions an investigation has or requires into one instance.