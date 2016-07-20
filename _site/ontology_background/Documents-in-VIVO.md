## How VIVO addresses documents and their relations to other entities

This page describes how [[VIVO | VIVO]] handles documents and explains how these concepts have been adapted for RDFBones. Confer the page on [[documents | Documents]] to read a concise guide to how to address documents in RDFBones.

### Classes

The [[VIVO Ontology | VIVO]] contains the [[bibo | BIBO]]:[[Document | Document]] class with the following subclasses (classes that are not relevant to skeletal collections in brackets):

Published textual documents

* [[bibo | BIBO]]:CollectedDocument
  * [[bibo | BIBO]]:EditedBook
  * [[bibo | BIBO]]:Issue
  * [[vivo | VIVO]]:Database
* [[bibo | BIBO]]:Book
  * [[bibo | BIBO]]:Proceedings
* [[bibo | BIBO]]:ReferenceSource
* [[bibo | BIBO]]:Thesis
* [[bibo | BIBO]]:Article
  * [[bibo | BIBO]]:AcademicArticle
    * [[obo | OBO]]:OBI_0000159 ('Journal Article')
  * [[vivo | VIVO]]:EditorialArticle
  * [[vivo | VIVO]]:ConferencePaper
  * [[vivo | VIVO]]:Review
  * [[vivo | VIVO]]:BlogPosting 
* [[vivo | VIVO]]:ConferencePoster
* [[bibo | BIBO]]:Standard
* [[obo | OBO]]:Protocol
* [[bibo | BIBO]]:Report
* [[vivo | VIVO]]:Abstract
* [[fabio | FaBiO]]:Erratum
* [[bibo | BIBO]]:Manual
* [[bibo | BIBO]]:Webpage
* (fabio:ClinicalGuideline)

Unpublished textual documents

* [[bibo | BIBO]]:LegalDocument
  * [[bibo | BIBO]]:LegalCaseDocument
    * [[bibo | BIBO]]:Brief
    * [[bibo | BIBO]]:Decision
  * [[bibo | BIBO]]:Legislation
    * [[bibo | BIBO]]:Bill
    * [[bibo | BIBO]]:Statute
* [[vivo | VIVO]]:CaseStudy
* [[vivo | VIVO]]:Translation
* [[bibo | BIBO]]:Manuscript
* [[vivo | VIVO]]:WorkingPaper
* [[vivo | VIVO]]:ResearchProposal
* [[bibo | BIBO]]:Slideshow
* [[vivo | VIVO]]:Speech
* [[vivo | VIVO]]:NewsRelease
* [[bibo | BIBO]]:PersonalCommunicationDocument
  * [[bibo | BIBO]]:Letter
* [[fabio | FaBiO]]:Comment
* [[bibo | BIBO]]:Patent
* (vivo:Screenplay)

Data collections

* [[vivo | VIVO]]:Catalog
* [[vivo | VIVO]]:Dataset

Images

* [[bibo | BIBO]]:Image
  * [[bibo | BIBO]]:Map

Audio-visual documents

* [[bibo | BIBO]]:AudioVisualDocument
  * [[bibo | BIBO]]:Film
  * [[vivo | VIVO]]:Video
* [[bibo | BIBO]]:AudioDocument

Other documents

* [[bibo | BIBO]]:DocumentPart
  * [[bibo | BIBO]]:BookSection
    * [[bibo | BIBO]]:Chapter
  * [[bibo | BIBO]]:Excerpt
    * [[bibo | BIBO]]:Quote
  * [[bibo | BIBO]]:Slide
* [[bibo | BIBO]]:Note
* (vivo:Score)

### Properties

If a new Instance of [[bibo | BIBO]]:[[Document | Document]] is created in VIVO, the following properties are offered on the profile page.

[[/ontology_background/images/RDFBones_VivoDocument.png]]

Some of these properties relate to the [[bibo | BIBO]]:[[Document | Document]] class itself, others to its superclass [[obo | OBO]]:[[BFO_0000031 | Information-Content-Entity]] ('Information Content Entity'). Most of them are displayed because these two classes are defined as either as domain or range, or because restrictions on these properties define a class-subclass relation.

For the property [[vivo | VIVO]]:[[hasSubjectArea | hasSubjectArea]] no range is defined. However, VIVO only allows to use it for relations to instances of [[skos | SKOS]]:[[Concept | Concept]]. This is configured through a VIVO faux property that is also called "has subject area".

Actually, the object property [[obo | OBO]]:[[IAO_0000136 | is-about]] ('is about') also has [[obo | OBO]]:[[BFO_0000031 | Information-Content-Entity]] as its domain. However, in VIVO its display and update levels are set to 'root user'. The same holds true for its two subclasses [[obo | OBO]]:[[IAO_0000142 | mentions]] ('mentions') and [[obo | OBO]]:IAO_0000221 ('is quality measurement of'). These properties are only displayed to the root user and, therefore, quite non-existent for must users. For none of them is an inverse property defined in the [[VIVO Ontology | VIVO]] (all information refers to version 1.8 of [[VIVO | VIVO]]).

The following additional properties are offered for subclasses of [[bibo | BIBO]]:[[Document | Document]].

[[/ontology_background/images/RDFBones_VivoDocumentSubclasses.png]]

## Additions to the ontology to adapt these concepts to RDFBones

### Classes

The following additional classes are needed to address documents in relation to skeletal collections:

* :[[Transcription | Transcription]]

### Object properties

* :[[isMentioned | isMentioned]]
* :[[depicts | depicts]]
* :[[isDepicted | isDepicted]]
* :[[transcriptionOf | transcriptionOf]]
* :[[hasTranscription | hasTranscription]]
