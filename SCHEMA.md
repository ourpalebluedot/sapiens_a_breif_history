# Sapiens Knowledge Graph — Schema Reference

> *"History began when humans invented gods, and will end when humans become gods."*
> — Yuval Noah Harari, *Sapiens*

> *"The key to the social insects' success is their ability to divide labour without losing the ability to cooperate."*
> — E.O. Wilson, *The Social Conquest of Earth*

This knowledge graph maps the cultural evolution of human civilisations from the emergence of *Homo sapiens* (~300,000 BCE) to the present. The intellectual framing draws on Harari's narrative macro-history (civilisations as shared fictions) and Wilson's sociobiological substrate (culture as an extension of evolved social behaviour).

---

## Directory Structure

```
sapiens_a_breif_history/
│
├── schema/
│   ├── ontology.yaml        # TYPE HIERARCHY — the "clade tree" of all node types
│   └── context.jsonld       # JSON-LD @context — maps property names to URIs
│
├── graph/
│   ├── civilizations/       # Civilization and Culture nodes
│   ├── events/              # Event nodes (migrations, revolutions, collapses, etc.)
│   ├── migrations/          # MigrationEvent nodes (large population movements)
│   ├── technologies/        # Technology nodes
│   ├── ideas/               # Idea nodes (religions, philosophies, legal systems)
│   └── people/              # Person nodes (historically significant individuals)
│
├── geo/
│   └── regions.geojson      # Bounding polygons for major geographic regions
│
├── sources/
│   └── bibliography.yaml    # Canonical source registry (books, articles, Wikidata)
│
└── scripts/
    └── (data ingestion scripts go here)
```

---

## Node Format (JSON-LD)

Every node is a `.jsonld` file containing a `@graph` array. The `@context` references `../../schema/context.jsonld` (adjust path depth as needed).

### Minimal valid node

```json
{
  "@context": "../../schema/context.jsonld",
  "@graph": [
    {
      "id": "kg:my-entity-id",
      "type": "Civilization",
      "name": "My Civilization",
      "description": "Harari-style prose summary goes here.",
      "confidence": "medium",
      "sources": ["src:some-source-id"]
    }
  ]
}
```

### Date encoding

All dates are integers. **Negative = BCE, Positive = CE.**

```json
"date": { "point": -3400 }               // a single point in time
"date": { "start": -3400, "end": -2900 } // a date range
"temporal_range": { "start": -3000, "end": 476 }
```

### Coordinate encoding

```json
"geo_point": { "lat": 32.5, "lng": 44.4 }  // centroid point
"geo_region": "kg:west-asia"                // reference to regions.geojson
```

For migration routes, use GeoJSON LineString:

```json
"route_geo": {
  "type": "LineString",
  "coordinates": [[41.0, 11.5], [45.0, 15.0], [55.0, 23.0]]
}
```

---

## Node Type Hierarchy (the "Clade Tree")

The full ontology lives in `schema/ontology.yaml`. Summary:

```
Entity
├── Place
│   ├── Site          (archaeological / historical site)
│   └── Region        (broad geographic region)
├── Collective
│   ├── Civilization  (large-scale complex society)
│   ├── Culture       (distinct cultural group, sub-state)
│   └── Band          (mobile foraging group)
├── Event
│   ├── MigrationEvent
│   ├── ContactEvent  (first contact between cultures)
│   ├── FoundingEvent
│   ├── CollapseEvent
│   └── RevolutionEvent  (Cognitive, Agricultural, Scientific, etc.)
├── Technology
├── Idea              (religion, philosophy, legal system, ideology)
└── Person
```

A node's `type` must match one of these leaf or branch types.

---

## Edge Format

Edges are embedded inside the node they originate from, in an `"edges"` array:

```json
"edges": [
  {
    "edge_type": "influenced",
    "source_node": "kg:mesopotamian-civilization",
    "target_node": "kg:ancient-egypt",
    "mechanism": "trade | diffusion",
    "sources": ["src:some-book"]
  }
]
```

### Edge type vocabulary

| Edge type | Meaning |
|---|---|
| `preceded_by` | Temporal sequence |
| `gave_rise_to` | Cultural/evolutionary descent |
| `caused` | Causal link between events |
| `located_at` | Primary geographic location |
| `originated_from` | Place of emergence |
| `influenced` | Cultural/technological/intellectual influence |
| `adopted` | A collective adopted a technology or idea |
| `traded_with` | Trade relationship |
| `conquered` | Military conquest |
| `member_of` | Person was member/leader of collective |
| `subgroup_of` | Culture is subgroup of larger civilization |

---

## Provenance & Confidence

Every node and edge should carry:

```yaml
sources: ["src:some-source-id"]  # IDs from bibliography.yaml
confidence: high | medium | low | speculative
```

**Confidence levels:**

