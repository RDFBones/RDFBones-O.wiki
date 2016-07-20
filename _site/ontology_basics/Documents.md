## Relating documents to other entities

Information on skeletal remains can be drawn from published references, web resources or analytic reports. Personal communication, log books and excavation reports are potential resources for learning about the formation of skeletal collections. The modelling of information on these types of documents is based on the way they are addressed in [[VIVO | VIVO]] (cf. [[Documents in VIVO | Documents-in-VIVO]]).

### Types of documents that can be addressed

The following classes for various types of documents are available:

#### Textual documents

[[bibo | BIBO]]:Book  
[[bibo | BIBO]]:EditedBook  
[[bibo | BIBO]]:Proceedings  
[[bibo | BIBO]]:ReferenceSource (e.g. dictionaries or encyclopedias)  
[[bibo | BIBO]]:BookSection  
    [[bibo | BIBO]]:Chapter

[[bibo | BIBO]]:Issue  
[[obo | OBO]]:OBI_0000159 ('Journal Article')  
[[vivo | VIVO]]:EditorialArticle  
[[vivo | VIVO]]:Review  
[[fabio | FaBiO]]:Erratum

[[bibo | BIBO]]:Thesis  
[[vivo | VIVO]]:ConferencePaper (published or not)  
[[vivo | VIVO]]:ConferencePoster  
[[bibo | BIBO]]:Slideshow  
[[bibo | BIBO]]:Slide

[[bibo | BIBO]]:Report (published or not)  
[[vivo | VIVO]]:CaseStudy (in medical contexts)  
[[vivo | VIVO]]:NewsRelease

[[bibo | BIBO]]:Standard  
[[obo | OBO]]:Protocol  
[[bibo | BIBO]]:Manual

[[bibo | BIBO]]:Manuscript  
[[vivo | VIVO]]:Speech  
[[vivo | VIVO]]:WorkingPaper  
[[vivo | VIVO]]:ResearchProposal

[[bibo | BIBO]]:PersonalCommunicationDocument  
  [[bibo | BIBO]]:Letter  
[[fabio | FaBiO]]:Comment

[[bibo | BIBO]]:Webpage  
[[vivo | VIVO]]:BlogPosting

[[bibo | BIBO]]:LegalDocument  
  [[bibo | BIBO]]:LegalCaseDocument  
    [[bibo | BIBO]]:Brief  
    [[bibo | BIBO]]:Decision  
  [[bibo | BIBO]]:Legislation  
    [[bibo | BIBO]]:Bill  
    [[bibo | BIBO]]:Statute  
[[bibo | BIBO]]:Patent

[[vivo | VIVO]]:Abstract (if not occurring as part of some other document)  
[[vivo | VIVO]]:Translation  
\:[[Transcription | Transcription]]  
[[bibo | BIBO]]:Excerpt  
    [[bibo | BIBO]]:Quote  
[[bibo | BIBO]]:Note

#### Visual documents

[[bibo | BIBO]]:Image  
  [[bibo | BIBO]]:Map

#### Audio and audio-visual documents

[[bibo | BIBO]]:AudioDocument  
[[bibo | BIBO]]:AudioVisualDocument  
  [[bibo | BIBO]]:Film  
  [[vivo | VIVO]]:Video

#### Data collections

[[vivo | VIVO]]:Catalog  
[[vivo | VIVO]]:Database  
[[vivo | VIVO]]:Dataset

### Direct relations between documents and other entities

[[/ontology_basics/images/RDFBones_Documents_ObjectProperties.png]]

Document meta data contain a number of relations with other entities, like authors, editors or publishers. Confer to [[Documents in VIVO | Documents-in-VIVO]] to get an overview of these direct connections. Here, some contexts are discussed where documents contain certain kinds of information on things that are not immediately connected to the documents themselves.

#### Textual documents about things

If an entity is dealt with in a textual document, this fact is expressed with [[obo | OBO]]:[[mentions | mentions]] and its inverse property :[[isMentioned | isMentioned]], respectively.

#### Images showing things

The representation of entities in visual media is expressed with :[[depicts | depicts]] and its inverse property :[[isDepicted | isDepicted]], respectively. The property can also be used for audiovisual media (audio and film/video), although such documents are not expected to frequently document skeletal collections and research.

#### Special case: People and Organisations

For instances of the class [[foaf | FOAF]]:Agent or its subclasses, there is a special pair of properties to link them with instances of the class [[obo | OBO]]:[[IAO_0000030 | Information-Content-Entity]] ('Information Content Entity') or its subclasses (including [[bibo | BIBO]]:[[Document | Document]]): [[vivo | VIVO]]:[[features | features]] and [[vivo | VIVO]]:[[featuredIn]]. These can be used to link persons, groups and organisations to documents where these entities appear.

[[vivo | VIVO]]:[[featuredIn | featuredIn]] and its inverse property should be used to extend information about the instance; e.g. by information that is stored in some work of reference or on a dedicated web portal. For other relations, or if in doubt, :[[isMentioned | isMentioned]] and :[[isDepicted | isDepicted]] or their inverse properties should be used.

### Citation

An informal way of linking documents to other entities is provided by research references (:[[ResearchReference]]). This is explained in the section on [[research notes | Research-notes]].
