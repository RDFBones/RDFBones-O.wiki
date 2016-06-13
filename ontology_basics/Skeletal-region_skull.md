# Elements of the skull region

Class 'Skull'.

## Partonomy

* **Skull**
   * **Neurocranium**
      * Frontal bone (Bony part of frontal bone)
      * Occipital bone (Bony part of occipital bone)
      * Left parietal bone (Bony part of left parietal bone)
      * Right parietal bone (Bony part of right parietal bone)
   * **Viscerocranium**
      * Ethmoid (Bony part of ethmoid)
      * Hyoid bone (Bony part of hyoid bone)
      * Left inferior nasal concha (Bony part of left inferior nasal concha)
      * Right inferior nasal concha (Bony part of right inferior nasal concha)
      * Left lacrimal bone (Bony part of left lacrimal bone)
      * Right lacrimal bone (Bony part of right lacrimal bone)
      * Mandible (Bony part of mandible)
      * Left maxilla (Bony part of left maxilla)
      * Right maxilla (Bony part of right maxilla)
      * Left nasal bone (Bony part of left nasal bone)
      * Right nasal bone (Bony part of right nasal bone)
      * Left palatine bone (Bony part of left palatine bone)
      * Right palatine bone (Bony part of right palatine bone)
      * Sphenoid bone (Bony part of sphenoid bone)
      * Left temporal bone (Bony part of left temporal bone)
      * Right temporal bone (Bony part of right temporal bone)
      * Vomer (Bony part of vomer)
      * Left zygomatic bone (Bony part of left zygomatic bone)
      * Right zygomatic bone (Bony part of right zygomatic bone)

***

* _Parietal bone_ _(Bony part of parietal bone)_
* _Zygomatic bone_ _(Bony part of zygomatic bone)_
* _Inferior nasal concha_ _(Bony part of inferior nasal concha)_
* _Lacrimal bone_ _(Bony part of lacrimal bone)_
* _Maxilla_ _(Bony part of maxilla)_
* _Nasal bone_ _(Bony part of nasal bone)_
* _Palatine bone_ _(Bony part of palatine bone)_
* _Temporal bone_ _(Bony part of temporal bone)_

# Ontological relationships

## Subdivisions of the skull

All subject classes are subclasses of obo:FMA_54964 ('Subdivision of skull')

| subject classes | predicates | object classes|
| --- | --- | --- |
| obo:FMA_53672 ('Neurocranium')<br>obo:FMA_53672 ('Viscerocranium') | obo:systemic_part_of<br>obo:regional_part_of | obo:FMA_46565 ('Skull') |
| obo:FMA_52800 ('Calvaria')<br>obo:FMA_52801 ('Basicranium') | obo:systemic_part_of<br>obo:regional_part_of | obo:FMA_53672 ('Neurocranium') |

[[/ontology_basics/images/RDFBones-O_AnatomySkull.png]]

## Bone organs forming subdivisions of the skull

All classes which are not listed above are subclasses of obo:FMA_5018 ('Bone organ').

