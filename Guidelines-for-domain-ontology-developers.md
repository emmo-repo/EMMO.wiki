# Integrated framework of EMMO-based domain ontologies
Domain ontologies are structured and standardised representations of the knowledge within a given domain and provide a shared understanding of the domain that can be interpreted by both machines and humans [1]. They are a key enabler for interoperability and reuse of data. However, to ensure that the domain ontologies themselves can be reused together with other domain ontologies, they must build on existing standards. For ontologies, this means that they should use an existing top-level ontology and adhere to the conventions and best practices for the selected top-level ontology and its accompanying framework of domain ontologies. 

![How standards proliferate](https://imgs.xkcd.com/comics/standards.png)

*Figure 1. XKCD cartoon summarising the problem of multiplication of standards. Source: https://xkcd.com/927/*

In order not to fall in the common trap illustrated in the comic in Figure 1, i.e. not to  duplicate concepts already defined in other ontologies, it is important that new doamin ontologies not only builds on EMMO, but also on other existing domain ontologies. This is especially true for application-oriented ontologies. Figure 2 shows an example of how some existing domain and application-oriented ontologies imports and reuse each other.

[[/assets/application-oriented-ontologies.png|application-oriented-ontologies]]


![application-oriented-ontologies](/assets/application-oriented-ontologies.png)

*Figure 2. Dependency diagram between domain and application-oriented ontologies.*


# Development of EMMO-based domain ontologies
Based on lessons learned from a range of EU projects (OntoTrans, OntoCommons, OpenModel, DOME 4.0, CoBRAIN and MatCHMaker), it is recommended that the development domain ontologies follows a general methodology consisting of the following steps:

1. [use case](#use-case)
2. [classes](#classes)
3. [relations](#relations)
4. [properties](#properties)
5. [datatypes](#datatypes)

Each of these steps are further elaborated on in the following sub-sections.

## Use case
In order to work efficiently and avoid misunderstandings, it is extremely important to start by defining and agreeing on the purpose and what you want to express with the domain ontology. It is very helpful to have one or a few use cases in mind before you start defining the concepts.  The use case, purpose and scope of the ontology can be documented in the ontology itself using `dcterms:abstract` from [Dublin Core]. See Section [Ontology metadata] for additional recommendations for how to document a domain ontology.

## Classes
List the objects (materials, samples, agents, datasets, software codes, etc…) and processes (measurements, simulations, technological processes, workflows, etc…) you need. If you have several levels of generality, like

Object  Constituent  MicrostructureConstituent  Grain  CementGrain
              UnhydratedCementGrain

it may be helpful to use a simple graphical tool to visualise how the objects and processes  are related hierarchically (taxonomically). 
All objects and processes should have unique IRIs and descriptive labels and elucidations. 

## Relations
EMMO is anchored in a novel mereocausal theory [5] providing a consistent and expressive language for expressing relations between the objects and processes. Mereocausality is the combination of mereology (theory of whole and parts) and causality (theory of cause and effect). Figure 3 and Figure 4 show a 4D graphical representation of mereological relations between objects and processes. 


## Properties
List all the properties that are used in the use case. A property is atomic, meaning that is not an aggregate of other properties relating to the same object (a collection of properties referring to the same object is called a description). Relate physical entities and processes to their properties/descriptions using the semiotic relation hasProperty/hasDescription. 

##Datatypes
In use cases where you want to store the actual data in the knowledge base, a datatype should be assigned to the datum/properties. However, since MatCHMaker uses the DCAT vocabulary to refer to data sources in a standardised way, datatypes have not been defined in the MatCHMaker domain ontologies.


[1]: https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10296887
[Dublin Core]: https://www.dublincore.org/specifications/dublin-core/dcmi-terms/
[Ontology metadata]: xxx

