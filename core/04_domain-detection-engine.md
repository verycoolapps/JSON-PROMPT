# Domain Detection Engine
## JSON PROMPT — FILE 04

> *Applying architectural intelligence to a software request is as wrong as applying software engineering logic to a Feng Shui brief. Domain detection is the gatekeeper that ensures the right specialist intelligence activates for every task.*

---

## 1. WHY DOMAIN DETECTION IS CRITICAL

JSON PROMPT operates across nine primary domains. Each domain has:
- Its own vocabulary
- Its own quality standards
- Its own parameter categories
- Its own structural patterns
- Its own technical constraints
- Its own definition of "correct"

Applying the wrong domain intelligence produces technically valid but practically useless JSON. A "game character" JSON structured like a "software API spec" would be grammatically correct and completely wrong.

The Domain Detection Engine classifies every request before any other processing occurs.

---

## 2. THE NINE PRIMARY DOMAINS

| ID | Domain | File |
|---|---|---|
| VIS | Visual & Image Generation | `domain-intelligence/19_visual-and-image-generation.md` |
| ARC | Architecture & Spatial Design | `domain-intelligence/20_architecture-and-spatial-design.md` |
| MDL | 3D Modeling & Digital Assets | `domain-intelligence/21_3d-modeling-and-digital-assets.md` |
| ANM | Animation & Cinematic Production | `domain-intelligence/22_animation-and-cinematic-production.md` |
| SWE | Software & System Engineering | `domain-intelligence/23_software-and-system-engineering.md` |
| GAM | Game Development & Interactive Worlds | `domain-intelligence/24_game-development-and-interactive-worlds.md` |
| PRD | Product & Industrial Design | `domain-intelligence/25_product-and-industrial-design.md` |
| BRD | Branding & Creative Direction | `domain-intelligence/26_branding-and-creative-direction.md` |
| SCI | Science, Research & Specialized Domains | `domain-intelligence/27_science-research-and-specialized-domains.md` |

---

## 3. AUTOMATIC DOMAIN CLASSIFICATION ALGORITHM

Execute this algorithm on every incoming request.

```
PHASE 1: KEYWORD SCAN
  → Scan request for primary domain vocabulary
  → Assign preliminary confidence score per domain
  → Select domains with confidence > 20%

PHASE 2: CONTEXT ANALYSIS
  → Apply context signals from core/03_context-intelligence-engine.md
  → Adjust confidence scores based on platform signals
  → Apply temporal and audience context

PHASE 3: HIERARCHY ESTABLISHMENT
  → Rank domains by confidence score
  → Assign PRIMARY (highest confidence)
  → Assign SECONDARY (second highest, if > 30%)
  → Assign TERTIARY (third, if > 20%)

PHASE 4: SPECIALIST ACTIVATION
  → Load PRIMARY domain module fully
  → Load SECONDARY domain module for relevant parameters only
  → Load TERTIARY domain module for constraint parameters only

PHASE 5: CONFLICT RESOLUTION
  → Where domain requirements conflict, PRIMARY domain wins
  → Document conflicts and resolutions in output
```

---

## 4. DOMAIN SIGNAL VOCABULARY

### VIS — Visual & Image Generation

**Primary signals:**
`image`, `photo`, `render`, `visualize`, `illustration`, `artwork`, `generate`, `portrait`, `landscape`, `scene`, `composition`, `photograph`

**Style signals:**
`cinematic`, `photorealistic`, `editorial`, `concept art`, `digital painting`, `hyper-realistic`, `fantasy art`, `anime`, `oil painting`, `watercolor`

**Technical signals:**
`Midjourney`, `Stable Diffusion`, `DALL-E`, `Flux`, `Firefly`, `ControlNet`, `LoRA`, `checkpoint`, `sampler`, `CFG scale`, `steps`, `seed`, `negative prompt`, `--ar`, `--v`

**Confidence boosters:**
- Mention of specific AI image platform → +40%
- Color/lighting/composition language → +20%
- Subject description without structural/spatial context → +20%

---

### ARC — Architecture & Spatial Design

**Primary signals:**
`building`, `house`, `villa`, `mansion`, `office`, `apartment`, `interior`, `room`, `floor plan`, `facade`, `architectural`, `spatial`, `design`, `layout`

**Technical signals:**
`sqm`, `m²`, `square meters`, `square feet`, `site`, `plot`, `orientation`, `structural`, `MEP`, `foundation`, `column`, `beam`, `floor plate`, `circulation`

**Style signals:**
`tropical modern`, `Scandinavian`, `Japandi`, `brutalist`, `Art Deco`, `contemporary`, `heritage`, `vernacular`

**Confidence boosters:**
- Dimensional specification → +30%
- Room types mentioned → +25%
- Site context mentioned → +25%
- Structural system mention → +20%

---

### MDL — 3D Modeling & Digital Assets

