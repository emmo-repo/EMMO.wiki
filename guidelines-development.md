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

> [!NOTE]
> _**FIXME**: Add basic list of classes suggested by Gerhard._
>
> - Object
> - Process
>   - Measurement
>   - Simulation
>   - TechnologyProcess
> - Data
>   - Dataset
>   - Datum
>   - Software
> - Role
>   - Agent
> - Material
> - Property

List the objects (materials, samples, agents, datasets, software codes, etc…) and processes (measurements, simulations, technological processes, workflows, etc…) you need. If you have several levels of generality, like

    Object --> Constituent --> MicrostructureConstituent --> Grain --> CementGrain --> UnhydratedCementGrain

it may be helpful to use a simple graphical tool to visualise how the objects and processes  are related hierarchically (taxonomically).
All objects and processes should have unique IRIs and descriptive labels and elucidations.


## Relations
EMMO is anchored in a novel [mereocausal theory] providing a consistent and expressive language for expressing relations between the objects and processes. Mereocausality is the combination of mereology (theory of whole and parts) and causality (theory of cause and effect). Figure 3 and Figure 4 show a 4D graphical representation of mereological relations between objects and processes.

[[/images/part-of-relations.png|part-of-relations]]

*Figure 3. Part-of relations. An entity that is totally comprised into another. All these relations are subrelations of hasPart. Each case is labelled according to how the grey boxes relate to the white ones. Objects are labelled O and represented by a solid lined box, processes are labelled P and represented by a dashed lined box.  The subject of the triple is grey, the object of the triple is white.*

[[/images/proper-overlap-relations.png|proper-overlap-relations]]

*Figure 4. Proper overlap relations. Two entities that overlap and neither of them is a part of the other. All these relations are subrelation of properOverlaps. Each case is labelled according to how the grey boxes relate to the white ones as described in Figure 3. I can be either an object or process (I stands for Item).*

Figure 5 shows different causal relations between object or process entities. Whether these relations are directed or symmetric determines whether the relation has a temporal or spatial nature.

[[/images/causal-relations.png|causal-relations]]

*Figure 5. Causal relations. Can be temporal (unfold in time, directed) or spatial (unfold in space, symmetric) as well as direct or indirect.*

Finally, Figure 6 shows more high-level relations between some important types of objects and processes.

> [!NOTE]
> _**FIXME**: Update figure to the classes suggested by Gerhard._

[[/images/basic-relations.png|basic-relations]]

*Figure 6. Basic relationships between core concepts. The dual nature of Dataset/Description and Datum/Property is not necessary, but common when dealing with experimental and modelling datasets that have been determined through a semiotic process. The black arrows represent rdf:type relations.*

## Properties
List all the properties that are used in the use case. A property is atomic, meaning that is not an aggregate of other properties relating to the same object (a collection of properties referring to the same object is called a description). Relate physical entities and processes to their properties/descriptions using the semiotic relation hasProperty/hasDescription.

## Datatypes
In use cases where you want to store the actual data in the knowledge base, a datatype should be assigned to the datum/properties.



[1]: https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10296887
[Dublin Core]: https://www.dublincore.org/specifications/dublin-core/dcmi-terms/
[Ontology metadata]: xxx
[mereocausal theory]: https://github.com/emmo-repo/EMMO/wiki/Mereocausality
[excel2onto]: https://emmo-repo.github.io/EMMOntoPy/stable/tools-instructions/#excel2onto
[Protégé]: https://protege.stanford.edu/
[Domain Ontology for Concrete]: https://github.com/emmo-repo/domain-concrete
