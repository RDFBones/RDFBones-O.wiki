# Elements of the skull region

* [[Skull | Skull]]
  * [[Cranial bones | Cranial-bones]]
    * [[Frontal bone | Frontal-bone]]
      * [[Frontal suture | Frontal-suture]]
      * [[Frontal (metopic) suture | Frontal-metopic-suture]]
    * [[Parietal bone | Parietal-bone]]
    * [[Temporal bone | Temporal-bone]]
    * [[Occipital Bone | Occipital-bone]]
      * [[Pars squama | Pars-squama]]
        * [[Pars interparietalis | Pars-interparietalis]]
        * [[Pars supra-occipitalis | Pars-supra-occipitalis]]
      * [[Pars lateralis | Pars-lateralis]]
      * [[Pars basilaris | Pars-basilaris]]
    * [[Sphenoid Bone | Sphenoid-bone]]
    * [[Zygomatic Bone | Zygomatic-bone]]
  * [[Facial bones | Facial-bones]]
    * [[Nasal Bone | Nasal-bone]]
    * [[Maxilla | Maxilla]]
    * [[Mandible | Mandible]]
  * [[Sutura mendosa | Sutura mendosa]]
  * [[Anterior fontanelle | Anterior fontanelle]]
  * [[Sphenoid fontanelle | Sphenoid fontanelle]]
  * [[Mastoid fontanelle | Mastoid fontanelle]]
  * [[Sagittal fontanelle | Sagittal fontanelle]]

# Ontological relationships

## Subdivisions of the skull

All subject classes are subclasses of obo:FMA_54964 ('Subdivision of skull')

| subject classes | predicates | object classes|
| --- | --- | --- |
| obo:FMA_53672 ('Neurocranium')<br>obo:FMA_53672 ('Viscerocranium') | obo:systemic_part_of<br>obo:regional_part_of | obo:FMA_46565 ('Skull') |
| obo:FMA_52800 ('Calvaria')<br>obo:FMA_52801 ('Basicranium') | obo:systemic_part_of<br>obo:regional_part_of | obo:FMA_53672 ('Neurocranium') |

## Bone organs forming subdivisions of the skull

All subject classes and obo:FMA_9613 ('Parietal bone') are subclasses of obo:FMA_5018 ('Bone organ').

| subject classes | predicates | object classes|
| --- | --- | --- |
| obo:FMA_52788 ('Right parietal bone')<br>obo:FMA_52789 ('Left parietal bone')<br>obo:FMA_52734 ('Frontal bone')<br>obo:FMA_52735 ('Occipital bone') | obo:systemic_part_of<br>obo:regional_part_of | obo:FMA_53672 ('Neurocranium') |
| obo:FMA_52788 ('Right parietal bone')<br>obo:FMA_52789 ('Left parietal bone') | rdfs:subClassOf | obo:FMA_9613 ('Parietal bone') |

## Bony parts of bone organs

All subject classes are subclasses of obo:FMA_82129 ('Bony part of bone organ').

| subject classes | predicates | object classes|
| --- | --- | --- |
| obo:FMA_259064 ('Bony part of right parietal bone') | obo:constitutional_part_of | obo:FMA_52788 ('Right parietal bone') |
| obo:FMA_235066 ('Bony part of left parietal bone') | obo:constitutional_part_of | obo:FMA_52789 ('Left parietal bone') |
| obo:FMA_235062 ('Bony part of parietal bone') | obo:constitutional_part_of | obo:FMA_9613 ('Parietal bone') |
| obo:FMA_235058 ('Bony part of frontal bone') | obo:constitutional_part_of | obo:FMA_52734 ('Frontal bone') |
| obo:FMA_235060 ('Bony part of occipital bone') | obo:constitutional_part_of | obo:FMA_52735 ('Occipital bone') |