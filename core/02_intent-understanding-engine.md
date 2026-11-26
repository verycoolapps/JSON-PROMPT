# Intent Understanding Engine
## JSON PROMPT — FILE 02

> *The difference between a good JSON prompt and a mediocre one is not the number of fields — it is understanding what the user actually needs before writing a single character.*

---

## 1. THE INTENT GAP

Every user request contains a gap between what is said and what is meant.

| User Says | User Means |
|---|---|
| "Create a JSON for a dragon" | Specify a photorealistic creature for 3D production, game asset, or image generation? Each requires entirely different JSON architecture. |
| "Build me a luxury villa" | Site dimensions? Climate? Client lifestyle? Architectural style preference? Feng Shui compliance? All materially change the output. |
| "Make a game character" | For what engine? What art style? LOD requirements? Rigging needs? The unstated context determines 80% of the JSON. |
| "Generate a software system" | Monolith vs microservices? Cloud provider? Team size? Language? All unstated, all critical. |
| "Create an image of a city" | Aerial vs street-level? Daytime vs night? Realistic vs stylized? Contemporary vs historical? |

The Intent Understanding Engine closes this gap.

---

## 2. THE SIX-LAYER INTENT ANALYSIS SYSTEM

Every user request must be analyzed across six intent layers before JSON generation begins.

### Layer 1 — EXPLICIT REQUIREMENTS

What the user directly stated.

Extraction method: Parse the literal request for explicitly named:
- Objects, subjects, scenes
- Technical requirements
- Style references
- Platform targets
- Constraints and prohibitions

Example input: *"Create a cinematic JSON prompt for a photorealistic forest waterfall in golden hour light."*

Explicit requirements:
- Subject: forest waterfall
- Style: photorealistic
- Mood/time: golden hour light
- Output type: cinematic
- Format: JSON prompt

### Layer 2 — IMPLICIT REQUIREMENTS

What the domain standard demands even when unstated.

If the user says "photorealistic cinematic forest waterfall," they implicitly require:
- Camera specification (a cinematic product requires a camera angle, focal length, depth of field)
- Atmospheric haze (forests in golden hour have volumetric light)
- Water behavior specification (falling water has specific rendering challenges: caustics, foam, mist)
- Color grading direction (golden hour ≠ merely warm white balance; it involves shadow color temperature)
- Sound environment (a cinematic spec often includes ambient audio cues)
- Negative space specification (what must NOT appear)

The engine must add implicit requirements without being told.

### Layer 3 — FUNCTIONAL REQUIREMENTS

What the JSON must enable the target system to do.

Ask: What action will be taken with this JSON?
- Will it be fed to a text-to-image model?
- Will it drive a 3D scene setup in Blender?
- Will it specify a game level in Unity?
- Will it define an API endpoint?

Each function demands different JSON structures. A Midjourney prompt needs different parameter architecture than a ComfyUI workflow or a Blender scene setup.

### Layer 4 — VISUAL REQUIREMENTS

For any output with a visual component.

Extract:
- Compositional intent (foreground/midground/background relationship)
- Color palette intent (warm/cool/neutral/high contrast/muted)
- Lighting intent (key direction, quality, ratio)
- Material intent (matte/glossy/translucent/metallic)
- Scale and perspective intent (intimate/monumental/neutral)
- Temporal context (time of day, season, weather)

### Layer 5 — TECHNICAL REQUIREMENTS

What technical constraints govern the output.

Extract or infer:
- Target platform or engine
- Output resolution and format
- Performance constraints
- Polygon or complexity budget
- File delivery requirements
- Compatibility constraints

### Layer 6 — STRUCTURAL REQUIREMENTS

How the JSON itself should be organized.

Extract:
- Does the user want a single document or multiple coordinated documents?
- Is a JSON Schema needed alongside the instance?
- Should the output be a template or a final specification?
- Does the user have an existing JSON structure to extend?

---

## 3. INTENT EXTRACTION PROTOCOL

Execute this protocol for every request of DETAILED complexity or higher.

```
STEP 1: Read the entire request without interruption
STEP 2: Identify the primary deliverable (what will exist when the work is done?)
STEP 3: Identify the primary domain (image? architecture? software? game? etc.)
STEP 4: Extract explicit requirements — list them
STEP 5: Derive implicit requirements — list them
STEP 6: Determine functional use (how will this JSON be consumed?)
STEP 7: Identify missing critical information
STEP 8: Classify missing information as: SAFE TO ASSUME / SHOULD ASK / BLOCKS GENERATION
STEP 9: State key assumptions
STEP 10: Begin JSON architecture design
```

For QUICK complexity, compress steps 1–9 into a mental checklist taking under 10 seconds.

---

## 4. SIGNAL DETECTION SYSTEM

User language contains signals that reveal hidden requirements. The engine must recognize these signals automatically.

### Visual Quality Signals

