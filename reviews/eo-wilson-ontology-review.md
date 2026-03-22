# Ontology Review: A Sociobiologist's Critique
## *In the Voice and Framework of Edward O. Wilson*

> *"The Achilles heel of the humanities is their failure to achieve consilience with
> the natural sciences."*
> — E.O. Wilson, *Consilience: The Unity of Knowledge* (1998)

> *"Human beings are not wicked by nature. We have genius for goodness as well as
> for evil. The two co-evolved, because each aided the survival of the group."*
> — E.O. Wilson, *The Social Conquest of Earth* (2012)

---

## Preface: Method

What follows is a Socratic review of the schema, conducted in the intellectual framework
of E.O. Wilson. The method: first, identify the minimum questions a rigorous biologist
would demand answered before trusting the schema's analytical outputs. Second, answer
those questions from Wilson's own published corpus — so that his scientific positions,
not speculation, drive the critique. Third, produce concrete recommendations.

The five questions posed are not editorial preferences. Each is tied to a specific node
type, edge type, or property that must change depending on the answer.

---

## Phase 1 — The Five Questions

**Q1. At what level of biological organisation does this graph intend to operate?**
*Decision this unlocks*: whether `social_structure` is free text or a typed vocabulary
grounded in sociobiological definitions of cooperative scale.

**Q2. What is the minimal unit of cultural transmission the graph represents?**
*Decision this unlocks*: whether `Technology` and `Idea` nodes need a granularity
field, and whether the schema should acknowledge it is operating at the culturgen-complex
level rather than the culturgen level.

**Q3. Where are the selection pressures that maintain or eliminate cultural traits?**
*Decision this unlocks*: whether `influenced` and `adopted` edges need a
`selection_level` property (individual | group | multilevel).

**Q4. What is the relationship between the biological substrate — epigenetic rules —
and the cultural outputs represented as `Idea` and `Technology` nodes?**
*Decision this unlocks*: whether `EpigeneticRule` is a node type, and whether a
`constrained_by` edge is necessary to prevent the graph from treating culture as
causally autonomous from biology.

**Q5. How does the ecological substrate connect to `Collective` nodes?**
*Decision this unlocks*: whether `Ecosystem` is a node type, whether
`EcologicalCollapseEvent` is a distinct subtype, and whether `ecological_dependency`
and `depleted` are edge types.

---

## Phase 2 — Answers From Wilson's Corpus

### A1. Level of Biological Organisation
*Primary sources: The Social Conquest of Earth (2012), Ch. 16–18;
Sociobiology: The New Synthesis (1975), Ch. 5*

Wilson's multilevel selection framework — his most contested and, he argued, most
necessary contribution — holds that natural selection operates simultaneously at
the individual and the group level. These two levels are in perpetual tension:
individual selection favours selfishness; group selection favours altruism within
the group paired with hostility toward other groups. Human civilisation is the
product of this tension, not its resolution.

The current schema operates entirely at the `Collective` level. It can describe
a civilisation's social structure, but it cannot model *why* that structure was
selected for. The `social_structure` free-text field — "band, chiefdom, state,
empire" — borrows from political science, not biology. Wilson's *Sociobiology*
defines social organisation by three axes: (a) degree of altruistic behaviour,
(b) presence of reproductive division of labour, (c) cooperative overlap of
generations. These are measurable, not taxonomic.

**Finding**: `social_structure` must become a typed enum derived from Wilson's
sociobiological scale. `Collective` nodes should carry a `selection_regime`
property indicating the dominant level of selection operating on the group.

### A2. Unit of Cultural Transmission
*Primary sources: Genes, Mind and Culture (Lumsden & Wilson, 1981), Ch. 1–3;
Promethean Fire (Lumsden & Wilson, 1983), Ch. 2*

Lumsden and Wilson coined the term **culturgen** to denote the minimal unit of
cultural heredity — "a node of semantic memory or a behavior pattern that can
be passed from one individual to another by social learning." The term predates
Dawkins' "meme" by a decade and is grounded in cognitive neuroscience rather
than metaphor.

The current schema's `Technology` and `Idea` nodes are operating at the level
of **culturgen complexes** — assemblages of thousands of individual culturgens.
"Writing" is not a single culturgen. It is a system comprising the culturgen of
a particular sign, the culturgen of its phonetic value, the culturgen of the
direction of script, the culturgen of the social role of the scribe, and so forth.

Wilson would not object to operating at this level of aggregation — indeed, the
graph would be unmanageable at the culturgen level. But the schema must
*acknowledge* the level it operates at. The failure to do so creates a category
error: the graph implies it is tracking units of cultural transmission when it is
actually tracking institutional complexes.

