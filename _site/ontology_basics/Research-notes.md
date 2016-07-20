## Making notes on research data

During research, researchers might like to take notes concerning one instance, or even establish a connection between several instances. This can be done with the :[[ResearchNote | ResearchNote]] class. If the observation is to be backed up by a reference from specialised literature, turn to :[[ResearchReference | ResearchReference]].

[[/ontology_basics/images/RDFBones_ResearchNote.png]]

### Research notes

Research notes always have a note related to them (via vcard:Note), containing the information a researcher would like to record, along with information on who wrote the research note (dc:Creator) and when (vivo:dateIssued). It relates (vivo:relates) to at least one, possibly several, entities that are concerned by the note's contents.

### Research references

:[[ResearchReference | ResearchReference]] is a subclass of :[[ResearchNote | ResearchNote]] and inherits all its restrictions (cf. above). Additionally, it relates to exactly one information content entity ([[obo | OBO]]:[[InformationContentEntity | Information-Content-Entity]]) which it cites as a reference. The exact text passage can be further specified with information on start (bibo:pageStart) and end pages (bibo:pageEnd), document section (bibo:section), chapter (bibo:chapter) or volume (bibo:volume). In order to include a direct quote, link to an instance of type [[bibo | BIBO]]:Quote (cf. the section on [[documents | Documents]]), which is also a subclass of [[obo | OBO]]:[[InformationContentEntity | Information-Content-Entity]] ('Information Content Entity').