| Level | Meaning |
|---|---|
| `high` | Peer-reviewed archaeology or primary sources |
| `medium` | Consensus secondary sources (Wikidata, textbooks) |
| `low` | Reconstructed or single-source |
| `speculative` | Hypothesised — useful for deep prehistory |

---

## Adding a New Source

Before referencing a source in a node file, add it to `sources/bibliography.yaml`:

```yaml
- id: src:your-source-id
  type: book | journal_article | wikidata | website
  title: "Full Title"
  author: "Author Name"
  year: 2024
  doi: "10.xxxx/xxxx"          # if available
  url: "https://..."           # if available
  wikidata_id: "Q12345"        # if wikidata type
```

---

## Adding a New Node (Checklist)

1. Choose the correct `type` from the hierarchy in `ontology.yaml`
2. Place the file in the matching subdirectory under `graph/`
3. Use the naming convention: `kebab-case-id.jsonld`
4. Register all sources in `bibliography.yaml` first
5. Include a `description` field with Harari-style prose
6. Include `geo_point` or `geo_region` wherever applicable
7. Include a `confidence` field
8. Add edges to related nodes

---

## Deep Research Prompt Template

When running a research session to populate new nodes, use this prompt structure:

```
You are populating a JSON-LD knowledge graph about human civilisational history.
The schema is defined in schema/ontology.yaml and schema/context.jsonld.

Target: [CIVILIZATION / EVENT / TECHNOLOGY NAME]
Type: [node type from ontology]
Region: [geographic region]
Time period: [approximate date range]

Please produce a valid .jsonld file following the schema, including:
- A Harari-style prose description (~200 words) in the "description" field
- Accurate geo_point coordinates (lat/lng)
- geo_region referencing the nearest region ID from geo/regions.geojson
- temporal_range or date with BCE dates as negative integers
- At least 2 sources from bibliography.yaml or new sources to add there
- confidence level
- edges to any already-existing nodes in the graph

Existing node IDs you may reference:
[list relevant kg: IDs]
```

---

## Planned Coverage

### Deep Prehistory (300,000 – 10,000 BCE)
- [ ] *Homo sapiens* emergence — Jebel Irhoud, Morocco
- [ ] Blombos Cave symbolic behaviour — South Africa
- [ ] Toba supervolcano event
- [ ] Out of Africa migration
- [ ] Migration to South Asia
- [ ] Migration to Australia (~65,000 BCE — earliest confirmed)
- [ ] Neanderthal contact and interbreeding
- [ ] Migration to Europe
- [ ] Migration to East Asia
- [ ] Peopling of the Americas (Beringia)

### Agricultural Revolution (10,000 – 3,000 BCE)
- [ ] Fertile Crescent / Natufian culture
- [ ] Pre-Pottery Neolithic A & B
- [ ] Agricultural origins in China (rice / millet)
- [ ] Agricultural origins in Mesoamerica (maize)
- [ ] Agricultural origins in New Guinea (taro)
- [ ] Agricultural origins in Sub-Saharan Africa (sorghum)
- [ ] Göbekli Tepe (symbolic monument predating agriculture)

### First Civilisations (3,500 – 500 BCE)
- [x] Mesopotamia
- [x] Ancient Egypt
- [x] Indus Valley
- [ ] Yellow River (Xia / Shang dynasty)
- [ ] Olmec
- [ ] Caral (Norte Chico) — oldest civilization in the Americas
- [ ] Minoan civilisation
- [ ] Phoenicians
- [ ] Nubian / Kushite kingdoms

### Axial Age (800 – 200 BCE)
- [ ] Ancient Greece
- [ ] Persian Empire
- [ ] Maurya Empire (India)
- [ ] Zhou Dynasty / Warring States (Confucius, Laozi, Mencius)
- [ ] Hebrew monotheism
- [ ] Buddhism emergence

### Classical Empires (500 BCE – 500 CE)
- [ ] Roman Empire
- [x] Han Dynasty
- [ ] Gupta Empire (India's golden age)
- [ ] Axum (Ethiopia)
- [ ] Parthian / Sassanid Empires
- [x] Maya (Classic Period)

### Post-Classical & Medieval (500 – 1500 CE)
- [ ] Islamic Caliphates
- [ ] Tang / Song Dynasty
- [ ] Byzantine Empire
- [ ] Mongol Empire
- [ ] Mali / Songhai (West Africa)
- [ ] Great Zimbabwe
- [ ] Aztec Empire
- [ ] Inca Empire
- [ ] Khmer Empire
- [ ] Viking expansion

### Early Modern & Convergence (1500 – 1800 CE)
- [ ] Columbian Exchange (ContactEvent)
- [ ] Atlantic slave trade
- [ ] Ottoman Empire
- [ ] Mughal Empire
- [ ] Ming / Qing Dynasty
- [ ] Scientific Revolution (Europe)

### Modern (1800 – present)
- [ ] Industrial Revolution
- [ ] Colonial era and decolonisation
- [ ] World Wars as ContactEvent / CollapseEvent
- [ ] Digital / Information Revolution
