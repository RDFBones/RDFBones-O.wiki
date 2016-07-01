This page describes steps in writing [[RDFBones extensions | Ontology extensions]] implementing new types of [[investigations | Investigations]].

By way of illustration, it is assumed here that an investigation type called "investigation type 1" is being implemented in an extension called "Investigatino type 1" with uri http://w3id.org/rdfbones/extensions/extension_1 and namespace prefix "ext":

```rdf
<?xml version="1.0"?>
<rdf:RDF xmlns="http://w3id.org/rdfbones/extensions/InvestigationType1#"
     xml:base="http://w3id.org/rdfbones/extensions/InvestigationType1"
     xmlns:owl="http://www.w3.org/2002/07/owl#"
     xmlns:rdfs="http://www.w3.org/2000/01/rdf-schema#"
     xmlns:vitro="http://vitro.mannlib.cornell.edu/ns/vitro/0.7#"
     xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
     xmlns:xml="http://www.w3.org/XML/1998/namespace"
     xmlns:vivo="http://vivoweb.org/ontology/core#"
     xmlns:obo="http://purl.obolibrary.org/obo/"
    <owl:Ontology rdf:about="http://w3id.org/rdfbones/extensions/InvestigationType1">
        <vitro:ontologyPrefixAnnot rdf:datatype="http://www.w3.org/2000/01/rdf-schema#Literal">ext</vitro:ontologyPrefixAnnot>
        <rdfs:label xml:lang="en">Investigation type 1</rdfs:label>
    </owl:Ontology>
```

####Investigation type class

