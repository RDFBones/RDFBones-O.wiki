In order to be properly imported into VITRO, filegraphs (i.e. ontologies designed to extend VITROs knowledge graph) need to use specific axioms. Some of these are defined in the VITRO ontology.

### Ontology specifications

The information specified in these axioms will be displayed by VITRO in the list of loaded ontologies that can be accessed through *Site Admin > Ontology list*.

**rdfs:label**
This standard rdf declaration will be listed under 'Ontology'.  VIVO uses en-us as standard locale.  
Example:  
`<rdfs:label xml:lang="en-us">RDF Bones</rdfs:label>`

**rdf:about**  
This standard rdf declaration will be listed under 'Namespace'.  
Example:  
`<Ontology rdf:about="http://w3id.org/rdfbones/core">`  
`</Ontology>`

**vitro:ontologyPrefixAnnot**  
The list will only display a prefix using this VITRO axiom. Other axioms (e.g. oboInOwl:default-namespace) will not be respected.  
Example:  
`<vitro:ontologyPrefixAnnot rdf:datatype="&rdfs;Literal">rdfbones</vitro:ontologyPrefixAnnot>`

### Object property specifications

#### Axioms defining how the property can be used

**rdfs:domain**  
**rdfs:range**  
These standard rdf declarations are, of course, also essential to VITRO.  
Examples:  
`<rdfs:domain rdf:resource="&obo;BFO_0000040"/>`  
`<rdfs:range rdf:resource="&obo;BFO_0000040"/>`

**vitro:selectFromExistingAnnot**  
This boolean value defines whether VITRO will offer a selection of existing instances from the property's range or not.  
Example:  
`<vitro:selectFromExistingAnnot rdf:datatype="&xsd;boolean">true</vitro:selectFromExistingAnnot>`

**vitro:offerCreateNewOptionAnnot**  
This boolean value defines whether VITRO will offer the option to create a new instance of a class from the property's range or not.  
Example:  
`<vitro:offerCreateNewOptionAnnot rdf:datatype="&xsd;boolean">true</vitro:offerCreateNewOptionAnnot>`

**vitro:prohibitedFromUpdateBelowRoleLevelAnnot**  
The value must be a level defined in VITRO's access rights management. Lower levels will not be allowed to make changes to property instances through the GUI.  
Example:  
`<vitro:prohibitedFromUpdateBelowRoleLevelAnnot rdf:resource="http://vitro.mannlib.cornell.edu/ns/vitro/role#public"/>`

#### Axioms defining property display in the GUI

**rdfs:label**  
The label will be displayed in the VITRO GUI. So it should not be in camelCase or any other form that is undesirable for that purpose.  
Example:  
`<rdfs:label xml:lang="en-us">is physical representation of</rdfs:label>`

**vitro:publicDescriptionAnnot**  
The text will appear as a tooltip while the cursor hovers over the object properties label in the VITRO GUI. So it should be targeted at end users, be short and pointedly explain when to use the property.  
Example:  
`<vitro:publicDescriptionAnnot rdf:datatype="&xsd;string">An object that this artefact is made to resemble.</vitro:publicDescriptionAnnot>`

**obo:IAO_0000112** ('example of usage')  
The text is only displayed to logged-in administrators in the  . So it should be targeted at persons writing new ontologies or ontology extensions.
Example:  
`<obo:IAO_0000112 rdf:datatype="&xsd;string">A plaster cast from a Homo erectus mandible is a physical representation of the mandible itself.</obo:IAO_0000112>`

**vitro:descriptionAnnot**  
The value is only displayed to logged-in administrators in the . So it should be targeted at persons writing new ontologies or ontology extensions. If necessary, it can be rather long.  
Example:  
`<vitro:descriptionAnnot rdf:datatype="&xsd;string">An artefact that has been specifically manufactured in order to resemble a specific material object is a physical representation of this particular object.</vitro:descriptionAnnot>`

**vitro:hiddenFromDisplayBelowRoleLevelAnnot**  
The value must be a level defined in VITRO's access rights management. Lower levels will not have the property displayed in the GUI.  
Example:  
`<vitro:hiddenFromDisplayBelowRoleLevelAnnot rdf:resource="http://vitro.mannlib.cornell.edu/ns/vitro/role#public"/>`