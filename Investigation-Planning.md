'Planning' (class obo:OBI_0000066) is a sub-process of [[investigations | Investigations]]. It comprises all preparations of an investigation that are undertaken before work on the material to be studied begins.

# General structure

[[/ontology_basics/images/RDFBones-O_InvestigationPlanning_GeneralStructure.png]]  
**Figure**: General structure of investigation planning (cf. [[key to symbols in network graphs | Network graph legend]]).

It has one or more hypotheses (class obo:OBI_0001908 'Testable hypothesis') as input and a study design specification (obo:OBI_0500000 'Study design') as output. The study design, in turn, is appropriated to a specific investigation by means of a study plan (obo:OBI_0000260 'Plan'). This plan is the basis for the execution of the investigation (obo:OBI_0000471 'Study design execution').

## Input: testable hypotheses

In biological anthropology, it is not always common practice to formulate a hypothesis that is to be verified or falsified by an investigation. Also, in the rather narrow understanding of 'investigation' in the context of RDFBones (cf. [[investigations | Investigations]], hypotheses might not always be testable or hypothesis testing might not the intent of an investigation. For example, age estimation from skeletal remains is based on a number of hypotheses that are generally testable. However, carrying out an osteological age estimation does not test these hypotheses but is solely carried out to obtain age estimation ranges for the skeletal individuals under investigation.

# Appropriation of the general structure to specific investigations

# Implementation in RDFBones extensions

[[/ontology_basics/images/RDFBones-O_InvestigationPlanning_ExtensionsInstances.png]]  
**Figure**: Definition of classes and instances in extensions and creation of instance data (cf. [[key to symbols in network graphs | Network graph legend]]).