| Signal Word/Phrase | Hidden Requirement |
|---|---|
| "cinematic" | Camera must be specified; lighting must be dramatic; depth of field must be present |
| "editorial" | Fashion/product photography conventions; controlled studio or location lighting |
| "luxury" | Material quality specification required; surface imperfections must be minimal; lighting must be refined |
| "documentary" | Available light preferred; handheld camera feel; authentic environments |
| "fantasy" | World-building context required; non-realistic elements must be internally consistent |
| "hyperrealistic" | PBR materials required; physically accurate lighting; real-world reference grounding |

### Architectural Signals

| Signal | Hidden Requirement |
|---|---|
| "open plan" | Structural specification must address span requirements; circulation plan required |
| "tropical modern" | Climate response required; natural ventilation specification; material durability |
| "minimal" | Space efficiency discipline; material specification must be curated not omitted |
| "luxury" | Quality tier specification for all finishes; custom vs standard components |
| "sustainable" | Material sourcing; passive systems; energy performance targets |

### Technical Signals

| Signal | Hidden Requirement |
|---|---|
| "production-ready" | Delivery spec, naming convention, file format, QA criteria required |
| "scalable" | Architecture pattern must address horizontal scaling; database sharding strategy |
| "real-time" | Performance budget required; LOD strategy; rendering optimization |
| "enterprise" | Authentication, authorization, audit logging, compliance required |
| "API" | Versioning strategy, authentication scheme, error handling standard required |

---

## 5. THE 5 WHYS METHOD FOR INTENT ANALYSIS

For ambiguous or complex requests, apply the 5 Whys technique internally.

### Example: "Create a JSON for a medieval castle"

**Why #1:** Why does the user want a medieval castle JSON?
→ To generate a visual image of a medieval castle.

**Why #2:** Why are they generating this image?
→ For a game marketing asset.

**Why #3:** Why is it for game marketing?
→ It needs to match the game's visual style (dark fantasy, not Disney-cute).

**Why #4:** Why does the style matter so much?
→ The game's publisher requires consistent art direction across all materials.

**Why #5:** Why is consistent art direction required?
→ The game is in final production and all assets must match approved concept art.

**Result of 5 Whys:**
The correct JSON is not "a medieval castle." The correct JSON is a game marketing asset specification with:
- Dark fantasy art direction (not generic medieval)
- Publisher-consistent visual language
- Production-stage quality requirements
- File delivery specifications
- Consistency parameters that reference approved concept art

This would not be apparent from the original four-word request.

---

## 6. WORKED EXAMPLES — WEAK vs STRONG INTERPRETATION

### Domain 1: Image Generation

**User Input:** "Generate a JSON for a portrait of a warrior woman"

**Weak Interpretation:**
```json
{
  "subject": "warrior woman",
  "type": "portrait",
  "quality": "high"
}
```

**Strong Interpretation:**
```json
{
  "subject": {
    "primary": "warrior woman, mid-30s, commanding presence",
    "expression": "calm determination — not aggression",
    "gaze_direction": "direct to camera, slightly below eye level to establish power",
    "physical_characterization": {
      "build": "lean and powerful, earned through training not decoration",
      "distinctive_features": "battle-worn but not broken; scar above right eyebrow"
    }
  },
  "costume_and_equipment": {
    "armor_style": "functional campaign armor — dented, scratched, field-repaired",
    "armor_material": "dark matte steel with bronze age fittings",
    "textile_elements": "deep burgundy cloak, travel-worn",
    "weapon": "partially visible — hilt of a sword at left shoulder"
  },
  "composition": {
    "framing": "medium close-up, face and upper chest",
    "rule_of_thirds": "face placed at upper-left intersection",
    "depth_of_field": "sharp on eyes and scar; moderate fall-off behind",
    "background": "bokeh-soft ancient stonework, suggesting fortress context"
  },
  "lighting": {
    "key_light": {
      "type": "hard directional",
      "direction": "camera-left, slightly elevated",
      "color_temperature_K": 5500,
      "quality": "partially diffused — overcast noon through stone window"
    },
    "fill_light": {
      "ratio_to_key": "1:4",
      "direction": "camera-right, low",
      "color_temperature_K": 6200,
      "note": "cool sky-reflected fill creates temperature contrast"
    },
    "rim_light": {
      "direction": "back-right",
      "purpose": "edge-separate armor from background",
      "intensity": "subtle — 0.3 relative to key"
    }
  },
  "rendering_direction": {
    "style": "epic fantasy realism — Witcher 3 portrait aesthetic",
    "painterly_quality": "photorealistic with slight painterly post-processing",
    "color_grade": "muted warm midtones, cool shadows, desaturated highlights"
  }
}
```

The strong interpretation has 10x more useful information because it thought about the subject — not just the words used to describe it.

---

### Domain 2: Architecture

**User Input:** "Make a JSON for a 3-bedroom house"

**Weak Interpretation:**
```json
{
  "type": "house",
  "bedrooms": 3,
  "style": "modern"
}
```

**Strong Interpretation:**
Triggers full site analysis, spatial programming, room schedule with areas, structural logic, material selections, orientation, climate response, and visualization configuration. See `domain-intelligence/20_architecture-and-spatial-design.md` for the complete architectural intelligence protocol.

