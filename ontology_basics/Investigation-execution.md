(Study design) execution (obo:OBI_0000471) is a sub-process of [[investigations | Investigations]]. It comprises all activities related to the generation of research data and enacts a [[study design | Study designs]] which was defined during the investigation's [[planning phase | Investigation planning]]. A [[plan | Investigation planning#concretisation-plan]], set up during the same phase, contains specifications how to apply the study design to the conditions of a specific investigation.

# General structure

[[/ontology_basics/images/RDFBones-O_InvestigationExecution_GeneralStructure.png]]  
**Figure**: General structure of study design execution (cf. [[key to symbols in network graphs | Network graph legend]]).

Study design execution is structured by three main sub-processes, representing subsequent analytic steps: Specimen collection (obo:OBI\_0000679), assays (obo:OBI\_0000070) and data transformation (obo:OBI\_0200000). At the beginning of these processes stands the material to be analysed (obo:BFO\_0000040 'Material entity'), its outcome are data of the type 'Information content entity' (obo:IAO\_0000030 - more generic) or 'Data item' (obo:IAO_0000027 - numerical or categorical data).

## Specimen collection

The material to be studied in an investigation is initially screened to ascertain if all elements are appropriate for study. Reasons for exclusions might be insufficient material preservation or completeness. This process is referred to as specimen collection (obo:OBI_00000659). Which elements go into an investigation has a strong influence on its outcome, so it needs to be thoroughly documented.

The criteria for the inclusion or exclusion of material in a specimen collection process are defined as specimen collection objectives (obo:OBI_0001896) which are part of the [[study design | Study-designs]].