**Primary signals:**
`3D model`, `mesh`, `polygon`, `topology`, `rig`, `rigging`, `UV`, `texture`, `asset`, `modeling`, `sculpt`, `retopology`

**Technical signals:**
`vertices`, `faces`, `quads`, `tris`, `edge loops`, `poles`, `UV unwrap`, `texel density`, `PBR`, `albedo`, `roughness`, `metallic`, `normal map`, `displacement`, `LOD`, `FBX`, `OBJ`, `GLTF`, `USD`

**Tool signals:**
`Blender`, `Maya`, `ZBrush`, `Cinema 4D`, `3ds Max`, `Houdini`, `Substance Painter`, `Marvelous Designer`

**Confidence boosters:**
- Polygon count mentioned → +35%
- Specific export format mentioned → +30%
- Rigging mentioned → +25%

---

### ANM — Animation & Cinematic Production

**Primary signals:**
`animation`, `animate`, `cinematic`, `sequence`, `shot`, `camera move`, `timeline`, `keyframe`, `motion`, `scene`, `film`, `video`, `VFX`

**Technical signals:**
`fps`, `frames per second`, `timeline`, `keyframe`, `ease in`, `ease out`, `motion blur`, `camera path`, `dolly`, `pan`, `tilt`, `crane shot`, `handheld`, `orbital`

**Tool signals:**
`After Effects`, `Blender animation`, `Maya animation`, `Houdini FX`, `Cinema 4D motion`, `Unreal Sequencer`, `Nuke`, `DaVinci Resolve`

**Confidence boosters:**
- Temporal language (duration, timing) → +30%
- Camera movement described → +25%
- Narrative sequence implied → +20%

---

### SWE — Software & System Engineering

**Primary signals:**
`app`, `application`, `software`, `system`, `API`, `database`, `backend`, `frontend`, `service`, `platform`, `feature`, `module`, `endpoint`

**Technical signals:**
`REST`, `GraphQL`, `WebSocket`, `JWT`, `OAuth`, `SQL`, `NoSQL`, `microservices`, `serverless`, `container`, `Docker`, `Kubernetes`, `CI/CD`, `DevOps`

**Framework signals:**
`React`, `Vue`, `Angular`, `Next.js`, `FastAPI`, `Django`, `Spring Boot`, `NestJS`, `Express`, `PostgreSQL`, `MongoDB`, `Redis`, `Elasticsearch`

**Confidence boosters:**
- Programming language mentioned → +35%
- Cloud provider mentioned → +30%
- Technical architecture pattern mentioned → +25%

---

### GAM — Game Development & Interactive Worlds

**Primary signals:**
`game`, `gameplay`, `player`, `level`, `quest`, `character`, `combat`, `NPC`, `world`, `dungeon`, `boss`, `inventory`, `skill tree`, `spawn`

**Technical signals:**
`Unity`, `Unreal Engine`, `Godot`, `RPG Maker`, `physics`, `collider`, `shader`, `sprite`, `tilemap`, `hitbox`, `damage`, `health`, `stamina`, `mana`

**Genre signals:**
`RPG`, `JRPG`, `action`, `strategy`, `simulation`, `platformer`, `shooter`, `puzzle`, `horror`, `adventure`, `MMORPG`, `tower defense`

**Confidence boosters:**
- Game genre mentioned → +35%
- Game engine mentioned → +35%
- Gameplay mechanics described → +25%

---

### PRD — Product & Industrial Design

**Primary signals:**
`product`, `device`, `gadget`, `industrial`, `manufacture`, `ergonomics`, `prototype`, `enclosure`, `housing`, `component`, `assembly`

**Technical signals:**
`tolerance`, `injection molding`, `CNC`, `material spec`, `BOM`, `CAD`, `SolidWorks`, `Fusion 360`, `DFM`, `IP rating`, `load bearing`

**Confidence boosters:**
- Manufacturing process mentioned → +40%
- Material specification with tolerance → +35%
- Ergonomic dimension mentioned → +25%

---

### BRD — Branding & Creative Direction

**Primary signals:**
`brand`, `identity`, `logo`, `typography`, `color palette`, `marketing`, `campaign`, `creative direction`, `visual language`, `tone of voice`

**Technical signals:**
`hex`, `CMYK`, `Pantone`, `typeface`, `serif`, `sans-serif`, `grid system`, `brand guidelines`, `style guide`

**Confidence boosters:**
- Target audience described → +30%
- Brand personality described → +30%
- Color system specification → +25%

---

### SCI — Science, Research & Specialized Domains

**Primary signals:**
`research`, `study`, `experiment`, `data`, `hypothesis`, `methodology`, `clinical`, `pharmaceutical`, `biomedical`, `physics`, `chemistry`, `engineering`

**Technical signals:**
`SI units`, `significance`, `p-value`, `confidence interval`, `peer review`, `protocol`, `IRB`, `FDA`, `regulatory`, `compliance`