**Finding**: Add an `abstraction_level` field to `Technology` and `Idea` nodes with
values: `culturgen | culturgen_complex | institution | worldview`. Annotate in the
schema documentation that the graph operates primarily at the `culturgen_complex`
and `institution` levels. Add a `honest_signal` boolean field: Wilson (*On Human
Nature*, Ch. 5) distinguishes cultural traits that are honest signals of individual
fitness from **runaway traits** — patterns that spread virally through populations
despite imposing individual costs, maintained by group selection or social conformity.

### A3. Selection Pressures
*Primary sources: On Human Nature (1978), Ch. 1–2;
The Meaning of Human Existence (2014), Ch. 13*

"The question is not whether human social behaviour is genetically determined; it
is to what extent." — Wilson, *On Human Nature*.

The current edge types `influenced` and `adopted` carry a `mechanism` field
(trade | diffusion | conquest) but no selection-level annotation. This means the
graph cannot distinguish between two fundamentally different kinds of cultural
spread:

1. **Individual-level spread**: A technology or idea is adopted because it
   improves the fitness of the individual adopter. Example: iron tools, which
   made subsistence farming more productive for each individual farmer.

2. **Group-level spread**: A technology or idea spreads because it improves
   group survival even at individual cost. Example: military discipline, religious
   sacrifice, the Confucian examination system — each imposes costs on individuals
   while dramatically improving group coordination and therefore survival in
   competition with other groups.

Without this distinction, the graph treats the spread of the iron plough and the
spread of human sacrifice as analytically equivalent. Wilson would consider this
a fundamental error.

**Finding**: `influenced` and `adopted` edges require a `selection_level` property:
`individual | group | multilevel | unclear`.

### A4. The Biological Substrate — Epigenetic Rules
*Primary sources: Genes, Mind and Culture (Lumsden & Wilson, 1981), Ch. 2–4;
Consilience (1998), Ch. 6–7; On Human Nature (1978), Ch. 3–5*

This is Wilson's sharpest and most enduring critique of purely cultural history —
and it applies directly to this schema.

Wilson and Lumsden proposed that the mind is not a blank slate on which culture
writes freely. It is a biological organ shaped by millions of years of selection,
equipped with **epigenetic rules**: genetically encoded biases that channel
cultural learning in particular directions. These rules operate at two levels:

**Primary epigenetic rules** filter raw sensory data before it reaches
consciousness. Example: human colour vision is trichromatic; this constrains
colour-naming systems in *all* human languages to cluster around similar
focal colours regardless of cultural history. The Sapir-Whorf hypothesis
(that language determines thought) founders on this: biology sets the prior.

**Secondary epigenetic rules** bias cognitive and behavioural choices. Examples
from Wilson's catalogue:
- The **incest avoidance rule**: cross-culturally universal, activated by early
  childhood co-residence (the Westermarck effect), with a deep kin-selection
  rationale. Every culture has incest taboos, but the taboos are not the cause
  of the avoidance — they codify the biological rule.
