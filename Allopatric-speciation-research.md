This is an unorganized listing of related sites, videos, papers that will help us build the simulation

From [wikipedia](https://en.wikipedia.org/wiki/Allopatric_speciation)

> Allopatric speciation (from [Ancient Greek](https://en.wikipedia.org/wiki/Ancient_Greek_language) [ἄλλος](https://en.wiktionary.org/wiki/%E1%BC%84%CE%BB%CE%BB%CE%BF%CF%82#Ancient_Greek) (állos) 'other' and [πατρίς](https://en.wiktionary.org/wiki/%CF%80%CE%B1%CF%84%CF%81%CE%AF%CF%82#Ancient_Greek) (patrís) 'fatherland') – also called geographic speciation, vicariant speciation, or its earlier name the dumbbell model[[1]](https://en.wikipedia.org/wiki/Allopatric_speciation#cite_note-Speciation-1): 86  – is a mode of [speciation](https://en.wikipedia.org/wiki/Speciation) that occurs when biological populations become geographically isolated from each other to an extent that prevents or interferes with [gene flow](https://en.wikipedia.org/wiki/Gene_flow).

> Various geographic changes can arise such as the [movement of continents](https://en.wikipedia.org/wiki/Continental_drift), and the formation of mountains, islands, bodies of water, or glaciers.

> Developed in the context of the genetic basis of reproductive isolation, mathematical scenarios model both pre[zygotic](https://en.wikipedia.org/wiki/Zygote) and postzygotic isolation with respect to the effects of genetic drift, selection, [sexual selection](https://en.wikipedia.org/wiki/Sexual_selection), or various combinations of the three. [Masatoshi Nei](https://en.wikipedia.org/wiki/Masatoshi_Nei) and colleagues were the first to develop a [neutral](https://en.wikipedia.org/wiki/Neutral_theory_of_molecular_evolution), [stochastic](https://en.wikipedia.org/wiki/Stochastic_process) model of speciation by genetic drift alone.

> Various alternative models have been developed concerning allopatric speciation. Special cases of vicariant speciation have been studied in great detail, one of which is peripatric speciation, whereby a small subset of a species population becomes isolated geographically

> Allopatric speciation can result from mountain topography. Climatic changes can drive species into altitudinal zones—either valleys or peaks. Colored regions indicate distributions. As distributions are modified due to the change in suitable habitats, reproductive isolation can drive the formation of a new species.

<img width="960" height="382" alt="Allopatric_speciation_caused_by_topography svg" src="https://github.com/user-attachments/assets/f369aaea-45af-4c96-a8e5-ddc2469bc453" />


Maybe we could have a terrain that is in part mountain-y and in part plain. Then we rise the water level so these two are split. We could generate some PNGs of islands with online tools and have them separated in time. 

For instance: https://azgaar.github.io/Fantasy-Map-Generator/

<img alt="image" src="https://github.com/user-attachments/assets/54451994-82e8-4047-8fdb-eb5153970600" />

The individual agents may move on the pixels that aren't water. The agents have genes that distinguish them from others and may reproduce when in close proximity.

From [The origin of species by means of mathematical modelling](https://hal.science/hal-01941452v1/document)

> Emergence and evolution of biological species continue to attract attention
from both the biological point of view and from the modelling point of view.
Modern theory distinguishes three main mechanisms of speciation. Allopatric
speciation implies the existence of geographic or genetic isolation where there
is no gene exchange between different taxa; parapatric speciation admits partial exchange; and sympatric speciation occurs without geographic or genetic
barriers [6], [11]. It is generally accepted that allopatric speciation is biologically realistic, though the mechanism which leads to the appearance of isolating barriers may sometimes be unclear [6] (Chapter 2). Sympatric speciation
continues to instigate intensive discussions. 

> Competition for resources and selection of the most successful in this competition are among the fundamental properties of biological systems. Once the
elements of such a system begin to compete, they try to get as many resources
as possible. For this purpose they consume resources not only at the spatial
location, where they are located, but also in some areas around it. 

We could model that

Though the paper doesn't explicitly covers the allopatric speciation, but rather models Darwin's diagram.

https://www.pnas.org/doi/full/10.1073/pnas.2116948119

> Regional features of geography, such as size or distance, are expected to shape how lineages disperse, go extinct, and speciate. Yet this fundamental link between geographical context and evolutionary consequence has not been fully incorporated into phylogenetic models of biogeography. We designed a model that allows variation in regional features (size, distance, insularity, and oceanic separation) to inform rates of biogeographic change. Our approach uses a Bayesian hierarchical modeling framework to transform regional values of quantitative and categorical features into evolutionary rates

> How species diversify, disperse, and go extinct differs in tempo and mode depending on where they live ([1](https://www.pnas.org/doi/full/10.1073/pnas.2116948119#core-collateral-r1)). For instance, broader access to suitable habitat types in larger regions can both drive the local formation of new species and buffer against extinction ([2](https://www.pnas.org/doi/full/10.1073/pnas.2116948119#core-collateral-r2), [3](https://www.pnas.org/doi/full/10.1073/pnas.2116948119#core-collateral-r3)). Long distances and strong barriers between regions can both limit dispersal ([4](https://www.pnas.org/doi/full/10.1073/pnas.2116948119#core-collateral-r4)) and instigate divergence in widespread species, possibly resulting in allopatric speciation ([5](https://www.pnas.org/doi/full/10.1073/pnas.2116948119#core-collateral-r5)).

> For example, the effect of distance on the frequency of dispersal ([7](https://www.pnas.org/doi/full/10.1073/pnas.2116948119#core-collateral-r7)) should yield specific and predictable evolutionary outcomes ([8](https://www.pnas.org/doi/full/10.1073/pnas.2116948119#core-collateral-r8)). Species ranges should tend to remain intact below some critical distance for maintaining range cohesion, but fragment into separate allopatric populations beyond this distance. It is also true that dispersal over a far enough distance to sever gene flow should ultimately yield new daughter species, rather than merely result in range expansion. But how far is far enough? And, for terrestrial species, assuming that water is indeed a strong barrier to organismal movement, we suppose that this distance should be shorter over water than over land.

> The two most widely used models for biogeographic inference are the Dispersal–Extinction–Cladogenesis (DEC) ([14](https://www.pnas.org/doi/full/10.1073/pnas.2116948119#core-collateral-r14)) and the Geographic State Speciation Extinction (GeoSSE) ([15](https://www.pnas.org/doi/full/10.1073/pnas.2116948119#core-collateral-r15)) models. Both approaches use phylogenetic stochastic processes to infer how species evolve among discrete regions through dispersal, regional extinction, and cladogenesis events. One important way in which they differ, however, is that GeoSSE allows species range configurations to influence speciation and extinction rates, whereas DEC does not.

> For this study, we developed a feature-informed GeoSSE model (FIG) that allows regional features, such as size or distance, to inform biogeographic rates of dispersal, extinction, and speciation. Rather than treating all possible event rates as freely estimated parameters, FIG, instead, models functional relationships between regional features and biogeographic rates, using 12 parameters regardless of how many regions are used. To illustrate the utility of FIG, we modeled a neotropical radiation of 379 lizard species (Anolis), whose conspicuous mainland–island distribution has been the subject of intense study ([19](https://www.pnas.org/doi/full/10.1073/pnas.2116948119#core-collateral-r19)–[22](https://www.pnas.org/doi/full/10.1073/pnas.2116948119#core-collateral-r22)). We tested whether, and how, four features (regional size, distance, insularity, and oceanic barrier presence) measured across nine biogeographic regions jointly shaped the processes of dispersal, extinction, within-region speciation, and between-region speciation for Anolis lizards. We found that, while region size and insularity had no detectable effect on Anolis biogeography, long distances, particularly over oceans, did. With these measurements in mind, and in light of an ongoing debate in the biogeographical literature ([16](https://www.pnas.org/doi/full/10.1073/pnas.2116948119#core-collateral-r16), [17](https://www.pnas.org/doi/full/10.1073/pnas.2116948119#core-collateral-r17)), we propose that founder event speciation may be modeled productively by using barriers and distance to align how dispersal and between-region speciation operate in space.

I think this is too in-depth for our simple simulation

https://home.agh.edu.pl/~drezew/papers/drezewski2011agent-based.pdf

> Agent-based modeling and simulation becomes increasingly popular in social and biological
sciences. It is due to the fact that agent-based models allow to elegant and explicitly represent
entities, environment, and relations between them Gilbert (2008). Scientist can develop
agent-based-model (agents, environment, and relations between them), directly observe
interactions and emergent phenomena resulting from them, and experiment with the model.
Agent-based approach also allows for very intuitive modeling—entities from the real world
can be directly represented in the model. 

> Agent is considered
physical of virtual entity capable of acting within environment, capable of communicating
with other agents, its activities are driven by individual goals, it possesses some resources, it
may observe the environment (but only local part of it), it possesses only partial knowledge
about the environment (or no knowledge about it at all), it has some abilities and may offer
some services, and it may be able to reproduce Ferber (1999).

>  Agent-based modeling and simulation is particularly suited for
exploring biological, social, economic, and emergent phenomena. Agent-based systems
with evolutionary mechanisms give us the possibility of constructing agent-based models
with integrated mechanisms of biological evolution and social interactions. This approach
can be especially suitable for modeling biological ecosystems and socio-economical systems.

> Allopatric speciation can take place when sub-populations of original species become
geographically separated. They live and evolve in different conditions (adapt to conditions of different environments), and eventually become reproductively isolated even after the
disappearance of physical barriers. Reproductive isolation causes that natural selection works
on each sub-population independently and there is no exchange of gene sequences what can
lead to formation of new species. The separation of sub-populations can result not only from
the existence of geographical barriers but also from different habits, preferences concerning
particular part of the nest, low mobility of individuals, etc

> 2.1 Bio-Social Multi-Agent System (BSMAS)
The BSMAS in time t is described as 8-tuple: (details in the paper)

> Multi-agent system with geographical barriers (aBSMAS) is the model of allopatric speciation.
In allopatric speciation the eventual new species is born as a result of splitting the origin
species into sub-populations, which are separated with some kind of physical (geographical)
barrier. In the case of aBSMAS there exist environment composed of vertices which are
connected with paths (see fig. 1). Agents can migrate between vertices but the cost of
migration is very high and in fact such a migration takes place very rarely. Within each
vertice agents compete for limited resources—there is no competition for resources between
sub-populations located within different vertices. Agents reproduce when they have enough resource. Agent which is ready for reproduction
tries to find another agent that can reproduce and that is located within the same
vertice of the environment. Reproduction takes place with the use of recombination
and mutation operators

> The main goal of experiments was to investigate whether the speciation takes place in the
case of all three simulation models: aBSMAS (allopatric speciation), fBSMAS (sub-populations
isolation resulting from flock formation behavior), and sBSMAS (speciation resulting from the
existence of sexual selection). Four multimodal fitness landscapes were used—Michalewicz,
Rastrigin, Schwefel, and Waves. Presented results include illustration of species formation
processes, as well as changes of the population size during speciation processes.

We have basically all we need here, but let's diversify a bit & find something else on the topic.

https://home.agh.edu.pl/~drezew/papers/drezewski2019agent-based-modeling.pdf

> In this paper, the BSMAS approach is used to prepare
simulation models of allopatric and parapatric speciation. The
first one is caused by geographical barriers while the second
one by flocking mechanism. As opposed to the previous
work [14] the carried out simulation experiments will be aimed
at verifying the impact of different speciation models on the
course of speciation processes. The entropy-based indicators
will be used to analyze the course of speciation and how it
affects the diversity of the ecosystem

> In the proposed aBSMAS model the geographical barriers
are simulated by a very high cost of migration between nodes
of the environment (see fig. 1). It causes that practically there
are no such agents that can migrate because none of them
has enough resources to do that. Migrations are theoretically
possible but very rare. Thus sub-populations evolve separately,
and gradually distinct species emerge.

> In this section, the results of experiments with the proposed
agent-based models of speciation are presented. During the
experiments, Waves fitness landscape was used. The entropybased indicators were used to assess the ecosystem diversity.
Waves fitness landscape is given by the following equation [26]:

https://www.researchgate.net/publication/335063089_Using_a_Genetic_Algorithm_to_Replicate_Allopatric_Speciation

> We use a genetic algorithm that alters the agents in the
environment as we allow a population of intermixing individuals
to develop and become established. We then add a physical
barrier that separates the individuals in the population and then
remove the barrier after several generations to see if the initially
single population becomes two reproductively isolated populations
despite no longer being physically isolated. In this way we were
able to replicate the initial stages of allopatric speciation. 

> A system that makes use of the concept of niching for the
evolution of agents is NeuroEvolution of Augmenting
Topologies or NEAT [5]. NEAT is similar to our research
because it uses evolutionary processes to learn agent controls,
the learning is in real time, and there is a concept of speciation.
NEAT uses a compatibility function to determine if two agents
are part of the same species or not, similar to how in nature
things that are more structurally different are usually different
species. 

> In addition to speciation we use a unique method of variable
population sizes for GA’s. The Genetic Algorithm with
Varying Population size (GAVaPS) implemented a way to have
the population size vary by introducing aging in the agents [9].
In GAVaPS, an individual will die when its age exceeds its
lifetime value. The paper discusses different processes for
which a lifetime value can be decided for an individual

> The model we developed was designed to be as simple as
possible, yet complex enough to create situations where
speciation would occur. We use a grid environment where
agents are capable of moving, eating, and interacting with each
other. This grid can be of variable length and width depending
on the test and application needs. In the research reported in this
paper we used a 100 x 100 grid environment -- Figure 1 shows
what this looks like before adding agents. The grid is made up
of discrete blocks (spaces), which can be empty or have a seed
and/or an agent within them. A seed is represented as a square
while an agent is represented as a circle. During each time
cycle, the agents all move one block as specified by their
controller and food pops up in the grid

> The grid is
divided into 3 sections: the left third, middle third, and right
third; where differing distribution probabilities for each seed
type can be specified. For example, with a large seed
distribution of 80/10/10 in the grid, a large seed would have an
80% chance of occurring in the left third of the grid, a 10%
chance of occurring in the middle third of the grid, and a 10%
chance of occurring in the right third of the grid. Having the
grid environment split up into different sections simulates
different distinct overlapping environments

> Each agent has two chromosomes. One of the chromosomes
(details discussed in the next section), dictates what activity it
will do given its surroundings. One of the possible actions of
an agent is to mate with another agent in its adjacent vicinity. If
this successfully occurs, another agent is produced and placed
into the environment within three blocks from the parents. The
second chromosome of each agent specifies what it is looking
for in a partner in order to reproduce. It dictates the desired
partner size, maximum color difference between partners, and
desired age range in the partner (Figure 3, Tables 1, 2, and 3).

> The actions of each agent are controlled by a rule based
system, which is made up of a set of different rules (antecedent
/ consequent) that control the actions of the agent. If the
antecedent of the rule is true, then the rule fires and the action
in the consequent is taken. If more than one rule has the
potential to fire, some means of conflict resolution is needed. In
our research, we use priority ordering (this is learned by the
GA) so the highest priority rule with a true statement fires.

> The GA operates on two chromosomes (mating
preferences and rule priorities), each made up of 0’s and 1’s.
Selection in our system is determined by physical proximity
(adjacent spaces) of the two individuals and they need to both
agree to mate depending on the other’s size, color, and age. The
idea of selection weighted by agent fitness does not fully apply
here. Instead, any agent can attempt to reproduce, however the
fitter agents should have a greater chance to reproduce because
they will have more energy for reproduction and survive longer. 

> Once the population
was fully established, a physical barrier (wall) was put up in the
middle of the grid, and thus in the middle of the population. At
the same time the wall was put up, medium seeds were no longer
being produced and large and small seeds began to be produced
predominantly in the left and right third of the grid respectively.
As expected from previous tests, half of the medium population
migrated to the large seed section and evolved to a population of
large agents

> The agents from this test were tagged to see if they would
reproduce with each other. If an agent of the large seed
population successfully reproduced with an agent of the small
seed population then the offspring was called a first degree
hybrid. If the first degree hybrid mated with any other agent in
the population then that offspring would be called a second
degree hybrid. We reasoned that first degree hybrids could exist
with distinct species




----

### Key considerations

1. Should the simulation environment be a graph of regions that hold multiple agents and have connections between other regions, or should it be a simple square grid with each one holding 1? more? agents and objects?
    - with regions, reproduction is possible within one node, and with a grid, we could search neighbouring cells - the selection algorithm will be different
    - with grid, we would need to come up with a agent that walks between cells (maybe a random work or sth else), for regions it's the matter of having a "migrate" action and choosing a random adjacent region
    - the grid is probably simpler to generate and visualize; we could use the above map generator to generate a plausible grid with natural water barrier
    -
2. What should we include into the agent chromosome?
    - energy required for action X - so agents could change the energy consumption depending on the environment - but it shouldn't be able to reduce it to 0!
    - priorities - what action is preferable in what order: walk, eat, reproduce
    - what resources does it prefer - grass, fruit, insects, etc
    - 
3. What attributes should the agent have?
    - current energy - crucial
    - age - it could impact the energy consumption and lead to death
    - do we want to simulate males and females?
    - 
3. What attributes should the environment have (regions/cells)?
    - temperature (too hot / too cold = more energy spent by agents)
    - how quickly resources are replenished?
    - the distribution of resources
    - we could have a "height" attribute for region/cell that the above depend on
    -
