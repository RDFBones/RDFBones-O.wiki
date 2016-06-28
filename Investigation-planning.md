'Planning' (class obo:OBI_0000066) is a sub-process of [[investigations | Investigations]]. It comprises all preparations of an investigation that are undertaken before work on the material to be studied begins.

# General structure

[[/ontology_basics/images/RDFBones-O_InvestigationPlanning_GeneralStructure.png]]  
**Figure**: General structure of investigation planning (cf. [[key to symbols in network graphs | Network graph legend]]).

It has one or more hypotheses (class obo:OBI_0001908 'Testable hypothesis') as input and a study design specification (obo:OBI_0500000 'Study design') as output. The study design, in turn, is appropriated to a specific investigation by means of a study plan (obo:OBI_0000260 'Plan'). This plan is the basis for the execution of the investigation (obo:OBI_0000471 'Study design execution').

## Input: testable hypotheses

In biological anthropology, it is not always common practice to formulate a hypothesis that is to be verified or falsified by an investigation. Also, in the rather narrow understanding of 'investigation' in the context of RDFBones (cf. [[investigations | Investigations]]), hypotheses might not always be testable or hypothesis testing might not be the intent of an investigation. For example, age estimation from skeletal remains is based on a number of hypotheses that are generally testable. However, carrying out an osteological age estimation does not test these hypotheses, but is solely carried out to obtain age estimation ranges for the skeletal individuals under investigation.

Only hypotheses that can be tested by a specific investigation should be identified as input of this investigation. On the other hand, it is possible that several hypotheses might be tested in one investigation.

## Output: study design

As specified in the [[OBI | OBI]], study designs are defined by a number of classes that are declared to be part of (obo:BFO_0000050) the design: obo:IAO_0000005 ('Objective specification'), obo:IAO_0000007 ('Action specification'), obo:OBI_0000272 ('Protocol'), obo:OBI_0000750 ('Study design independent variable'), obo:OBI_0000751 ('Study design dependent variable') and obo:OBI_0000785 ('Study design controlled variable').

It should be possible to reuse instances of all these classes with multiple research designs. This should be taken in consideration when defining new instances. Specifications for objectives or actions should be formulated as specific and narrowly as possible. Several specifications of the same type might go into one research design, so there is no need to put all objectives or actions an investigation has or requires into one instance. 'Protocols' are defined in the [[OBI | OBI]] as follows:

> A plan specification which has sufficient level of detail and quantitative information to communicate it between investigation agents, so that different investigation agents will reliably be able to independently reproduce the process.

Protocols can cover a wide range of issues from the composition of laboratory chemicals to instructions how to carry out a series of related observations on a skeleton. As with specifications, protocols should be as concise and specific as possible and several protocols can go into one research design.

The declaration of variables is not just about defining the variables that are used in the investigation. This information is included in the documentation of data items used in study design execution. Most important is the information which are the independent and dependent variables in a specific research design and which variables are to be kept constant (controlled) during research design execution.

# Appropriation of the general structure to specific investigations

# Implementation in RDFBones extensions

[[/ontology_basics/images/RDFBones-O_InvestigationPlanning_ExtensionsInstances.png]]  
**Figure**: Definition of classes and instances in extensions and creation of instance data (cf. [[key to symbols in network graphs | Network graph legend]]).