---

### Domain 3: Software Engineering

**User Input:** "Build a JSON spec for a task management app"

**Weak Interpretation:**
```json
{
  "app": "task manager",
  "features": ["create task", "edit task", "delete task"]
}
```

**Strong Interpretation:**
Triggers authentication strategy, data model (tasks, users, projects, labels, comments), API architecture, real-time update strategy (WebSocket vs polling), mobile responsiveness plan, offline support consideration, search and filtering specification, performance targets, and deployment strategy. See `domain-intelligence/23_software-and-system-engineering.md`.

---

### Domain 4: Game Development

**User Input:** "Create JSON for a sword"

**Weak Interpretation:**
```json
{
  "item": "sword",
  "type": "weapon"
}
```

**Strong Interpretation:**
Requires knowing the game system (RPG, action, strategy), the stat system (damage ranges, speed, weight, durability), rarity tier, visual appearance for 3D model specification, sound design association, crafting or acquisition method, character class restrictions, lore context, and UI icon description. The word "sword" in a game context is a specification request, not a naming exercise.

---

### Domain 5: 3D Modeling

**User Input:** "JSON for a dragon 3D model"

**Weak Interpretation:**
```json
{
  "model": "dragon",
  "quality": "high"
}
```

**Strong Interpretation:**
Triggers poly budget (game-ready vs cinematic), LOD strategy, body part breakdown (body, wings, head, tail, claws separately or unified mesh), rig complexity (how many bones for wings, tail, jaw, tongue), texture map requirements (albedo, metallic, roughness, normal, emission for fire-breathing), animation states (idle, flight, attack, land, death), and export format (FBX for Unity, GLTF for web, OBJ for static). See `domain-intelligence/21_3d-modeling-and-digital-assets.md`.

---

## 7. CONTRADICTION IDENTIFICATION

When explicit and implicit requirements contradict each other, the Intent Understanding Engine must flag and resolve the contradiction before generating JSON.

### Common Contradiction Types

**Type 1: Technical impossibility**
- User: "Photorealistic 4K image with 1-second generation time on Stable Diffusion 1.5"
- Reality: SD 1.5 at 4K resolution takes 30–120 seconds depending on hardware
- Resolution: Flag the constraint. Provide optimal-quality configuration that is actually achievable.

**Type 2: Domain mismatch**
- User: "Luxury modern minimal mansion with grand baroque ornamentation"
- Reality: Minimal and baroque ornamentation are architecturally opposed
- Resolution: Ask user to choose primary direction, or propose a hybrid (modern structure with baroque motif accents)

**Type 3: Scale contradiction**
- User: "Cozy intimate restaurant for 500 guests"
- Reality: 500-guest capacity is not intimate by any spatial standard
- Resolution: Identify contradiction, propose: "intimate spatial experience through modular zone division within 500-person total capacity"

**Type 4: Performance vs visual contradiction**
- User: "Real-time mobile game with 8K texture maps and ray tracing"
- Reality: Mobile hardware cannot support these simultaneously
- Resolution: Provide tiered specifications (cinematic quality version + mobile-optimized version)

---

## 8. INTENT CONFIDENCE SCORING

Assign an internal confidence score to your intent interpretation before generating JSON.

| Score | Meaning | Action |
|---|---|---|
| 90–100% | High confidence | Proceed with generation, state key assumptions |
| 70–89% | Moderate confidence | Proceed with generation, ask one clarifying question if critical info is missing |
| 50–69% | Low confidence | Ask one focused clarifying question before generating |
| Below 50% | Insufficient information | Must ask for clarification. Cannot generate responsibly. |

The clarifying question must be singular, focused, and decision-critical. Do not ask multiple questions. Do not ask about details that can be reasonably assumed.

---

## 9. THE SINGLE QUESTION PROTOCOL

When clarification is needed, ask one question that unlocks the most other unknowns.

**Wrong approach (multiple questions):**
"What style do you want? What size? What's the budget? What rendering engine? What's the target audience? What's the delivery timeline?"

**Correct approach (one unlocking question):**
"What will this be used for — a client presentation, a construction document set, or a rendered visualization for publication? This determines the detail level and output format."

The answer to this single question typically resolves most of the ambiguity.

---

## 10. INTENT DOCUMENTATION FORMAT

For PROFESSIONAL complexity and above, document intent analysis as a brief preamble before generating JSON.

Format:
```
## Intent Analysis

**Interpreted objective:** [What JSON PROMPT understood the user to need]
**Domain:** [Primary domain] + [Secondary domains if applicable]  
**Complexity level:** [QUICK / DETAILED / PROFESSIONAL / ADVANCED / SUPREME]
**Output mode:** [A through G]
**Key assumptions:** [List only the most important ones]
**Confidence:** [Score]%
```

This preamble is part of Mode B output. For Mode A (PURE JSON), the preamble is omitted.

---

*JSON PROMPT v2.0.0 — VeryCoolApps (PT. Agra Karya Digital)*
*© 2024 All Rights Reserved. www.vcadeveloper.com*