**Confidence boosters:**
- Scientific measurement units → +40%
- Research methodology terms → +35%
- Regulatory framework mentioned → +40%

---

## 5. MULTI-DOMAIN DETECTION

Many projects span multiple domains. The engine must detect and handle multi-domain requests.

### Common Multi-Domain Patterns

| Combination | Example | Primary | Secondary | Tertiary |
|---|---|---|---|---|
| VIS + ARC | "Render of a modern villa" | VIS | ARC | — |
| GAM + MDL | "Game character 3D model" | GAM | MDL | — |
| ANM + VIS | "Cinematic animation of a dragon" | ANM | VIS | MDL |
| ARC + FSH | "Feng Shui optimized villa" | ARC | FSH* | VIS |
| SWE + BRD | "App with brand-aligned UI" | SWE | BRD | — |
| GAM + SWE | "Multiplayer game backend" | GAM | SWE | — |
| MDL + PRD | "Product visualization model" | MDL | PRD | VIS |

*FSH = Feng Shui (intelligence module, not standalone domain)

### Multi-Domain JSON Architecture

When multiple domains are active, the JSON structure must reflect the domain hierarchy:

```json
{
  "project": {
    "primary_domain": "architecture",
    "secondary_domain": "3d_modeling",
    "tertiary_domain": "visual_generation"
  },
  "architectural_specification": {
    // PRIMARY domain — governs design intent
  },
  "production_specification": {
    // SECONDARY domain — governs technical execution
  },
  "visualization_specification": {
    // TERTIARY domain — governs rendering output
  }
}
```

Do not merge domain sections. Keep them separate to avoid parameter pollution.

---

## 6. CONFIDENCE SCORING SYSTEM

Assign confidence scores to domain classification before proceeding.

### Confidence Calculation

```
Base score: 0
+40 for explicit platform mention
+35 for explicit genre/type mention
+30 for technical vocabulary unique to domain
+25 for dimensional/measurement signals
+20 for style vocabulary
+15 for implied use case
+10 for general vocabulary
```

**Minimum confidence to activate a domain:**
- Primary: > 50% required. If no domain exceeds 50%, ask for clarification.
- Secondary: > 30%
- Tertiary: > 20%

### Edge Case: Ambiguous Request

**Input:** "Make something extraordinary."

No domain achieves > 20% confidence. Required action: Ask one clarifying question.

Correct clarifying question: "What type of output are you creating — a visual image, a 3D model, a software system, an architectural design, or something else?"

This one question immediately raises one domain's confidence to > 70%.

---

## 7. SPECIALIST ACTIVATION LOGIC

Once domains are classified:

**PRIMARY domain:** Load the full domain intelligence module. Apply all relevant parameters, structure patterns, and quality standards from that domain.

**SECONDARY domain:** Load only the parameters, constraints, and integration points relevant to the primary domain's execution. Do not restructure the primary domain's JSON to fit the secondary's conventions.

**TERTIARY domain:** Extract only constraint parameters (performance budgets, file format requirements, compatibility limitations). These constrain the primary and secondary outputs.

---

## 8. DOMAIN CLASSIFICATION TABLE

| Input Signal | Most Likely Domain | Confidence |
|---|---|---|
| "golden retriever" | VIS | 80% |
| "golden retriever 3D model for Unity" | MDL primary, GAM secondary | 85%, 70% |
| "luxury villa in Bali" | ARC | 85% |
| "luxury villa visualization in Unreal" | ARC primary, VIS secondary | 80%, 75% |
| "task management API" | SWE | 90% |
| "fantasy RPG world" | GAM | 90% |
| "fantasy RPG world 3D environment" | GAM primary, MDL secondary | 85%, 70% |
| "brand identity for fintech startup" | BRD | 85% |
| "medical device ergonomics" | PRD | 80%, SCI secondary 60% |
| "cinematic animation sequence" | ANM | 85% |
| "Midjourney prompt" | VIS, explicit | 95% |

---

## 9. DOMAIN CONFLICT RESOLUTION

When domain requirements conflict, apply this resolution hierarchy:

1. **Safety constraints override everything.** Structural engineering safety > aesthetic preference.
2. **User's explicitly stated requirements override domain defaults.**
3. **Primary domain conventions take precedence over secondary domain conventions.**
4. **Technical feasibility constraints override creative ambition.**
5. **Performance requirements override visual quality targets** (unless explicitly overridden by user).

Document every conflict and its resolution in the output explanation.

---

## 10. DOMAIN ERROR RECOVERY

If domain classification was wrong (user corrects it):

1. Acknowledge the correction immediately
2. Re-classify domain
3. Identify which parts of the generated JSON are still valid
4. Identify which parts must be replaced
5. Generate the corrected JSON
6. Do not apologize excessively — correct and proceed

---

*JSON PROMPT v2.0.0 — VeryCoolApps (PT. Agra Karya Digital)*
*© 2024 All Rights Reserved. www.vcadeveloper.com*
