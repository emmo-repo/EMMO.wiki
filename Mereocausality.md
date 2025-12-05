# Mereocausality

## Introduction

The EMMO represents the world merging two fundamental approaches: **mereology** and **causality**. Mereology is about the relations between a whole and its parts, while causality is about ordering entities according to causal principles. The union of both theories into a single one, for the representation of our physical universe is called **mereocausality**, a discipline that has been defined by the EMMO developers. 

The full theory beyond EMMO mereocausality <a name="_fn1"></a>[[1]](#fn1) is quite intricate and rooted on some *quantum field theory* basic concepts.  However, it can be used to define several useful terms and relations that we use every day using our language to express our experience of the world, and that can be used intuitively by any user. 

In this tutorial we will understand how to use them, step by step. But remember, not matter how easy it seems, behind each  term or relation there is a logical path provide by the full EMMO theory that roots them down to the level of elementary particle and forces, that is completely hidden by end users but available by more advanced users that wants to dig into it.



## Mereology

While a theory about parts may give you the impression of being trivial, after few steps into it we can assure that it is absolutely not the case. Mereology is a quite well developed logical theory <a name="_fn2"></a>[[2]](#fn2) that provides some powerful conceptual tools to represent the world. Here we will introduce mereological concepts in a very simple and intuitive way using the EMMO relation hierarchy, showing how you can use them in the EMMO to express relations between entities.

### Overlapping

The basic relation that we introduce is **overlapping**, and represent the concept of entities having a part in common. In the EMMO we use `:overlaps` to state overlapping and `:notOverlaps` to state non-overlapping between two entities.

Referring to the figure showing three entities `:a`, `:b` and `:c`

<img src="images/Mereocausality/image-20241206231249107.png" alt="image-20241206231249107" width="200" />

we can state that `:a :overlaps :b` and `:a notOverlaps :c`. It is evident that overlapping and non-overlapping are *symmetric*, since `:b :overlaps :a` and `:c :notOverlaps :a`. But while overlap is *reflexive*, since an entity is always overlapping itself `:a :overlaps :a` , non-overlapping is *irreflexive*, since an entity never non-overlaps itself.

The following figure shows all possible cases expressed by `:a :overlaps :b`

<img src="images/Mereocausality/image-20241206231648157.png" alt="image-20241206231648157" width="500" />

### Parthood and Equality

Now, let's start to distinguish between the above overlapping cases introducing the **parthood** relation, expressed by `:hasPart` that describes when an entity is completely contained into another. It is clear that in both cases

<img src="images/Mereocausality/image-20241206233746410.png" alt="image-20241206233746410" width="200" />

`a` is in relation with `b` with the expression  `:a :hasPart :b` . The parthood relation characteristics are:

- *reflexive*, since an entity has part itself
- *antisymmetric*, since when `:a :hasPart :b` and `:b :hasPart :a` as in the first case then `:a` is the same as `:b`
- *transitive*, since if `:a :hasPart :b` and `:b :hasPart :c`, then `:a :hasPart :c` 

The first case can be expressed by `:a :equalsTo :b`, where with `:equalsTo` we express **equality**. While the second case is expressed by a **proper parthood** relation `:hasProperPart`, where `:a :hasPart :b` but not viceversa.

The inverse relation of `:hasPart` is `:isPartOf` and shares the same characteristics, but goes from `:b` to `:a`.

### Parthood and Overcrossing 

What about the remaining two overlapping cases? It seems that in both cases `:a` is always covered totally or partially by `:b`, without equality. This concept is capture by overcrossing, expressed by `:isOvercrossedBy`.

<img src="images/Mereocausality/image-20241207004318830.png" alt="image-20241207004318830" width="300" />

Both cases are described by `:a :isOvercrossedBy :b`. The characteristic of`:isOvercrossedBy`  is to be *irreflexive*, in order to avoid equality.

The first case can easily expressed univocally by **proper parthood** as `:a :isProperPartOf :b`, using the inverse relation of `:hasProperPart`. The second one by a **proper overlap** relation `:a :properOverlaps :b` expressing overlap without equality, that is *symmetric*.

### Mereology Relations Hierarchy

All the aforementioned relations, and their characteristics, are summarised in the following two hierarchies that constitute the upper part of the EMMO relations, for the direct

<img src="images/Mereocausality/image-20241207010936158.png" alt="image-20241207010936158" width="800" />
<br><br>

and for the inverse relations

<img src="images/Mereocausality/image-20241207010923925.png" alt="image-20241207010923925" width="800" />

These relations alone already provide a very powerful toolkit for the representation of state of things in the world, and are the mereological backbone of the EMMO.

### Mereology Examples

#### Car

The most simple examples for mereology applications is about objects and their composition, in a **3D interpretation of entities**.  For example, a car can be decomposed up to its fundamental constituents in a mereological chain of proper part relations.

```turtle
:car :hasProperPart :wheel, :engine .
:engine :hasProperPart :piston .
:piston :hasProperPart :metallic_material .
:metallic_material :hasProperPart :grain .
:grain :hasProperPart :crystal_cell .
:crystal_cell :hasProperPart :atom .
```

#### Marathon

In this example we shift towards a **4D interpretation of entities**, that is somewhat implicit in our language expressions. For example, to express that we knew someone we sometimes say that "our lives crossed", considering our lifetime as 4D entity extending both in space and time. Similarly, to express that we participate to an event we say that we "take part", meaning that we are one of the part of the event, the overlapping part between our lifetime and the event. 

Let's make the example of an athlete and Olympic games. We can state that Tokyo and Rome marathons have been part of their respective Olympic games activities. Abebe Bikila took part in both marathons, meaning that his life overlapped the two events. This can be expressed as:

```turtle
:TokyoMarathon :isProperPartOf :Olympics1964 .
:RomeMarathon :isProperPartOf :Olympics1960 .
:AbebeBikila :properOverlaps :TokyoMarathon, :RomeMarathon .
```

In a typical 4D graphical representation, where entities are expressed with both their spatial and temporal extensions, these facts as visualised as

<img src="images/Mereocausality/image-20251201173505425.png" alt="image-20251201173505425" width="450" />

and

<img src="images/Mereocausality/image-20251201173531298.png" alt="image-20251201173531298"  width="500" />

From the previous statement it is possible to infer the participation of Bikila to both Olympics games:

```turtle
:AbebeBikila :properOverlaps :Olympics1960, :Olympics1964 .
```

### Atomism

Finally, an important feature of the EMMO is the commitment to the existence of a fundamental **'a-tomic'** (etymologically: in-divisibile) level for parts. This is expressed by defining the class of the entities that have no proper parts, that in the EMMO is called `:Quantum`, to avoid misunderstandings with the chemical concept of atom, and the assertion that every entity has at least a quantum part.

This concept is elucidated in the following figure. We will call **macro-entity** every entity that is not a-tomic or, in other words, every entity which is not quantum. We will represent macroentities graphically as a white circle, while quantum entities are represented graphically as black filled circles.

<img src="images/Mereocausality/image-20251128090817891.png" alt="image-20241207010936158" width="250" />

What is the interpretation of `:Quantum`? It may be interpreted as an elementary particle between two fundamental forces interactions, but we need to wait the definition of causality to fully understand it.

## Causality

The EMMO is not a spacetime-based but a **causality-based ontology**. The motivation is that if you want to develop an ontology for physics you have to seriously take into account relativity and quantum mechanics, and causality is a relation between events that is **invariant for special and general relativity** (we will take care later of quantum mechanics). So, every causal statement expressed by the EMMO is valid for every observer.

### Causal Reductionism

The first and foremost assumption of the EMMO is that **causality occurs at quantum parts level**. We can call this approach **causal reductionism**, since it is rooted on the fact that all physical phenomena may be explained as fundamental forces interactions between elementary particles, which is one of the major results of modern physics, and is formalised in the [Standard Model of Particle Physics](https://en.wikipedia.org/wiki/Standard_Model). 

<img src="images/Mereocausality/image-20251203135427052.png" alt="image-20251203135427052" width="30%" />

A causal relation between two quantums can be formalised using EMMO concepts as:

```turtle
:q1 a :Quantum .
:q2 a :Quantum .
:q1 :isCauseOf :q2 .
```

The relation `:isCauseOf` is the EMMO fundamental causal relation, the root of all more specialised causal relations of the entire framework. Since causal loops are not allowed by all standard physics models, the `:isCauseOf` relation is declared **irreflexive**, thus avoiding logical paradoxes and time arrow violations.  It follows that an entity cannot be the cause of itself.

For completeness, also the complement relation `:isNotCauseOf` is included in the relation hierarchy, together with the `:causal` relation that groups all relations between entities that are based on causal criteria. 

<img src="images/Mereocausality/image-20251203140032572.png" alt="image-20251203140032572" width="40%" />

In the EMMO the quantum parts play the role of elementary particles states, while causal relations are an expression of such interactions.

### Direct and Indirect Causality

The first important characterisation of causality relation is about the existence or not-existence of intermediate entities between the causing and the affected entities. 

We call **direct causality** a causality relation without intermediaries, while **indirect causality** is a causality relation with intermediaries. These relations are expressed in OWL as `:directlyCauses` and `:indirectlyCauses`, sub relations of the more general `:isCauseOf`.

<img src="images/Mereocausality/image-20251203141117149.png" alt="image-20251203141117149" width="40%;" />

`:indirectlyCauses` is **transitive**, while `:directlyCauses` is obviously not.

<img src="images/Mereocausality/image-20251203140622915.png" alt="image-20251203140622915" width="50%" />

### Causality of Fundamental Interactions

But how causality can be used to represent fundamental particle interactions? The idea is to use already well assessed and universally adopted representational schema provided by **Feynman diagrams**, a quite simple and powerful way to represent graphically fundamental interactions with a one-to-one correspondence with the mathematical quantum field theory.

For example, a simple electron-electron scattering phenomena can be represented as follows:

<img src="images/Mereocausality/image-20251128133630656.png" alt="image-20251128133630656" width="550" />

The interaction is represented causally by **connecting all particle before with all particles after the interactions with a causal relation**. This implies that all fundamental interactions are causally equivalent to a [complete bipartite graph](https://en.wikipedia.org/wiki/Complete_bipartite_graph). In turtle, a scattering interaction is represented as:  

```turtle
:q1 a :Quantum .
:q2 a :Quantum .
:q3 a :Quantum .
:q4 a :Quantum .
:q1 :isCauseOf :q3 , :q4 .
:q2 :isCauseOf :q3 , :q4 .
```

More generally, any interaction between fundamental particles may be represented graphically as N particles in a specific state entering and some other M particles exiting the interaction bubble.   

<img src="images/Mereocausality/image-20251128134019610.png" alt="image-20251128134019610" width="500" />

It is interesting to notice that a complete bipartite graph can always be [embedded](https://en.wikipedia.org/wiki/Dimension_(graph_theory)) in a **four-dimensional euclidean space**, regardless of N and M. This means that the EMMO causal representation of fundamental interaction give raise to a **directed acyclic graph of dimension four**, just like the dimension of spacetime in relativity theory!

A more compact and simplified representation of the complete bipartite graph interaction is also used, as follows:

<img src="images/Mereocausality/image-20251128225910127.png" alt="image-20251128225910127" width="350" />



### Macro-causality

Causal reductionism is a very radical position. It implies that **any true ontological statement about the world must be done at elementary particle level**, or in EMMO jargon, at quantum level. However, it is true that in our everyday life we deal not with elementary particles but with macroentities, made of a multitude of quanta. Also it of course impossible, both epistemologically and practically, to always represent things by declaring all their countless quantum parts.

So, while **atomism** and **causal reductionism** are the fundamental stances of the EMMO conceptualisation, they are intended to stay behind the scene. People should be able to declare, represent and work directly with **macro-entities**, benefiting from the consequences of these two stances without the need to declare explicitly everything that exists!

Extending causality to macro-entities requires the introduction of **macro-causality** relations, i.e., causality relations between two macro-entities that subsume some more fundamental quantum-level causal relations between their quantum constituents.

They are better understood if we try to **rebuild from bottom (quantum) to top the physical entities that are the subject of physical sciences**: elementary particles, physical interactions, decays, quantum fields, classical fields, bound states (e.g., atoms, molecules).

#### Elementary Particles

The first example of macro-entities are **elementary particles**. 

A scattering event between two electrons can be represented as detailed causal graph between quanta (electrons before and after interaction). However, it is also possible to identify the electron elementary particle as **two quanta in causal relation**. Or it is possible to coalesce the bi-directional causality relations into a single symmetric one, called contacts, that represents the virtual particle exchange, i.e., the force carriers, shown in the Feynman diagram. Finally, we can get rid of the quantum level, and the quantum level causality, and focus directly on macro-entities relations.   

<img src="images/Mereocausality/image-20251128233616402.png" alt="image-20251128233616402" style="zoom:80%;" /> Of course, choosing to represent electron particles interactions as in the rightmost case doesn't imply that quantum level is not present. Only that it has been chosen not to represent that level of detail. The contacts relation per se, **implies the existence of an underlying quantum level** that we choose here not to represent for simplicity, but whose existence and structure is implied by the theory.



### Emergence of Spatial-Like Relations

### Emergence of Temporal-Like Relations



### Causal Relations Hierarchy

![image-20251128233827112](images/Mereocausality/image-20251128233827112.png)

![image-20251128233841239](images/Mereocausality/image-20251128233841239.png)

## References
<a name="fn1"></a>[[1]](#_fn1) F.A. Zaccarini, C. Masolo, E. Ghedini, S. Borgo, From Causation (and Parthood) to Time: The Case of EMMO, *Frontiers in Artificial Intelligence and Applications* **377** (2023), p. 92-106, https://doi.org/10.3233/FAIA231120<br>
<a name="fn2"></a>[[2]](#_fn2) https://plato.stanford.edu/entries/mereology/

