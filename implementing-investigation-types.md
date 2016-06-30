This page describes steps in writing [[RDFBones extensions | Ontology extensions]] implementing a new type of investigation (cf. [[Investigations | Investigations]]). By way of illustration, it is assumed here that an investigation type called "investigation type 1" is being implemented in an extension with namespace prefix 'ext:'.

1. **Class representing the investigation type**  
Create a subclass of obo:OBI_0000066 ('Investigation') or one of its subclasses. In the current example, this class is called ext:InvestigationType1.

1. **Classes representing testable hypotheses**  
Decide if the investigation type to be implemented tests a hypothesis or not (cf. [[Investigation planning | Investigation planning]]. If so, define a number of instances of class obo:OBI_0001908 ('Testable hypothesis') as input for the planning process. You can either choose existing instances from other extensions or create new ones if the hypotheses you are looking for are not represented anywhere (here: 'Hypothesis 1'). If you create new classes, follow these sub-items:

  1. **Relate hypotheses to relevant entities**  
For each newly created instance, decide which subclasses of class obo:BFO_0000001 ('Entity') represent concepts that are relevant to the hypothesis. You can either choose existing classes from the [[core ontology | Core ontology]] and from other [[extensions | Ontology extensions]] or create new ones. Relate the instance representing the hypothesis (here: 'Hypothesis 1') to the relevant classes, using the object property obo:IAO_0000136 ('is about'). Cf. [[Investigation planning | Investigation planning]] for instructions how to relate an instance to a class.

1. **Class representing investigation planning**  
Create a subclass of obo:OBI_0000339 ('Planning') in order to define specifications relating to the [[planning process | Investigation planning]] of the new investigation type. In the current example, this class is called ext:PlanningInvestigationType1.

  1. **Relate the planning class to the investigation class**  
Create a relation between this class and the class representing the investigation type (here: ext:InvestigationType1) by using the object property obo:BFO_0000050 ('part of'): `ext:PlanningInvestigationType1 obo:BFO_0000050 ext:InvestigationType1`

  1. **Relate hypotheses to the planning class**  
Create restrictions for the planning class on the object property obo:OBI_0000293 ('has_specified_input') with the hypothesis defined above in the range. Cf. [[Investigation planning | Investigation planning]] for instructions how to relate a class to an instance.

1. **Class representing study design execution**  
Create a subclass of obo:OBI_0000471 ('Study design execution') in order to define specifications relating to the execution of an investigation. In the current example, this class is called ext:ExecutionInvestigationType1.

  1. **Relate the execution class to the investigation class**  
Create a relation between this class and the class representing the investigation type (here: ext:InvestigationType1) by using the object property obo:BFO_0000050 ('part of'): `ext:ExecutionInvestigationType1 obo:BFO_0000050 ext:InvestigationType1`