| subject classes | predicates | object classes|
| --- | --- | --- |
| obo:FMA_52788 ('Right parietal bone')<br>obo:FMA_52789 ('Left parietal bone')<br>obo:FMA_52734 ('Frontal bone')<br>obo:FMA_52735 ('Occipital bone') | obo:systemic_part_of<br>obo:regional_part_of | obo:FMA_53672 ('Neurocranium') |
| obo:FMA_52788 ('Right parietal bone')<br>obo:FMA_52789 ('Left parietal bone') | rdfs:subClassOf | obo:FMA_9613 ('Parietal bone') |
| obo:FMA_52734 ('Ethmoid') | obo:systemic_part_of<br>obo:regional_part_of | obo:FMA_52801 ('Basicranium') |
| obo:FMA_52738 ('Right temporal bone')<br>obo:FMA_52739 ('Left temporal bone')<br>obo:FMA_52788 ('Right lacrimal bone')<br>obo:FMA_52789 ('Left lacrimal bone')<br>obo:FMA_53649 ('Right Maxilla')<br>obo:FMA_53650 ('Left Maxilla')<br>obo:FMA_53647 ('Right nasal bone')<br>obo:FMA_53648 ('Left nasal bone')<br>obo:FMA_53655 ('Right palatine bone')<br>obo:FMA_53656 ('Left palatine bone')<br>obo:FMA_52892 ('Right zygomatic bone')<br>obo:FMA_52893 ('Left zygomatic bone')<br>obo:FMA_52734 ('Hyoid bone')<br>obo:FMA_52748 ('Mandible')<br>obo:FMA_52736 ('Sphenoid bone')<br>obo:FMA_9710 ('Vomer')<br>obo:FMA_52734 ('Ethmoid') | obo:systemic_part_of<br>obo:regional_part_of | obo:FMA_53672 ('Viscerocranium') |
| obo:FMA_52738 ('Right temporal bone')<br>obo:FMA_52739 ('Left temporal bone') | rdfs:subClassOf | obo:FMA_52737 ('Temporal bone') |
| obo:FMA_52788 ('Right lacrimal bone')<br>obo:FMA_52789 ('Left lacrimal bone') | rdfs:subClassOf | obo:FMA_52741 ('Lacrimal bone') |
| obo:FMA_53649 ('Right Maxilla')<br>obo:FMA_53650 ('Left Maxilla') | rdfs:subClassOf | obo:FMA_9711 ('Maxilla') |
| obo:FMA_53647 ('Right nasal bone')<br>obo:FMA_53648 ('Left nasal bone') | rdfs:subClassOf | obo:FMA_52745 ('Nasal bone') |
| obo:FMA_53655 ('Right palatine bone')<br>obo:FMA_53656 ('Left palatine bone') | rdfs:subClassOf | obo:FMA_52746 ('Palatine bone') |
| obo:FMA_52892 ('Right zygomatic bone')<br>obo:FMA_52893 ('Left zygomatic bone') | rdfs:subClassOf | obo:FMA_52747 ('Zygomatic bone') |

## Bony parts of bone organs

All subject classes are subclasses of obo:FMA_82129 ('Bony part of bone organ').

Note: there are no bony parts defined for the temporal bones. Most likely, this is a bug in the OBO version of the FMA.