Input to a specimen collection process (obo:OBI\_0000295) could be any material entity (obo:BFO\_0000040), which includes all of human physical anatomy. Any element that is specified as an input to the process can potentially contribute to its output, i.e. be included in the investigation. For reasons discussed below, the output of a specimen collection process is not represented by the same instance that defined the input but is re-designated instead as a [[specimen | Investigation-execution#specimen]] (obo:OBI_0100051). Material that is excluded from an investigation is an input to a specimen collection process but do not contribute to its output.

## Specimen

All elements that are output of a [[specimen collection process | Investigation-execution#specimen-collection]] are defined as specimen (obo:OBI_0100051). There are several reasons why the output should not be defined by the same instances as the input to the process:

1. The specimen collection process might involve modifications of the material, to the effect that objects given out by the process are no longer identical to objects  entering it (e.g. application of chemicals).
2. The specimen collection process might produce a series of specimen from the same material entity, to the effect that the overall number of objects increases (e.g. preparation of a series of thin sections from the same skeletal element).
3. In blinded studies, it might be convenient to assign a new identity to specimen so that researchers do not easily recognise them.

The [[OBI | OBI]] defines several subclasses of obo:OBI_0100051 ('specimen'), some of which might be relevant in the context of RDFBones:

* obo:OBI_0000747 ('Material sample')
   * obo:OBI_0000671 ('Sample from organism')
* obo:OBI_0000953 ('Processed specimen')
* obo:OBI_0001479 ('Specimen from organism')

Each specimen type has a specific evaluant role that determines a type of [[ assay | Investigation-execution#assays]] for which it is a suitable input. Which role a specimen takes on is defined with class obo:OBI\_0000067 ('Evaluant role')  by a restriction on object property obo:RO\_0000052 ('inheres in'). Another restriction, on object property obo:BFO\_0000054 ('realized in') specifies the assay type.

The connection between specimen and assay via the specimen role just expresses the potential use of a certain type of specimen in a certain type of assay, not that such an assay has actually been carried out. This event is expressed by object property obo:OBI\_0000295 ('is\_specified\_input\_of'). Which specimen type can be an input to a certain type of assay is specified with class obo:OBI\_0000070 ('Assay') by a restriction on object property obo:OBI\_0000293 ('has\_specified\_input') - the inverse property of obo:OBI\_0000295.

NOTE:  
For a lean application of the [[OBI | OBI]] in RDFBones the specification of a specimen role might seem too complicated. However, the restriction with the class representing the assay type that determines the assay's input does not have a subclass of obo:OBI\_0100051 ('Specimen') in its range, but a subclass of obo:BFO\_0000040 ('Material entity') that is also bearer of (obo:RO\_0000053, the inverse property of obo:RO\_0000052 'inheres in') an evaluant role. Dropping the concept of the evaluant role would render the resulting data incompatible with the [[OBI | OBI]].

## Assays

[[Assays | Assays]] represent all kinds of assessments that determine certain qualities of a [[specimen | Investigation-execution#specimen]]. They take a specimen as their input and produce data about (obo:IAO\_0000030) this specimen.

The output of all assays is an instance of class obo:IAO\_0000030 ('Information content entity') or of one of its subclasses. For assays that conduct some kind of measurement or classified assessment, this will be som subclass of obo:IAO\_0000109 ('Measurement datum'), covering both numerical and categorical output (cf. [[How data are represented in the OBI | Data-in-OBI]]). For other assays, the output will be represented by a subclass of obo:IAO\_0000300 ('Textual entity') and contain a free-text account of observations. Assays can have multiple outputs, comprising both measurement data and accompanying descriptions. The output of an assay is defined with the class representing the assay by means of restrictions on the object property obo:OBI\_0000299 ('has\_specified\_output').

Measurement data (in the sense of class obo:IAO\_0000109) can be an input of [[data transformations | Investigation-execution#data-transformations]]. For textual entities (in the sense of class obo:IAO\_0000300) this would not make sense.

The type(s) of output data also determine which kinds of conclusions can be inferred from them.

## Data transformations

Data items (in the sense of class obo:IAO\_0000027) from the output of [[assays | Investigation-execution#assays]] can be further processed by means of data transformations (obo:OBI_0200000). These are bluntly defined in the [[OBI | OBI]] as follows:

> A planned process that produces output data from input data.

Data transformations incorporate manipulations like changing individual data items by application of some mathematical term or merging several data items into one calculation. The [[OBI | OBI]] defines a large number of subclasses for class obo:OBI\_0200000 ('Data transformation'), some of which might be relevant in the context of RDFBones. The objectives of individual types of data transformation are specified with the respective instances of class obo:OBI_0200166 ('Data transformation objective'), which are part of the [[study design | Study-designs]].

Data transformations always have data items (in the sense of class obo:IAO\_0000027) as output. These can go into conclusion processes of type obo:OBI\_0000338 ('Drawing a conclusion based on data') or of type obo:OBI_0001834 ('Drawing a conclusion'), if the conclusion also requires input that is neither numeric nor categorical.

# Accommodation of the general structure to specific types of investigations

The Sub-processes of the study design execution are repeated on the basis of individual skeletal elements, specimen or information entities.

[[Specimen collection processes | Investigation-execution#specimen-collection]] determine if a certain skeletal entity is applicable to participate in the investigation at hand. This skeletal entity might be an individual bone, a functional skeletal region (e.g. a joint) or a whole skeleton representing an individual. Depending on the aims of the investigation, several observations on different skeletal elements might determine if an entity is suitable or not. Consequently, the number of entities that are defined as input for specimen collection may vary between investigation types.

One specimen collection process decides on all material entities that are its input. Consequently, it only makes sense to define several input elements if their concurrent suitability is essential. If individual elements can qualify while others might be rejected, these entities need to have different selection processes defined.

The number of specimen emanating from one collection process can also vary. They need to be defined in a way that all assays in an investigation have their proper input. Also, during the specimen collection process, several specimen might be produced from one skeletal element, e.g. in the preparation of thin sections.

Ideally, only one specimen should be the input of an assay, as the material was explicitly defined for this purpose. The output however, might contain any number of information content entities.

Data transformations can transform any number of data items into any number of other data items.

# Implementation in RDFBones extensions

[[/ontology_basics/images/RDFBones-O_InvestigationExecution_ExtensionsInstances.png]]  
**Figure**: Implementation of study design execution in RDFBones extensions and creation of instances (cf. [[key to symbols in network graphs | Network graph legend]])

For each investigation type, a specific subclass of class obo:OBI_0000471 ('Study design execution') has to be created, instances of this class are created automatically (cf. [[Investigations | Investigations]], this is not shown in the figure above).

For each specimen collection process, a subclass of class obo:OBI\_0000659 ('Specimen collection process') has to be defined. Existing subclasses from other extensions can be reused or a new class created. Restrictions on object property obo:OBI\_0000293 ('has\_specified\_input') define which types of skeletal elements can be an input to the process and which types of specimen can be its output.

In the figure above, there are three instances ('MCP 1', 'MCP 2' and 'MCP 3') of the same type of specimen collection process (ext:SpecimenCollectionInvestigationType1). They have instances of the same skeletal element ('Bone 1', 'Bone 2' and 'Bone 3') as input. Only 'MCP 1' and 'MCP 3' have a specimen of type ext:SpecimenType1 as output. In 'MCP 2', the material is excluded from investigation.

Subclasses of class obo:OBI\_0100051 ('Specimen') have restrictions on object property obo:OBI\_0000295 ('is\_specified\_input\_of'),  defining for which types of assays the respective specimen can be an input. The ranges of these restrictions may consist of existing assays defined in other extensions or can be newly created. Subclasses of class obo:OBI\_0000070 ('Assay') have restrictions on object property obo:OBI\_0000299 ('has\_specified\_output'), defining what types of information content entities are the output of the respective assay.

In the figure above, there are two types of assays, defined by the classes ext:Assay1 and ext:Assay2. Instances of class ext:SpecimenType1 can be an input for both these assays. Assay 2 has instances ('Datum 1' and 'Datum 2') of a subclass of class obo:IAO\_0000027 ('Data item') as output, Assay 1 a more generic information content entity ('Info 1' and 'Info 2', instances of some subclass of class obo:IAO_0000030).

If data transformations are needed, subclasses of obo:OBI\_0200000 ('Data transformation') can be either reused from the core ontology or other extensions or specifically created. They have restrictions on object property obo:OBI\_0000293 ('has\_specified\_input') to define their input and on object property obo:OBI\_0000299 ('has\_specified_output') to define their output.

In the figure above, class ext:DataTransformation1 defines a data transformation that accepts the output from the assays 'Assay 2.1' and 'Assay 2.2' ('Datum 1' and 'Datum 2') as input. Two instances of ext:DataTransformation1 ('Transform 1' and 'Transform 2') transform these data items into other data items ('Datum 3' and 'Datum 4').
