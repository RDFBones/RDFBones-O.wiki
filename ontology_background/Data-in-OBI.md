## How data are represented in the OBI

The [[Ontology for Biomedical Investigations (OBI) | OBI]] adopts its concept to represent data from the Information Artefacts Ontology (IAO). The most generic class is obo:IAO_0000027 ('Data item'), and each data item is linked to the object which it describes by the obo:IAO_0000136 ('is about') property.

[[/ontology_background/images/RDFBones-O_OBI-Data.png]]

A subclass of obo:IAO_0000027 ('Data item') is obo:OBI_0000042 ('Data set'). The class definition does not contain a specification how to link individual pieces of data to a set. However, a subclass of obo:OBI_0000042 ('Data set'), obo:IAO_0000584 ('Time sampled measurement data set'), provides a practical example of how data sets might be constructed. Through the restriction 'has part' some 'time stamped measurement datum' it is defined that a data set of this sort has to consist of data items of type obo:IAO_0000582 ('Time stamped measurement datum'), which are linked to the set by the obo:BFO_0000050 ('part of') property (and its inverse property obo:BFO_0000051 'has part').

Most data that might appear in a data set are of type obo:OBI_0000305 ('Measurement datum'). Elements of this type are related to an element of type obo:OBI_0001933 ('Value specification'), explaining what the data item describes and how it is to be produced, through the property obo:OBI_0001938 ('has value specification'). They are also typically associated with an element of type obo:IAO_0000009 ('Datum label'). These classes have a number of subclasses, addressing various types of data.

### Categorical data

Categorical data on a nominal scale are represented by the class obo:OBI_0000938 ('Categorical measurement datum'). The states that categorical data can attain (i.e. the categories) are all individuals (not subclasses) of the class obo:OBI_0000963 ('Categorical label') and are related to the measurement datum through the property obo:OBI_0000999 ('has category label'). The information which of these individuals can become a label of a specific measurement datum is defined by a restriction on the datum class. The [[OBI | OBI]] illustrates this for the class obo:OBI_0000976 ('Handedness categorical measurement datum'). It contains the following subclass restriction:

> 'has category label' some ({'right handed' , ambidexterous , 'left handed'})

In this example, 'right handed', 'ambidexterous' and 'left handed' are the instances of obo:OBI_0000963 ('Categorical label') that can be related to an instance of obo:OBI_0000976 ('Handedness categorical measurement datum').

Categorical data items are documented with instances of the class obo:OBI_0001930 ('Categorical value specification').

With categorical data, the actual information lies in the label rather than in the datum itself. It is still necessary to create individual instances of obo:OBI_0000938 ('Categorical measurement datum') in order to group them into distinct data sets and to allow for several measurements to be carried out on the same object.

**Note**

Class obo:OBI_0001930 ('Categorical value specification') has the following inline definition:

> A value specification that specifies one category out of a fixed number of nominal categories.

This is misleading, as the specification does not refer to the instances of obo:OBI_0000963 ('Categorical label'), but to the subclasses of obo:OBI_0000938 ('Categorical measurement datum'), which has the following subclass restriction:

> 'has value specification' some 'categorical value specification'

So the categorical value specification is about the assessment, while the individual categories are documented by their annotations. Note that the same instance of obo:OBI_0000963 ('Categorical label') can be used for several subclasses of obo:OBI_0000938 ('Categorical measurement datum'), provided it retains the same meaning in all contexts.

### Scalar data

Interval and ratio scaled data are represented by the class obo:IAO_0000032 ('Scalar measurement datum'). The numerical value itself is stored through the data property obo:IAO_0000004 ('has measurement value'). The instance of class obo:IAO_0000003 ('Measurement unit label'), that is referred to through the property obo:IAO_0000039 ('has measurement unit label'), specifies the unit which the numerical value denotes. There are several subclasses of obo:IAO_0000003 ('Measurement unit label') for different kinds of measurements (e.g. obo:UO_0000001 'Length unit' or obo:UO_0000002 'Mass unit') and usually one subclass of obo:IAO_0000032 ('Scalar measurement datum', e.g. obo:IAO_0000408 'Length measurement datum' or obo:IAO_0000414 'Mass measurement datum') requires an instance from one of these subclasses as a label.

Scalar measurements are documented by instances of obo:OBI_0001931 ('Scalar value specification'). As with the measurement units, the value specifications are grouped by subclasses (e.g. obo:OBI_00001929 'Mass value specification').
