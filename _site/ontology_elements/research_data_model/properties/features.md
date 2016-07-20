## $Property Name$

[[vivo | VIVO]]:features

## Relations

### Domain

[[obo | OBO]]:[[IAO_0000030 | Information-Content-Entity]] ('information content entity')

### Range

$[[foaf | FOAF]]:Person

<!---

### Is subproperty of

$[[ontology prefix | page name]]:uri$

### Equivalent properties

$[[ontology prefix | page name]]:uri$

-->

### Is inverse of

[[vivo | VIVO]]:[[featuredIn | featuredIn]]

## Usage note

This property was introduced by the [[VIVO Ontology | VIVO]], specifically to relate people and organisations to information content entities. It is undocumented. As it is not a subproperty of [[obo | OBO]]:[[IAO_0000136 | is-about]] ('is about'), it is difficult to integrate it with well-established ontologies. Here, it is kept in order to ensure compatibility with the [[VIVO Ontology | VIVO]].

It is advised to use [[vivo | VIVO]]:features exclusively for relations to entities outside the scope of the database, e.g. to newspaper articles or websites that are not operated by the person or organisation in question.

For relations to other elements of the database, like skeletal material or research projects, subclasses of [[obo | OBO]]:[[IAO_0000136 | is-about]] ('is about'), e.g. [[obo | OBO]]:[[IAO_0000142 | mentions]] ('mentions') or :[[depicts | depicts]] should be used. If in doubt, these should always be preferred over [[vivo | VIVO]]:features.

<!---

### Synonyms

$Other names for the same concept.$

-->

### Examples

* a website on collections like [Wissenschaftliche Sammlungen](http://portal.wissenschaftliche-sammlungen.de/) contains a page on a skeletal collection.
* a dedicated article in a magazine narrates the life of a collector.

### Related pages

[[Relating documents to other entities | Documents]]