| subject classes | predicates | object classes|
| --- | --- | --- |
| obo:FMA_259064 ('Bony part of right parietal bone') | obo:constitutional_part_of | obo:FMA_52788 ('Right parietal bone') |
| obo:FMA_235066 ('Bony part of left parietal bone') | obo:constitutional_part_of | obo:FMA_52789 ('Left parietal bone') |
| obo:FMA_235062 ('Bony part of parietal bone') | obo:constitutional_part_of | obo:FMA_9613 ('Parietal bone') |
| obo:FMA_259064 ('Bony part of right parietal bone')<br>obo:FMA_235066 ('Bony part of left parietal bone') | rdfs:subClassOf | obo:FMA_235062 ('Bony part of parietal bone') |
| obo:FMA_235058 ('Bony part of frontal bone') | obo:constitutional_part_of | obo:FMA_52734 ('Frontal bone') |
| obo:FMA_235060 ('Bony part of occipital bone') | obo:constitutional_part_of | obo:FMA_52735 ('Occipital bone') |
| obo:FMA_25743 ('Bony part of right lacrimal bone') | obo:constitutional_part_of | obo:FMA_52788 ('Right lacrimal bone') |
| obo:FMA_25745 ('Bony part of left lacrimal bone') | obo:constitutional_part_of | obo:FMA_52789 ('Left lacrimal bone') |
| obo:FMA_259741 ('Bony part of lacrimal bone') | obo:constitutional_part_of | obo:FMA_52741 ('Lacrimal bone') |
| obo:FMA_25743 ('Bony part of right lacrimal bone')<br>obo:FMA_25745 ('Bony part of left lacrimal bone') | rdfs:subClassOf | obo:FMA_259741 ('Bony part of lacrimal bone') |
| obo:FMA_259761 ('Bony part of right maxilla') | obo:constitutional_part_of | obo:FMA_53649 ('Right Maxilla') |
| obo:FMA_259763 ('Bony part of left maxilla') | obo:constitutional_part_of | obo:FMA_53650 ('Left Maxilla') |
| obo:FMA_259759 ('Bony part of maxilla') | obo:constitutional_part_of | obo:FMA_9711 ('Maxilla') |
| obo:FMA_259761 ('Bony part of right maxilla')<br>obo:FMA_259763 ('Bony part of left maxilla') | rdfs:subClassOf | obo:FMA_259759 ('Bony part of maxilla') |
| obo:FMA_259405 ('Bony part of right nasal bone') | obo:constitutional_part_of | obo:FMA_53647 ('Right nasal bone') |
| obo:FMA_259407 ('Bony part of left nasal bone') | obo:constitutional_part_of | obo:FMA_53648 ('Left nasal bone') |
| obo:FMA_259403 ('Bony part of nasal bone') | obo:constitutional_part_of | obo:FMA_52745 ('Nasal bone') |
| obo:FMA_259405 ('Bony part of right nasal bone')<br>obo:FMA_259407 ('Bony part of left nasal bone') | rdfs:subClassOf | obo:FMA_259403 ('Bony part of nasal bone') |
| obo:FMA_259755 ('Bony part of right palatine bone') | obo:constitutional_part_of | obo:FMA_53655 ('Right palatine bone') |
| obo:FMA_259757 ('Bony part of left palatine bone') | obo:constitutional_part_of | obo:FMA_53656 ('Left palatine bone') |
| obo:FMA_259753 ('Bony part of palatine bone') | obo:constitutional_part_of | obo:FMA_52746 ('Palatine bone') |
| obo:FMA_259755 ('Bony part of right palatine bone')<br>obo:FMA_259757 ('Bony part of left palatine bone') | rdfs:subClassOf | obo:FMA_259753 ('Bony part of palatine bone') |
| obo:FMA_259737 ('Bony part of right zygomatic bone') | obo:constitutional_part_of | obo:FMA_52892 ('Right zygomatic bone') |
| obo:FMA_259739 ('Bony part of left zygomatic bone') | obo:constitutional_part_of | obo:FMA_52893 ('Left zygomatic bone') |
| obo:FMA_259735 ('Bony part of zygomatic bone') | obo:constitutional_part_of | obo:FMA_52747 ('Zygomatic bone') |
| obo:FMA_259737 ('Bony part of right zygomatic bone')<br>obo:FMA_259739 ('Bony part of left zygomatic bone') | rdfs:subClassOf | obo:FMA_259735 ('Bony part of zygomatic bone') |
| obo:FMA_235062 ('Bony part of hyoid bone') | obo:constitutional_part_of | obo:FMA_52734 ('Hyoid bone') |
| obo:FMA_259729 ('Bony part of mandible') | obo:constitutional_part_of | obo:FMA_52748 ('Mandible') |
| obo:FMA_259767 ('Bony part of sphenoid bone') | obo:constitutional_part_of | obo:FMA_52736 ('Sphenoid bone') |
| obo:FMA_259733 ('Bony part of vomer') | obo:constitutional_part_of | obo:FMA_9710 ('Vomer') |
| obo:FMA_259765 ('Bony part of ethmoid') | obo:constitutional_part_of | obo:FMA_52734 ('Ethmoid') |

***

The following network graph shows ontological relations between bone organs of the neurocranium and their bony parts:

[[/ontology_basics/images/RDFBones-O_AnatomyNeurocranium.png]]

The following network graph shows ontological relations between bone organs of the viscerocranium and their bony parts:

[[/ontology_basics/images/RDFBones-O_AnatomyViscerocranium.png]]