Create a subclass of obo:OBI_0000066 ('Investigation') or one of its subclasses (cf. [[Investigations | Investigations#implementing-investigations-through-rdfbones-extensions]]). Here, this class is called ext:InvestigationType1.

```rdf
    <owl:Class rdf:about="http://w3id.org/rdfbones/extensions/InvestigationType1#InvestigationType1">
        <rdfs:subClassOf rdf:resource="http://purl.obolibrary.org/obo/OBI_0000066"/>
        <obo:IAO_0000112 xml:lang="en">Examples of usage. Target group: people trying to understand the ontology and/or developing new ontologies.</obo:IAO_0000112>
        <obo:IAO_0000115 xml:lang="en">Short summary of class content to be displayed in class hieararchy window. Target group: System administrators.</obo:IAO_0000115>
        <vitro:descriptionAnnot xml:lang="en">Detailed description of class contents and usage. Target group: people trying to understand the ontology and/or developing new ontologies.</vitro:descriptionAnnot>
        <rdfs:label xml:lang="en">Investigation type 1</rdfs:label>
    </owl:Class>
```

####Testable hypotheses

Decide if the investigation type to be implemented tests a hypothesis or not (cf. [[Investigation planning | Investigation planning#accommodation-of-the-general-structure-to-specific-types-of-investigations]]). If so, define a number of instances of class obo:OBI_0001908 ('Testable hypothesis') as input for the planning process (cf. [[Investigation planning | Investigation planning#implementation-in-rdfbones-extensions]]). You can either choose existing instances from other extensions or create new ones if the hypotheses you are looking for are not represented anywhere. Here, an instance called 'Hypothesis 1' is created.

```rdf
    <owl:NamedIndividual rdf:about="http://w3id.org/rdfbones/extensions/InvestigationType1#Hypothesis_1">
        <rdf:type rdf:resource="http://purl.obolibrary.org/obo/OBI_0001908"/>
        <vivo:description xml:lang="en">Detailed description. Target group: Users.</vivo:description>
        <rdfs:label xml:lang="en">Hypothesis 1</rdfs:label>
    </owl:NamedIndividual>
```

##### Relate hypotheses to relevant entities

If you created [new instances](#testable-hypotheses), decide for each of them which subclasses of class obo:BFO_0000001 ('Entity') represent concepts that are relevant to the hypothesis. You can either choose existing classes from the [[core ontology | Core ontology]] and from other [[extensions | Ontology extensions]] or create new ones. For each instance representing a hypothesis (here: 'Hypothesis 1'), create restrictions on the object property obo:IAO_0000136 ('is about') with the relevant subclasses of obo:BFO_0000001 ('Entity') in the ranges (cf [[Investigation planning | Investigation planning#accommodation-of-the-general-structure-to-specific-types-of-investigations]]). Here, 'Hypothesis 1' is about exactly one frontal bone:

```rdf
    <rdf:Description rdf:about="http://w3id.org/rdfbones/extensions/InvestigationType1#Hypothesis_1">
        <rdf:type>
            <owl:Restriction>
                <owl:onProperty rdf:resource="http://purl.obolibrary.org/obo/IAO_0000136"/>
                <owl:someValuesFrom rdf:resource="http://purl.obolibrary.org/obo/FMA_52734"/>
            </owl:Restriction>
        </rdf:type>
        <rdf:type>
            <owl:Restriction>
                <owl:onProperty rdf:resource="http://purl.obolibrary.org/obo/IAO_0000136"/>
                <owl:qualifiedCardinality rdf:datatype="http://www.w3.org/2001/XMLSchema#nonNegativeInteger">1</owl:qualifiedCardinality>
                <owl:onClass rdf:resource="http://purl.obolibrary.org/obo/FMA_52734"/>
            </owl:Restriction>
        </rdf:type>
    </rdf:Description>
```

#### Study design

Create an instance of obo:OBI_0500000 ('Study design') or one of its subclasses in order to define a study design that is unique to the [investigation type](#investigation-type-class) (cf. [[Investigation planning | Investigation planning#implementation-in-rdfbones-extensions]]). Here, the newly created instance is called 'Study design investigation type 1'.

```rdf
    <owl:NamedIndividual rdf:about="http://w3id.org/rdfbones/extensions/InvestigationType1#StudyDesignInvestigationType1">
        <rdf:type rdf:resource="http://purl.obolibrary.org/obo/OBI_0500000"/>
        <vivo:description xml:lang="en">Detailed description. Target group: Users.</vivo:description>
        <rdfs:label xml:lang="en">Study design investigation type 1</rdfs:label>
    </owl:NamedIndividual>
```

#### Planning class

Create a subclass of obo:OBI_0000339 ('Planning') in order to define specifications relating to the planning process of the [new investigation type](#investigation-type-class) (cf. [[Investigation planning | Investigation planning#implementation-in-rdfbones-extensions]]). Here, the newly created subclass is called ext:PlanningInvestigationType1.

```rdf
    <owl:Class rdf:about="http://w3id.org/rdfbones/extensions/InvestigationType1#PlanningInvestigationType1">
        <rdfs:subClassOf rdf:resource="http://purl.obolibrary.org/obo/OBI_0000339"/>
        <obo:IAO_0000112 xml:lang="en">Examples of usage. Target group: people trying to understand the ontology and/or developing new ontologies.</obo:IAO_0000112>
        <obo:IAO_0000115 xml:lang="en">Short summary of class content to be displayed in class hieararchy window. Target group: System administrators.</obo:IAO_0000115>
        <vitro:descriptionAnnot xml:lang="en">Detailed description of class contents and usage. Target group: people trying to understand the ontology and/or developing new ontologies.</vitro:descriptionAnnot>
        <rdfs:label xml:lang="en">Planning investigation type 1</rdfs:label>
    </owl:Class>
```

##### Relate the planning class to the investigation class

Create a restriction for the [planning class](#planning-class) on the object property obo:BFO_0000050 ('part of') with the [investigation type class](#investigation-type-class) in the range (cf. [[Investigations | Investigations#implementing-investigations-through-rdfbones-extensions]]).

```rdf
    <rdf:Description rdf:about="http://w3id.org/rdfbones/extensions/InvestigationType1#PlanningInvestigationType1">
        <rdfs:subClassOf>
            <owl:Restriction>
                <owl:onProperty rdf:resource="http://purl.obolibrary.org/obo/BFO_0000050"/>
                <owl:allValuesFrom rdf:resource="http://w3id.org/rdfbones/extensions/InvestigationType1#InvestigationType1"/>
            </owl:Restriction>
        </rdfs:subClassOf>
        <rdfs:subClassOf>
            <owl:Restriction>
                <owl:onProperty rdf:resource="http://purl.obolibrary.org/obo/BFO_0000050"/>
                <owl:cardinality rdf:datatype="http://www.w3.org/2001/XMLSchema#nonNegativeInteger">1</owl:cardinality>
            </owl:Restriction>
        </rdfs:subClassOf>
    </rdf:Description>
```

##### Relate the planning class to hypotheses

Create restrictions for the [planning class](#planning-class) on the object property obo:OBI_0000293 ('has_specified_input') with the [hypotheses defined above](#testable-hypotheses) in the ranges.

```rdf
    <rdf:Description rdf:about="http://w3id.org/rdfbones/extensions/InvestigationType1#PlanningInvestigationType1">
        <rdfs:subClassOf>
            <owl:Restriction>
                <owl:onProperty rdf:resource="http://purl.obolibrary.org/obo/OBI_0000293"/>
                <owl:hasValue rdf:resource="http://w3id.org/rdfbones/extensions/InvestigationType1#Hypothesis_1"/>
            </owl:Restriction>
        </rdfs:subClassOf>
    </rdf:Description>
```


##### Relate the planning class to the study design

Create a restriction for the [planning class](#planning-class) on the object property obo:OBI_0000299 ('has specified output') with the [study design defined above](#study-design) in the range.

```rdf
    <rdf:Description rdf:about="http://w3id.org/rdfbones/extensions/InvestigationType1#PlanningInvestigationType1">
        <rdfs:subClassOf>
            <owl:Restriction>
                <owl:onProperty rdf:resource="http://purl.obolibrary.org/obo/OBI_0000299"/>
                <owl:hasValue rdf:resource="http://w3id.org/rdfbones/extensions/InvestigationType1#StudyDesignInvestigationType1"/>
            </owl:Restriction>
        </rdfs:subClassOf>
    </rdf:Description>
```
#### Study design execution class

Create a subclass of obo:OBI_0000471 ('Study design execution') in order to define specifications relating to the execution of an [investigation of the type to be implemented](#investigation-type-class) (cf. [[Investigation planning | Investigation planning#implementation-in-rdfbones-extensions]]). Here, the newly created subclass is called ext:ExecutionInvestigationType1.

```rdf
    <owl:Class rdf:about="http://w3id.org/rdfbones/extensions/InvestigationType1#ExecutionInvestigationType1">
        <rdfs:subClassOf rdf:resource="http://purl.obolibrary.org/obo/OBI_0000471"/>
        <obo:IAO_0000112 xml:lang="en">Examples of usage. Target group: people trying to understand the ontology and/or developing new ontologies.</obo:IAO_0000112>
        <obo:IAO_0000115 xml:lang="en">Short summary of class content to be displayed in class hieararchy window. Target group: System administrators.</obo:IAO_0000115>
        <vitro:descriptionAnnot xml:lang="en">Detailed description of class contents and usage. Target group: people trying to understand the ontology and/or developing new ontologies.</vitro:descriptionAnnot>
        <rdfs:label xml:lang="en">Execution Investigation Type 1</rdfs:label>
    </owl:Class>
```

##### Relate the execution class to the investigation type class

Create a restriction for the [study design execution class](#study-design-execution-class) on the object property obo:BFO_0000050 ('part of') with the [investigation type class](#investigation-type-class) in the range.

```rdf
    <rdf:Description rdf:about="http://w3id.org/rdfbones/extensions/InvestigationType1#ExecutionInvestigationType1">
        <rdfs:subClassOf>
            <owl:Restriction>
                <owl:onProperty rdf:resource="http://purl.obolibrary.org/obo/BFO_0000050"/>
                <owl:allValuesFrom rdf:resource="http://w3id.org/rdfbones/extensions/InvestigationType1#InvestigationType1"/>
            </owl:Restriction>
        </rdfs:subClassOf>
        <rdfs:subClassOf>
            <owl:Restriction>
                <owl:onProperty rdf:resource="http://purl.obolibrary.org/obo/BFO_0000050"/>
                <owl:cardinality rdf:datatype="http://www.w3.org/2001/XMLSchema#nonNegativeInteger">1</owl:cardinality>
            </owl:Restriction>
        </rdfs:subClassOf>
    </rdf:Description>
```