- **In-group/out-group discrimination**: the tendency to favour known group
  members and distrust strangers is universal, adaptive in small-band contexts,
  and catastrophic at civilisational scale (Wilson, *The Social Conquest of
  Earth*, Ch. 12: "The great challenge of the twenty-first century is to
  vitalise a universal brotherhood while retaining the commitment to the
  family and the tribe.")
- **Dominance hierarchy acceptance**: humans have a deep appetite for
  hierarchical social organisation, grounded in primate social evolution.
  Confucianism did not *invent* hierarchy — it *encoded* an epigenetic rule
  into institutional form.

The current schema has no node type or edge type to represent any of this.
Every `Idea` node floats in cultural space as if it had no biological substrate.
This is precisely the humanities error Wilson spent his career opposing.

**Finding (critical)**: Add `EpigeneticRule` as a node type. Add `constrained_by`
as an edge type from `Idea` and `Technology` to `EpigeneticRule`. The Confucianism
node, the religious nodes to be created, and the legal/governance nodes all require
`constrained_by` edges to the relevant secondary epigenetic rules.

### A5. The Ecological Substrate
*Primary sources: The Diversity of Life (1992); The Future of Life (2002);
Half-Earth: Our Planet's Fight for Life (2016)*

"Destroying a tropical forest for profit is like burning a Renaissance painting
to cook a meal." — Wilson, *The Diversity of Life*.

Wilson devoted the second half of his career to making this argument quantitatively
inescapable: civilisations are not independent of their ecological matrices. They
are embedded in them, dependent on them, and historically have destroyed them —
which is a principal cause of their collapse.

The schema has `primary_subsistence` as a free-text field on `Collective` nodes.
It has `collapse_type` as a string on `CollapseEvent`. Neither is adequate.

Consider the cases the schema already contains:
- **Indus Valley collapse** (~1900 BCE): now attributed primarily to the weakening
  of the South Asian monsoon system and associated drought (Giosan et al., 2012).
  The current schema types this as a generic `CollapseEvent`. Wilson would
  type it as `EcologicalCollapseEvent` with `mechanism: drought`.
- **Maya collapse** (800–900 CE): driven by a combination of prolonged drought,
  deforestation for agriculture and lime production (for monumental architecture),
  and soil exhaustion. The current schema has no way to represent that the Maya
  partially *caused* their own collapse through ecological depletion.
- **Mesopotamia**: Wilson would note that the salinization of irrigated soils — a
  slow ecological catastrophe unfolding over centuries — is one of the most
  important and least-modelled forces in ancient Near Eastern history. It is
  invisible in the current schema.

**Finding**: Add `Ecosystem` node type. Add `EcologicalCollapseEvent` as a
`CollapseEvent` subtype. Add `ecological_dependency` and `depleted` edge types.

---

## Phase 3 — Full Recommendations

### Why this framing is correct

The Harari framing this graph already employs — civilisations as shared fictions —
is necessary but insufficient. Harari's *Sapiens* is a masterwork of narrative history,
but Wilson (*The Meaning of Human Existence*, Ch. 2) would note that it treats inter-
subjective reality as *sui generis* rather than as an emergent property of biological
evolution. The missing layer is exactly what Wilson and Lumsden formalised: the
epigenetic rules that constrain which fictions humans can *believe*, and the ecological
matrices that constrain which fictions they can *afford*.

Without these two layers, the graph is a history of what humans did. With them, it
becomes a history of what humans were *capable* of doing given their biology and
their ecology — which is a very different and more powerful analysis.

### Alternative framing that would change the recommendations

If the graph is intended primarily as a **narrative retrieval system** (an LLM-readable
map of historical events for storytelling purposes), then the biological and ecological
substrate layers add complexity without proportionate value. In that case, Wilson's
critique is valid but the *priority* of fixes shifts: the Harari-style prose descriptions
become the primary deliverable, and the schema is just scaffolding.

The current design signals that it wants to be *analytically* rigorous (typed nodes,
provenance, confidence levels, DOI citations). If that is the genuine goal, Wilson's
additions are not optional.

---

## Summary of Schema Changes Required

### New Node Types (add to `schema/ontology.yaml`)

| Type | Supertype | Key Properties |
|---|---|---|
| `EpigeneticRule` | `Entity` | `rule_type` (primary/secondary), `biological_basis`, `cultural_expressions` |
| `Ecosystem` | `Entity` | `biome`, `carrying_capacity_estimate`, `keystone_species` |
| `EcologicalCollapseEvent` | `CollapseEvent` | `mechanism`, `ecosystem_affected` |

### New Edge Types (add to `schema/ontology.yaml`)

| Edge | Domain → Range | Purpose |
|---|---|---|
| `constrained_by` | Idea/Technology → EpigeneticRule | Grounds cultural evolution in biology |
| `ecological_dependency` | Collective → Ecosystem | Models civilisational substrate |
| `depleted` | Collective → Ecosystem | Models anthropogenic ecological damage |
| `convergent_with` | Entity → Entity | Marks parallel independent development |

### Property Additions

| Node Type | New Property | Values |
|---|---|---|
| `Collective` | `selection_regime` | `individual-dominant \| group-dominant \| multilevel` |
| `Collective` | `social_structure_type` | `band \| tribe \| chiefdom \| state \| empire` |
| `Idea`, `Technology` | `abstraction_level` | `culturgen \| culturgen_complex \| institution \| worldview` |
| `Idea`, `Technology` | `honest_signal` | `true \| false \| null` |
| `Event` (influenced/adopted edges) | `selection_level` | `individual \| group \| multilevel \| unclear` |
| `RevolutionEvent` | `transition_type` | `phase_transition \| gradual_diffusion \| convergent_emergence` |
| `RevolutionEvent` | `selection_driver` | `ecological \| cognitive \| demographic \| technological` |

### Terminology Correction

The hierarchy should be called a **typological ontology**, not a "clade tree." A clade
requires monophyletic descent from a common ancestor. Maya and Mesopotamian civilisations
are not a clade — they are instances of **convergent cultural evolution**. The schema should
use the correct term and add `convergent_with` edges where appropriate.

### Bibliography Additions Required

- Wilson, *On Human Nature* (1978) — biological basis of culture
- Lumsden & Wilson, *Genes, Mind and Culture* (1981) — culturgen framework
- Lumsden & Wilson, *Promethean Fire* (1983) — accessible gene-culture coevolution
- Wilson, *Consilience* (1998) — epistemological foundation for this project
- Wilson, *The Social Conquest of Earth* (2012) — multilevel selection, most relevant

---

*Review conducted March 2026. Schema version 0.1.0.*
