## $Property Name$

[[vivo | VIVO]]:featuredIn

## Relations

<!---

### Domain

-->

### Range

[[obo | OBO]]:[[IAO_0000030 | Information-Content-Entity]] ('information content entity')

<!---

### Is subproperty of

$[[ontology prefix | page name]]:uri$

### Equivalent properties

$[[ontology prefix | page name]]:uri$

-->

### Is inverse of

[[vivo | VIVO]]:[[features | features]]

## Usage note

This property was introduced by the [[VIVO Ontology | VIVO]], specifically to relate people and organisations to information content entities. Although the domain is not explicitely defined, it is implemented through restrictions. The property is undocumented. As it is not a subproperty of [[obo | OBO]]:[[IAO_0000136 | is-about]] ('is about'), it is difficult to integrate it with well-established ontologies. Here, it is kept in order to ensure compatibility with the [[VIVO Ontology | VIVO]].

It is advised to use [[vivo | VIVO]]:featuredIn exclusively for relations to entities outside the scope of the database, e.g. to newspaper articles or websites that are not operated by the person or organisation in question.

For relations of other elements of the database, like skeletal material or research projects, to information sources, subclasses of [[obo | OBO]]:[[IAO_0000136 | is-about]] ('is about'), e.g. :[[isMentioned | isMentioned]] ('mentions') or :[[isDepicted | isDepicted]] should be used. If in doubt, these should always be preferred over [[vivo | VIVO]]:featuredIn.

<!---

### Synonyms

$Other names for the same concept.$

-->

### Examples

* a skeletal collection is described on a website on collections like [Wissenschaftliche Sammlungen](http://portal.wissenschaftliche-sammlungen.de/).
* a collector is featured in a dedicated article in a magazine

### Related pages

[[Relating documents to other entities | Documents]]
