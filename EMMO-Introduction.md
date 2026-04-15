# Contents

1. [The EMMO Ontology](#1-The-EMMO-Ontology)
   1. [EMMO Top Level](#11-EMMO-Top-Level)
   2. [EMMO Middle Level](#12-EMMO-Middle-Level)
   3. [Domain Ontologies](#13-Domain-Ontologies)
2. [EMMO Conceptual Subset for Practical Applications](#2-EMMO-Conceptual-Subset-for-Practical-Applications)
   1. [4D Approach](#21-4D-Approach)
   2. [Object and Process](#22-Object-and-Process)
   3. [Mereological Relations](#23-Mereological-Relations)
      - [Proper Overlap](#Proper-Overlap)
      - [Spatial and Temporal Parts](#Spatial-and-Temporal-Parts)
   4. [Causation](#24-Causation)
   5. [Semiotic Framework](#25-Semiotic-Framework)
      - [Semiosis](#Semiosis)
      - [Properties, Quantities and Units](#Properties-Quantities-and-Units)
   6. [Workflows and Knowledge Generation](#26-Workflows-and-Knowledge-Generation)
3. [Conceptualisation Methodology](#3-Conceptualisation-Methodology)
   1. [The EMMO Conceptualisation Board](#31-The-EMMO-Conceptualisation-Board)
   2. [Object and Process Class Concepts](#32-Object-and-Process-Class-Concepts)
   3. [Mereocausal Representation of User Cases](#33-Mereocausal-Representation-of-User-Cases)
   4. [Properties Association](#34-Properties-Association)
   5. [Workflows](#35-Workflows)
4. [Example OWL 2 DL Ontology](#4-Example-OWL-2-DL-Ontology)
5. [Data Mapping Example](#5-Data-Mapping-Example)
6. [Annex](#6-Annex)
   1. [Abbreviations](#61-Abbreviations)


# 1 The EMMO Ontology

There has been considerable improvement in the fields of ontologies, terminology, classification, and data
documentation in the last couple of decades.

EMMO is a multidisciplinary effort to develop a standard representational framework (the ontology) for applied sciences. It is based on physics, analytical philosophy and information and communication technologies. It has been instigated by materials science to provide a framework for knowledge capture that is consistent with scientific principles and methodologies. It is released under a Creative Commons [CC BY 4.0](https://github.com/emmo-repo/EMMO/blob/master/LICENSE) license.

The name *Elementary Multiperspective Material Ontology* should be understood as follows:

• Elementary means, amongst others, that EMMO is a discrete ontology assuming the existence of a
smallest possible 4D world object in space and time. The term Elementary in EMMO refers to objects
that cannot be divided further in space. Elementary also emphasizes EMMO being a fundamental, top-level ontology.

• Multiperspective highlights a very important aspect of EMMO - that it is possible to describe the world
from different perspectives. This makes the ontology both flexible and expressive.

• Material (as the opposite of immaterial) emphasises that EMMO is strictly nominalistic, meaning that
it assumes that abstracts do not exist. Material also refers to the historical scope of EMMO aiming at
the description of materials and thus to cover the needs of physicists and applied scientists.

• Ontology, EMMO is an ontology. It is based on fundamental philosophical concepts like semiosis,
mereology, and topology.

The EMMO ontology is structured in shells, expressed by specific ontology fragments, that extends from
fundamental concepts to the application domains, following the dependency flow. An overview of the EMMO levels and modular structure is given in Figure 1. The EMMO top-level ontology consists of the foundation level, which introduces the fundamental theory of [mereocausality](https://github.com/emmo-repo/EMMO/wiki/Mereocausality) and the perspective level, which supports a pluralistic representation of the world.

The EMMO middle-level ontology consists of the Reference level, which includes the full standard model of physics and the representation of data and information, and the Discipline level, providing a common foundation for different disciplines including metrology, materials and manufacturing. Each level is implemented in a set of interdependent modules.

<table>
  <tr>
    <td><img src="images/Introduction/EMMO-structure-description.png" alt="EMMO levels description" height="480"></td>
    <td><img src="images/Introduction/EMMO-structure-overview.png" alt="EMMO structure overview" height="480"></td>
  </tr>
</table>

#### Figure 1 - EMMO Levels

## 1.1 EMMO Top Level
The [EMMO top level](https://w3id.org/emmo/tlo) is the group of fundamental axioms that constitute the philosophical foundation of the EMMO. It starts from causality and mereology, from which it derives space and time. Adopting a physicalistic/nominalistic perspective, the EMMO defines real world objects as 4D objects that are always extended in space and time (i.e. real-world objects cannot be spaceless nor timeless). For this reason, abstract objects, i.e. objects that do not extend in space and time, are forbidden in the EMMO.

EMMO is strongly based on the analytical philosophy discipline semiotics. The role of abstract objects is in EMMO fulfilled by semiotic objects, i.e. real-world objects (e.g. symbol or sign) that stand for other real-world objects that are to be interpreted by an agent. These symbols appear in actions (semiotic processes) meant to communicate meaning by establishing relationships between symbols (signs).

Another important building block of from analytical philosophy is atomistic mereology applied to 4D objects. The EMMO calls it 'quantum mereology', since there is an epistemological limit to how fine we can resolve space and time due to the uncertainty principles.

### 1.1.1 Foundation Level

The [foundation](https://w3id.org/emmo/foundation) module introduces the fundamental mereocausality concepts and their relations with the real-world objects that they represent. The EMMO uses mereocausality as the ground for all the subsequent ontology modules. 
Core concepts are the *Quantum* class and Causality or causal connection. The Quantum is the most fundamental item of the EMMO (both mereologically and causally). Causal connection describes how entities affect each other, and conceptually precedes time and space relations. In the EMMO causality is the foundation for space and time relations.
By combining Quantum and causal connections, we arrive at the four disjoint classes shown in the bottom level of Figure 2: the *Quantum* itself, the causal connection of Quantum entities without any spatial extension (*CausalPath*), the *CausalSystem*, which has a temporal as well as spatial structure, representing interacting entities, and the *Collection*, which is not causally self-connected. 
These can be grouped into covering classes of *CausalParticle* (entities without spatial structure), *CausalStructure* (entities with temporal structure) and *CausalCluster* (at least two non causally connected Quantums) as shown in Figure 2. These are subclasses of two highest level EMMO concepts, *Item* and *Fusion*. 

The *Item* is the class of all the individuals that stand for world objects that are a self-connected composition of more than one quantum object and whose temporal parts are always self-connected. In contrast, the *Fusion* class stands for any entity that is made up of more than one quantum object regardless of whether they are self-connected or not. It captures the concept of a set, but exluding singletons. 

This module also introduces the fundamental mereocausality relations used to distinguish between space and time dimensions.

<img src="images/Introduction/mereocausality-taxonomy.png" alt="mereocausality-taxonomy" width="700" />

#### Figure 2 - EMMO Top Level

In EMMO, the only univocally defined real world object is the *CausalSystem* individual called **Universe** that stands for the universe. Every other real-world object is a composition of elementaries up to the most
comprehensive object, the **Universe**. Intermediate objects are not univocally defined, but their definition is provided according to some specific philosophical perspectives. This is an expression of reductionism (i.e. objects are made of sub-objects) and epistemological pluralism (i.e. objects are always defined according to the perspective of an interpreter, or a class of interpreters).

### 1.1.2 Perspective Level
Complementing the mereocausality foundations at the Top Level is the [perspectives](https://w3id.org/emmo/perspectives) module. EMMO embraces pluralism by providing different ways to describe the world according to different perspectives. The Perspective class collects the different ways to represent the objects that populate the conceptual region between the elementary and universe levels. EMMO also allows to combine different perspectives to gain additional expressivity.

<img src="images/Introduction/emmo-perspectives.png" alt="emmo-perspectives" width="600" />

#### Figure 3 - EMMO Perspective Level

The *Persistence* perspective consider 4D objects as they extend in time (*process*) or as they persist in time (*object*). It introduces a sometime useful categorization that characterizes persistency through continuant and occurrent concepts, even though this distinction is only cognitively defined.

The *Holistic* perspective class considers the importance and role of the whole and introduces the concept of real-world objects that unfold in time in a way that has a meaning for the EMMO user, through the definition of the classes *Process* and *Participant*.

The *Reductionistic* perspective class uses the fundamental non-transitive parthood relation, called direct
parthood, to provide a powerful granularity description of multiscale real-world objects. The EMMO can in
principle represents the **Universe** with direct parthood relations as a direct rooted tree up to its elementary constituents.

The *Contrast* perspective class introduces the concept of real-world objects that display some variation in their properties. It includes data and information as well as any recognisable patterns in space or time, e.g images. Under this class the EMMO categorises e.g. formal languages, pictures, geometry, mathematics, and sounds. Phenomenic objects can be used in a semiotic process as signs.

The *Structural* perspective class categorises causal structures according to the mereological relations between the whole and the parts, taking into account their types.

The *Semiotics* perspective is inspired by Pierce's semiotic theory. It introduces the concept of the *semiosis* process and its associated *semiotic entities* (*Referent*, *Sign*, *Interpreter* and *Interpretant*). It forms the basis in EMMO to represent triangular relationships between "objects" (*Referent*), what "we perceive and say about them" (*Interpretant* and *Sign*), according to whom or what (*Interpreter*). In Figure 4, some example classes are included for an Observation Semiosis which, according to some Observer leads to an Observed, e.g. the human obervation of the colour of an object.

<img src="images/Introduction/semiotics_simplified.png" alt="emmo-semiotics" width="400" />

#### Figure 4 - EMMO Semiotics



## 1.2 EMMO Middle Level
The EMMO Middle Level (MLO) provides the source classes for domain and application ontologies. 

### 1.2.1 Reference Level
For the representation of the materials world, classes based on the Standard Model are introduced which are directly based on the EMMO mereocausal foundation. This underscores the fundamental role that physics, chemistry and materials science plays in the EMMO. 

Complementing the Physicalistic representation (see Section 1.2.3) are modules based on the Perspectives. In this way, high level concepts of wide importance are defined, including PhysicalObject, Substance, Elementary Particle, Information, Dataset, IntentionalProcess, Procedure and Workflow.

#### Table 1 – EMMO Reference Level Modules

| Reference Domain | IRI                                               |
|------------------|---------------------------------------------------|
| Data             | http://w3id.org/emmo/reference/data               |
| Information      | http://w3id.org/emmo/reference/information        |
| Persholistic     | http://w3id.org/emmo/reference/persholistic       |
| Physicalistic    | http://w3id.org/emmo/reference/physicalistic      | 
| Standard Model  | http://w3id.org/emmo/reference/standardmodel       |
| Symbolic         | http://w3id.org/emmo/reference/symbolic           |
| Workflow         | http://w3id.org/emmo/reference/workflow           |


### 1.2.2 Discipline Level
EMMO comes with a set of generic discipline ontologies that combine perspectives with ontologisation of
common concepts like materials, math, units, etc. intended to be shared by domain ontologies. The Discipline Level
ontologies are intended to be used by domain ontologies and imported separately using the IRIs listed in the table below with the current set of reference ontologies.

#### Table 2 – EMMO Discpline Level Modules

| Discipline       | IRI                                               |
|------------------|---------------------------------------------------|
| Materials        | http://w3id.org/emmo/disciplines/materials        |
| Manufacturing    | http://w3id.org/emmo/disciplines/manufacturing    |
| Math             | http://w3id.org/emmo/disciplines/math             |
| Models           | http://w3id.org/emmo/disciplines/models           |
| Properties       | http://w3id.org/emmo/disciplines/properties       |
| Metrology        | http://w3id.org/emmo/disciplines/metrology        |
| Isq              | http://w3id.org/emmo/disciplines/isq              |
| Si System        | http://w3id.org/emmo/disciplines/sisystem         |
| Periodic table   | http://w3id.org/emmo/disciplines/periodictable    |
| Chemistry        | http://w3id.org/emmo/disciplines/chemistry        |
| Computer Science | http://w3id.org/emmo/disciplines/computerscience  |
| Data Set         | http://w3id.org/emmo/disciplines/dataset          |
| Geometry         | http://w3id.org/emmo/disciplines/geometrical      |
| Perceptual       | http://w3id.org/emmo/disciplines/perceptual       |

### 1.2.3 Physicalistic Middle Level
A physics, chemistry and materials science based representation of the world is a key remit of EMMO. Hence, in order to support well-founded domain ontology developments for all natural science domains, the EMMO Middle Level provides foundational physics, chemistry, matter and materials entities as roots (such as Elementary Particle, Molecular Entity, Matter). Key concepts from the Standard Model of physics provide the connection between the mereocausality foundation of EMMO and the more applied concepts of physics and chemistry, which in turn provide the root for materials classes, as shown in Figure 5.  

<img src="images/Introduction/physicalistic.svg" alt="EMMO Physicalistic" width="800" />

#### Figure 5 - EMMO Physicalistic backbone


## 1.3 Domain Ontologies
Currently there are several domain ontologies in development that use EMMO as the top and middle level
ontology. Typically, they import one of the versions of EMMO listed on https://emmo-repo.github.io/. The
following table lists the public EMMO-based domain ontologies that we are aware of. Please create an issue if you have a public domain ontology that you think should be listed here.

#### Table 3 - EMMO Domain Modules

| Reference Domain                                          | IRI                                                              |
|-----------------------------------------------------------|------------------------------------------------------------------|
| Characterisation Methodology Domain Ontology (CHAMEO)     | https://github.com/emmo-repo/domain-characterisation-methodology |
| Battery Interface Ontology (BattINFO)                     | https://github.com/BIG-MAP/BattINFO                              |
| General Process Ontology (GPO)                            | https://github.com/General-Process-Ontology/ontology             |
| Ontology for the Battery Value Chain (BVC)                | https://github.com/Battery-Value-Chain-Ontology/ontology         |
| Crystallography                                           | https://github.com/emmo-repo/domain-crystallography              |
| CIF ontology                                              | https://github.com/emmo-repo/CIF-ontology                        |
| Domain Ontology for Additive Manufacturing (DOAM)         | https://github.com/emmo-repo/doam                                |
| Mechanical Testing                                        | https://github.com/emmo-repo/domain-mechanical-testing           |
| Microstructure domain ontology                            | https://github.com/emmo-repo/domain-ontology                     |
| Datamodel ontology                                        | https://github.com/emmo-repo/datamodel-ontology                  |
| Mappings ontology                                         | https://github.com/emmo-repo/domain-mappings                     |
| Open Translation Environment Interface Ontologies (OTEIO) | https://github.com/emmo-repo/oteio                               |
| Atomistic and Electronic Modelling                        | https://github.com/emmo-repo/domain-atomistic                    |
| EMMO example domain ontologies                            | https://github.com/emmo-repo/EMMO/tree/master/domain             |

# 2 EMMO Conceptual Subset for Practical Applications
The complexity of the EMMO ontology is something that cannot be easily handled by a non-expert in formal
ontologies, which is the case among the almost entirety of experts in scientific and technical domains. For this reason, the conceptual framework available to the application domain experts has been reduced to the minimal number of concepts required to express the user cases but still manageable by ontology novices. The ontology subset is directly mapped to the overall EMMO ontology, so that it is possible to place the domain knowledge base within the larger and more logically complex EMMO framework.

In the following sections, the EMMO concepts that constitute the TBox foundations are introduced.

## 2.1 4D Approach
The EMMO is intrinsically four-dimensional, meaning that real-world entities are represented as always
extending in 4D. The reasons for this choice are related to the intrinsically evolutionary nature of physical
phenomena, just like the concept of bond (which is behind every object definition) which requires the
establishment in time of persistent interactions between the bonded entities.

Without entering in the details, a generic entity is represented using a graphical representation like the one in Figure 6, where the evolution in time is expressed by the horizontal extension, while the spatial extension is expressed by the vertical extension, and different entities are represented by polygons that may or may not
overlap.

![4D Representation](https://github.com/emmo-repo/EMMO/assets/157598750/c887f8bf-f88e-45e7-818c-77b11ec7a1be)
#### Figure 6 - 4D Representation

## 2.2 Object and Process
In the EMMO the object/process distinction is simply a matter of convenience since in a 4D conceptualisation
everything is unfolding in time, and stationarity depends upon observer time scale. However, it is still
convenient to retain an object-process distinction since it is naturally rooted in the common sensical way to
discuss about the world and may facilitate the comprehension of the concepts by domain experts.

More specifically, an entity is called a **process** if its defining class (or type) is expressed according to how it extends in time (focus on temporal evolution), or an **object** if its defining class is expressed according to how it persists in time (focus on spatial configuration). The same individual may then be a process or an object, or both, depending on the class to which it belongs. For example, the same 4D entity representing a human being, which is an object, can represent the process of aging, which is of course a process.

The OWL 2 DL classes **Object** and **Process** are then the fundamental classes used in constructing the initial domain or application ontology, as shown in Figure 7.

![Object/Process Taxonomy](https://github.com/emmo-repo/EMMO/assets/157598750/d52d09f8-2b8f-4a8a-a25c-4fde682a6ef6)
#### Figure 7 - Object/Process Taxonomy

## 2.3 Mereological Relations

The mereocausality relationships are the backbone of the EMMO, being the union of a mereology and a causal
theory. Mereology is the theory formalising the relations between a whole and its parts, through the
fundamental concept of parthood. In constructing the domain or application ontology we make use of a simple subset of mereological relations: overlap, parthood, and spatial/temporal parthood, expressing intuitively their meaning through the above introduced graphical representation.

## *Proper Overlap*

The relation of **proper overlap** occurs between two entities that share some of their parts, but they both still retain some parts that are not shared. Proper overlap is formalized by the **symmetric** object property
*isProperOverlapOf* and provides several sub-relations as shown in Figure 8, when the object/process distinction
is used to classify the related entities.

![Proper overlap sub-relations diagram](https://github.com/emmo-repo/EMMO/assets/157598750/d1d18c4e-8d38-455a-bace-f94cef045e20)
##### (continuous line standing for objects, dashed line for processes, and relations going from the grey to the white boxes)
#### Figure 8 - Proper overlap sub-relations


The *isAddedTo* and *isRemovedTo* relations are used to represent user cases when a generic entity overlaps an
object, within which its temporal evolution starts or ends. For example, it can be used to represent the injection of powders into a HVOF jet, or the ejection of molten particles from the same jet.

The *isOutputOf* and *isInputOf* relations are used to represent user cases when a generic entity overlaps a
process, within which its temporal evolution starts or ends. These are the typical relations used to represent
the sample coming out from an experimental procedure, or the gas feed used for a spraying process.

The *affects* and *partakesIn* relations are used to represent user cases when a generic entity overlaps an object, and it persists before and after the overlap. For example, these relations can be used to represent a component that is used into a device and then extracted and reused into another device.

The *contributesTo* and *participatesTo* relations are used to represent user cases when a generic entity overlaps a process, and it persists before and after the overlap. These are the typical relations used to represent a device such a HVOF torch that participates to an experimental procedure.

## Spatial and Temporal Parts

**Parthood** occurs when two entities overlap but one is completely comprised within the other. By combining
the concepts of process and object, we can introduce different types of sub-relations. The fact that the part
covers (or not) the overall spatial extension of the whole leads us to the concepts of **spatial and temporal parts**, which are of paramount importance for the representation of actual real-world user cases. A summary of the parthood sub-relations (always **antisymmetric**) is shown in Figure 9.

The *isConstituentOf* and *isSubjectOf* relations are used to represent user cases when an object is spatial or
temporal part of another object respectively. For example, they can be used to represent the constituent parts
of a device (e.g., the components of a characterisation system), or a particular configuration expressed by an
object.

The *isConstitutiveProcessOf* and *isBehaviourOf* relations are used to represent user cases when a process is
spatial of temporal part of an object respectively. For example, they can be used to represent the constituent
processes that makes a device work (e.g., heat exchange), or a particular behaviour of a device (e.g., the pre-heating phase).

The *isProperParticipantOf* and *isStatusOf* relations are used to represent user cases when an object is spatial of temporal part of a process respectively. For example, they can be used to represent an entity that participates in a process for the duration of the process itself (i.e., a role such as the experimentalist on a particular test), or a particular state of a process (e.g., a young man as temporal part of the overall human aging process).

The *isSubProcessOf* and *isStageOf* relations are used to represent user cases when a process is spatial of
temporal part of another process respectively. For example, they can be used to represent the constituent
processes that make a process occur (e.g., heat exchange in a HVOF deposition), or a particular stage of process.

![Spatial and Temporal Parts](https://github.com/emmo-repo/EMMO/assets/157598750/f8402d10-ab79-41dd-8f47-fcecc1f1bca9)
#### Figure 9 - Spatial and Temporal Parts

## 2.4 Causation
Causality in the EMMO is an extremely powerful relation that extends from the elementary particle level,
including the representation of quantum systems, up to the macroscopic level. A detailed discussion on Causality in EMMO can be found [here](https://github.com/emmo-repo/EMMO/wiki/Mereocausality). However, in most practical applications of EMMO it is sufficient to work with a reduced level of complexity, and in particular with a subset of relations that are more closely related to applications. The causal relations that have been included in the EMMO subset discussed below hence refer only to macroscopic entities, and are summarized in Figure 10 and Figure 11.
Causality between macroscopic entities is expressed by two relations families:

- **Temporal causation**, which is always **asymmetric** and expresses the evolution of entities distinguishing
between causing entity and effected entity. Direct causation, without intermediaries, is expressed by
*hasNext* or *hasNextStep* relations, while causation with intermediate entities is expressed by *precedes*
or *hasSubsequentStep* relations.

![Temporal Causality Relations](https://github.com/emmo-repo/EMMO/assets/157598750/eee1c322-ac01-433d-9983-c573c7eef575)
#### Figure 10 - Temporal Causality Relations

- **Spatial causation**, which is always **symmetric** and expresses the mutual influence between entities.
The *isAdjacentTo* and *communicatesWith* relations express a direct interaction between entities,
without intermediaries. The *indirectlyAffects* and *indirectlyCommunicatesWith* relations express an
indirect interaction, with intermediaries. Spatial causation can be used to represent spatial
configurations.

![Spatial Causality Relations](https://github.com/emmo-repo/EMMO/assets/157598750/dacd8eb7-4039-49b9-9332-61fbd79c52d0)
#### Figure 11 - Spatial Causality Relations

## 2.5 Semiotic Framework
The EMMO is designed to formalise the way in which a property (e.g., physical quantity, names, pictures) is
generated according to a particular procedure (e.g., observation, modelling, characterisation) by means of a
semiotic based approach.

## Semiosis

The semiotic triangle is shown in Figure 12, where the semiotic process (in the centre) hosts the Referent, which is the 'target' object or process (the observed entity), the Sign (the entity that stands for the Referent) and the Interpreter (the agent responsible for the generation of the sign). This general schema can represent modelling and characterisation activities, keeping track of the details of the generation process.

For example, a cold spray process (Referent) can be observed (Semiosis) by an experimentalist (Interpreter) to keep track of the running time (Sign). A SEM (Interpreter) can scan (Semiosis) a coated substrate (Referent) and provide an image (Sign). A microstructure (Referent) can be modelled (Semiosis) by a simulation software (Interpreter) to provide a prediction for its mechanical properties (Sign).

<img src="images/Introduction/semiosis_triangle.svg" alt="EMMO Semiotics Triangle" width="400" />

#### Figure 12 - EMMO Semiotic Triangle

More than one Sign can be used to refer to the same entity, as shown in Figure 13. These could be multiple properties and/or different characterisation or modelling investigations. In fact, things like physical properties, names, attributes, location, time, or any data in general, are Signs generated through a **subjective semiotic process**, that holds only for a particular class of interpreters. 

![Multiple Semiosis](https://github.com/emmo-repo/EMMO/assets/157598750/75f82490-1559-4c27-8c19-9c2e4611054c)
#### Figure 13 - Multiple Semiosis

## Properties, Quantities and Units

In most domains and applications, we are interested in a particular subclass of signs, called **properties**, which are the ones obtained through a well-defined procedure of interaction (e.g., a characterisation procedure, a modelling workflow, using a physical model such as Fourier law for heat conduction). Among all possible properties, we are more likely interested in the subclass of **quantities**, which are the properties that can be quantified and that are represented using units of measurement.

To provide a comprehensive representational framework, that can be shared between different domains, the
EMMO includes:

- a taxonomy of quantities that includes: objective and subjective properties, ordinal quantities (such as hardness) and physical quantities (Figure 14)
- the physical quantities formalised by the **International System of Quantities (ISQ)** [1] and its ISO 80000 categories, see Figure 14
- a general metrological framework based on the **International Vocabulary of Metrology**[2], as shown in Figure 15
- a framework for the system of units based in the **International System of Units (SI)**[3], as shown in Figure 16

These EMMO modules, based on semiotics, enable the domain and application ontology to represent in a comprehensive way all the methodologies that can be used to generate information about a particular entity. The network of entities and information collected within the project (i.e., the mereocausally represented states of things and the semiotic processes used to observe them) is the **knowledge base**.

<img src="images/Introduction/quantities_ISO8000.png" alt="EMMO Quantities Taxonomy" width="900" />

#### Figure 14 - EMMO Quantities taxonomy including classification according to ISO 8000 [1]

<img src="images/Introduction/emmo_metrology.png" alt="EMMO Metrology" width="700" />

#### Figure 15 - EMMO Metrology according to the International Vocabulary of Metrology [2]
[
![EMMO International System of Units](https://github.com/emmo-repo/EMMO/assets/157598750/e91f163a-7420-445c-a3c4-4f0dd01498f3)
#### Figure 16 - EMMO implementation of the International System of Units [3]

[1] https://www.iso.org/standard/76921.html

[2] https://www.bipm.org/documents/20126/54295284/VIM4_CD_210111c.pdf

[3] https://www.bipm.org/en/measurement-units

## 2.6 Workflows and Knowledge Generation
The combination of mereocausality relations and semiotic processes enables the **representation of workflows**
that can be **simulation workflows (MODA)** or **characterisation workflows (CHADA)**, or more generally any
potential procedure that generates information about a system. The process of knowledge generation can be
represented in the EMMO as shown in Figure 17, where the input (if present), the output and the subject of the
observation are related together using mereocausal relationships.

This approach can be used to represent **complex workflows**, such the ones that results from the concatenation
of more than on MODA, as shown in Figure 18, and it is possible to focus on the data flow or the task flow
representations. Moreover, it can go beyond the MODA, and represent meta-modelling activities such as the
usage of data-based models, when AI approach is used to create surrogate models starting from experimental
data or physics-based modelling data, as shown in Figure 19.

![Knowledge generation examples](https://github.com/emmo-repo/EMMO/assets/157598750/5f5dda14-4e6a-4a06-b143-4f77f13ac671)
#### Figure 17 - Knowledge generation examples

![Data-based and task-based MODA workflow example](https://github.com/emmo-repo/EMMO/assets/157598750/168195c8-e020-416d-b6b8-d8940512233b)
#### Figure 18 - Data-based and task-based MODA workflow example

![Meta-modelling workflow example](https://github.com/emmo-repo/EMMO/assets/157598750/85e64316-853b-4fe4-b35b-a00e4d172d8d)
#### Figure 19 - Meta-modelling workflow example

# 3 Conceptualisation Methodology
One of the most important challenges in developing a domain ontology for a specific community of users is to
enable the community to express the concepts that make up their overall knowledge framework in a way that
can be easily understood by them and by other potential users with similar or different backgrounds.

Gathering and formalising a domain knowledge is done through the process of **conceptualisation**, i.e., by
identifying ontological concepts in the form of classes, relations, and axiomatic constraints that cover the
domain of interest. To overcome the **barriers** coming from the lack of expertise in ontology engineering, the OntoTrans project has developed a methodology for the interaction between the **translator** and the industrial stakeholders, aimed to facilitate collective contributions to the conceptualization effort.

## 3.1 The EMMO Conceptualisation Board
Prior to starting with ontology implementation in semantic web technologies, domain and ontology experts are advised to collaboratively agree on the concepts and relations that need to be represented in order to achieve the desired objectives of the ontology. For further details on ontology design, including competency questions, see Reference: Poveda-Villalón, M.; Fernández-Izquierdo, A.; Fernández-López, M.; García-Castro, R. LOT: An Industrial Oriented Ontology Engineering Framework. Engineering Applications of Artificial Intelligence 2022, 111, 104755. https://doi.org/10.1016/j.engappai.2022.104755.

The conceptualisation board has been [designed](https://ontotrans.eu/) to be used in a collaborative online platform (such as MIRO[4] ) to enable participants to contribute to the conceptualisation development and is shown in Figure 20. It guides participants from left to right to:
1. Introduce the class concepts needed to **describe** the user case
2. expressing axioms to better define what classes represent **relating** them using mereocausal relations
3. introduce the properties used to **determine** (or characterise) the entities
4. introduce the datatypes used to **express** the properties (e.g., double, string)
5. define the **serialisation** for each datatype (e.g., file format)
6. express how the properties are obtained by introducing the concept of **knowledge generators**
7. formalise the **workflows** (e.g. materials process, manufacturing, modelling, characterisation) using the concepts introduced in the previous blocks


![Conceptualisation board](https://github.com/emmo-repo/EMMO/assets/157598750/f2ce90a0-9c3f-4fa9-8085-e49c99a0a417)
#### Figure 20 - Conceptualisation board

Besides that, it provides a place to list the references to domain literature (e.g., standards) and to propose labels and definitions. The board has been populated through a collaborative effort, involving all WP1 partners.

This deliverable focuses on the points from 1 to 3. T1.4 activities will cover the serialisation of the datatypes, and the populating of the knowledge base.

[4] https://miro.com

## 3.2 Object and Process Class Concepts
As an example, the first block has been populated by classes expressing relevant concepts in the field of thermal spraying technology from the CoBRAIN project, classifying them as object or process. The results are shown in Figure 21. For each class a set of labels, a definition, a comment, and a list of domain literature sources has been provided to better clarify the concept behind the class.

![Mereocausal Representation of User Cases](https://github.com/emmo-repo/EMMO/assets/157598750/e4c5597a-7094-420f-9108-72f61683ef7d)
#### Figure 21 - Describe block, expressing the object/process class concepts

## 3.3 Mereocausal Representation of User Cases

The second block has been populated by expressing the relations between classes using axioms in the
*Subject/Predicate/Quantifier/Object* form (e.g., COATING *isOutputOf* **some** *THERMALSPRAYING*). The mereocausal relations are summarised on the left of the block, to facilitate the users, as shown in Figure 22. An example of user case in 4D diagram has also been provided and shown in detail in Figure 23. The example represents the
temporal parts that constitute the sub-objects of a substrate going through the preparation stages (i.e., roughening, cleaning, tooling, and masking) and the thermal spraying deposition process. Besides that, it
describes related devices (e.g., the thermal spraying system) and processes (e.g., gas feeding).

It is important to understand **the representation of the user case itself is a form of knowledge without data**, since it documents in a formal way the state of things occurring during a specific run. This arrangement of things can also be analysed using AI tools to find recurring patterns according to a specific KPI (e.g., to find the user case structure that provides samples with highest hardness values).

![Relate block, expressing the mereocausality relations between classes as axioms (Subject/Predicate/Quantifier/Object)](https://github.com/emmo-repo/EMMO/assets/157598750/84835075-8dd5-4a87-a52e-5f0d306de93d)
#### Figure 22 - Relate block, expressing the mereocausality relations between classes as axioms (Subject/Predicate/Quantifier/Object)

![User Case conceptualisation example](https://github.com/emmo-repo/EMMO/assets/157598750/1b4651f7-ab25-4538-b1dc-75848a171ddd)
#### Figure 23 - User Case conceptualisation example

## 3.4 Properties Association
The third block has been populated by listing all the properties that are relevant for the thermal spraying
process, and then connecting the properties to each respective entity. For each property a reference to the ISQ, to the unit of measurement and to the literature sources has been provided, as documentation.

![Determine block, expressing the properties used to characterise each class entity](https://github.com/emmo-repo/EMMO/assets/157598750/f8f11455-2996-46ab-9dfc-a6269075f1ff)
#### Figure 24 - Determine block, expressing the properties used to characterise each class entity

## 3.5 Workflows
An example of a workflow, a simple simulation is represented using the CoBRAIN subset in Figure 25,
including the connection between the material and the model, the simulation input and output, the data
structures, the individuals (i.e., the ABox) that stands for a specific simulation run, and the actual data
serialisation.

![Ontologisation of a simulation workflow](https://github.com/emmo-repo/EMMO/assets/157598750/6d0b3653-f9dd-43d3-8d3b-3b07d6cad712)
#### Figure 25 - Ontologisation of a simulation workflow

#  4 Example OWL 2 DL Ontology
Following the conceptualisation expressed in the conceptualisation board, an OWL 2 DL ontology has been
created, to be used as model in a graph database . As an example, the CoBRAIN ontology will be made public as soon as the final version will be achieved), with IRI https://www.cobrain-project.eu/thermalspraying.

The ontology has been developed using the Protégé tool for OWL 2 DL ontology development[5] as shown in
Figure 26. The ontology provides a taxonomy of classes that can be used to represent the thermal spraying
process, as shown in Figure 27, together with the subset of EMMO mereocausality and semiotic relationships,
as shown in Figure 28. It provides also a taxonomy of classes for the representation of datatypes and properties, as shown in Figure 29.

The OWL 2 DL serialisation of the CoBRAIN ontology is provided as [Annex I](#6-Annex-I).

![CoBRAIN Ontology in Protégé](https://github.com/emmo-repo/EMMO/assets/157598750/4db93e36-1c2c-4b2a-8a83-739e0538863a)
#### Figure 26 - CoBRAIN Ontology in Protégé

![CoBRAIN Ontology Object/Process Taxonomy](https://github.com/emmo-repo/EMMO/assets/157598750/cce6ffa3-9ac4-4200-be50-7417579c52c8)
#### Left : Figure 27 - CoBRAIN Ontology Object/Process Taxonomy
#### Right : Figure 28 - CoBRAIN Ontology Object Property Hierarchy

![CoBRAIN Ontology Property and Data Taxonomy](https://github.com/emmo-repo/EMMO/assets/157598750/66f91947-b8a1-4379-a96c-4bb95646ff09)
#### Figure 29 - CoBRAIN Ontology Property and Data Taxonomy

[5] https://protege.stanford.edu/

# 5 Data Mapping Example
As an example, a dataset for nanoindentation is shown in Figure 30, listing the data and metadata foreseen
by this application. The Excel table collecting all the dataset entries is shown in Figure 31, where each row is representing a specific nanoindentation characterisation process. The mapping between the dataset Excel
serialisation and the graph database is shown in Figure 32, where each column has been interpreted semantically according to the CoBRAIN ontology concepts and related to the other columns using the relations provided by the EMMO subset, using in a Subject/Predicate/Object schema.

Using this approach, it is possible for the end users to store the data using traditional, easy to use tools (such as Excel spreadsheets), without the need for training in ontology engineering or data management. The
spreadsheet will be imported into the knowledge graph thanks to the related mapping.

![Nanoindentation Dataset](https://github.com/emmo-repo/EMMO/assets/157598750/4ac5d3a1-b7fb-4e67-99cc-c9bfab075b69)
#### Figure 30 - Nanoindentation Dataset

![Nanoindentation Excel Table](https://github.com/emmo-repo/EMMO/assets/157598750/4e157605-b509-4d7e-bb50-f542f9ea1a81)
#### Figure 31 - Nanoindentation Excel Table

![Nanoindentation Mapping](https://github.com/emmo-repo/EMMO/assets/157598750/ed0bc160-ee0b-4ad0-b558-bd94ecff2ef1)
#### Figure 32 - Nanoindentation Mapping


# 6 Annex

## 6.1 Abbreviations

| Abbreviation | Definition                                      |
|:------------:|:------------------------------------------------|
| CHADA        | Characterisation Data                           |
| DB           | Database                                        |
| DMP          | Data Management Plan                            |
| EMCC         | The European Materials Characterisation Council |
| EMMC         | The European Materials Modelling Council        |
| EMMO         | Elementary Multiperspective Material Ontology   |
| ISQ          | International System of Quantities ISO 80000    |
| KB           | Knowledge Base                                  |
| KME          | Knowledge Management Environment                |
| MODA         | Materials Modelling Data                        |
| OTE          | Open Translation Environment                    |
| TRL          | Technology Readiness Level                      |
