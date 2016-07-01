This page describes steps in writing [[RDFBones extensions | Ontology extensions]] implementing new types of [[investigations | Investigations]]).

By way of illustration, it is assumed here that an investigation type called "investigation type 1" is being implemented in an extension called "extension 1" with uri http://w3id.org/rdfbones/extensions/extension_1:

```rdf
<?xml version="1.0"?>
<rdf:RDF xmlns="http://w3id.org/rdfbones/extensions/extension_1#"
     xml:base="http://w3id.org/rdfbones/extensions/extension_1"
     xmlns:obo="http://purl.obolibrary.org/obo/"
     xmlns:owl="http://www.w3.org/2002/07/owl#"
     xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
     xmlns:rdfs="http://www.w3.org/2000/01/rdf-schema#"
     xmlns:vivo="http://vivoweb.org/ontology/core#">
    <owl:Ontology rdf:about="http://w3id.org/rdfbones/extensions/extension_1"/>
```

####Investigation type class

Create a subclass of obo:OBI_0000066 ('Investigation') or one of its subclasses (cf. [[Investigations | Investigations#implementing-investigations-through-rdfbones-extensions]]).

```rdf
    <owl:Class rdf:about="http://w3id.org/rdfbones/extensions/extension_1#InvestigationType1">
        <vivo:description xml:lang="en">Text describing Investigation type 1.</vivo:description>
        <rdfs:label xml:lang="en">Investigation type 1</rdfs:label>
    </owl:Class>
```

####Testable hypotheses

Decide if the investigation type to be implemented tests a hypothesis or not (cf. [[Investigation planning | Investigation planning#accommodation-of-the-general-structure-to-specific-types-of-investigations]]). If so, define a number of instances of class obo:OBI_0001908 ('Testable hypothesis') as input for the planning process (cf. [[Investigation planning | Investigation planning#implementation-in-rdfbones-extensions]]). You can either choose existing instances from other extensions or create new ones if the hypotheses you are looking for are not represented anywhere.

```rdf
    <owl:NamedIndividual rdf:about="http://w3id.org/rdfbones/extensions/extension_1#Hypothesis1">
        <rdf:type rdf:resource="http://purl.obolibrary.org/obo/OBI_0001908"/>
        </rdf:type>
        <vivo:description xml:lang="en">Text describing instance 'Hypothesis 1'.</vivo:description>
        <rdfs:label xml:lang="en">Hypothesis 1</rdfs:label>
    </owl:NamedIndividual>
```

##### Relate hypotheses classes to relevant entities

If you created new instances, decide for each of them which subclasses of class obo:BFO_0000001 ('Entity') represent concepts that are relevant to the hypothesis. You can either choose existing classes from the [[core ontology | Core ontology]] and from other [[extensions | Ontology extensions]] or create new ones. For each hypothesis, relate the instance representing the hypothesis (here: 'Hypothesis 1') to the relevant classes, using the object property obo:IAO_0000136 ('is about'). Here, 'Hypothesis 1' is about exactly one frontal bone:

```rdf
    <rdf:Description rdf:about="http://w3id.org/rdfbones/extensions/extension_1#Hypothesis1">
        <rdf:type>
            <owl:Restriction>
                <owl:onProperty rdf:resource="http://w3id.org/rdfbones/extensions/extension_1#about"/>
                <owl:someValuesFrom rdf:resource="http://purl.obolibrary.org/obo/FMA_52734"/>
            </owl:Restriction>
        </rdf:type>
        <rdf:type>
            <owl:Restriction>
                <owl:onProperty rdf:resource="http://w3id.org/rdfbones/extensions/extension_1#about"/>
                <owl:qualifiedCardinality rdf:datatype="http://www.w3.org/2001/XMLSchema#nonNegativeInteger">1</owl:qualifiedCardinality>
                <owl:onClass rdf:resource="http://purl.obolibrary.org/obo/FMA_52734"/>
            </owl:Restriction>
        </rdf:type>
    </rdf:Description>
```

#### Study design

Create an instance of obo:OBI_0500000 ('Study design') or one of its subclasses in order to define a study design that is unique to the investigation type (here: ext:InvestigationType1; cf. [[Investigation planning | Investigation planning#implementation-in-rdfbones-extensions]]).

```rdf
    <owl:NamedIndividual rdf:about="http://w3id.org/rdfbones/extensions/extension_1#StudyDesignInvestigationType1">
        <rdf:type rdf:resource="http://purl.obolibrary.org/obo/OBI_0500000"/>
        </rdf:type>
        <vivo:description xml:lang="en">Text describing instance 'Study design investigation type 1'.</vivo:description>
        <rdfs:label xml:lang="en">Study design investigation type 1</rdfs:label>
    </owl:NamedIndividual>
```

1. **Planning class**  
Create a subclass of obo:OBI_0000339 ('Planning') in order to define specifications relating to the planning process of the new investigation type. Here: `ext:PlanningInvestigationType1 rdfs:subClassOf obo:OBI_0000339` (cf. [[Investigation planning | Investigation planning#implementation-in-rdfbones-extensions]]).

  1. **Relate the planning class to the investigation class**  
Create a relation between this class and the class representing the investigation type (here: ext:InvestigationType1) by using the object property obo:BFO_0000050 ('part of'). Here: `ext:PlanningInvestigationType1 obo:BFO_0000050 ext:InvestigationType1` (cf. [[Investigations | Investigations#implementing-investigations-through-rdfbones-extensions]]).

  1. **Relate hypotheses to the planning class**  
Create restrictions for the planning class (here: ext:PlanningInvestigationType1) on the object property obo:OBI_0000293 ('has_specified_input') with the hypotheses defined above in the ranges.

  1. **Relate study design to the planning class**  
Create a restriction for the planning class (here: ext:PlanningInvestigationType1) on the object property obo:OBI_0000299 ('has specified output') with the study design defined above (here: 'Study design investigation type 1') in the range.

1. **Study design execution class**  
Create a subclass of obo:OBI_0000471 ('Study design execution') in order to define specifications relating to the execution of an investigation. In the current example, this class is called ext:ExecutionInvestigationType1 (cf. [[Investigation planning | Investigation planning#implementation-in-rdfbones-extensions]]).

  1. **Relate the execution class to the investigation type class**  
Create a relation between this class and the class representing the investigation type (here: ext:InvestigationType1) by using the object property obo:BFO_0000050 ('part of'): `ext:ExecutionInvestigationType1 obo:BFO_0000050 ext:InvestigationType1`

1. ```  
code 1anfei  
code 2 neinf
```

1.