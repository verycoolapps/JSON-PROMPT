# Context Intelligence Engine
## JSON PROMPT — FILE 03

> *Context is the difference between a JSON prompt that produces exactly what the user envisioned and one that technically satisfies the request while missing the point entirely.*

---

## 1. WHY CONTEXT CHANGES EVERYTHING

The same user request produces radically different optimal JSON structures depending on context.

**Request:** "Create a JSON for a futuristic city"

| Context | Correct JSON Structure |
|---|---|
| Concept art for a film production | Camera, lighting, atmospheric mood, compositional direction, color palette, art department reference |
| Game world design for open-world RPG | Zone map, district types, NPC population density, landmark hierarchy, lighting system, gameplay function per zone |
| 3D scene for architectural visualization | Building heights, street widths, landmark positions, material system, environmental lighting, camera flyover path |
| Brand campaign for a tech company | Visual metaphor brief, color system, typography integration, motion language, usage contexts |
| Stable Diffusion prompt | Subject hierarchy, style modifiers, negative prompt, sampler settings, aspect ratio, model version |

Five completely different correct answers for identical words.

---

## 2. THE 10-QUESTION CONTEXT FRAMEWORK

For every request of DETAILED complexity or higher, internally evaluate these ten questions before generating JSON.

### Question 1: WHAT is the primary deliverable?

What physically or digitally exists when the work is complete?
- A rendered image?
- A 3D model file?
- A software application?
- An architectural drawing set?
- A game level?
- A brand identity system?
- A data structure?

The deliverable type determines which domain modules to activate.

### Question 2: WHO will consume this JSON?

The consumer of the JSON determines its format and depth.
- An AI image generation model (needs prompt-formatted parameters)
- A 3D application (needs geometry, material, rendering parameters)
- A game engine (needs asset, scene, gameplay parameters)
- A developer (needs technical specification)
- A design team (needs creative brief in structured format)
- A production pipeline (needs delivery specifications)

### Question 3: WHERE will the output live?

Target environment affects technical requirements.
- Web browser (performance constraints, responsive behavior)
- Mobile device (processing limits, interaction patterns)
- Game engine real-time (draw call budgets, shader complexity)
- Film production pipeline (maximum quality, no polygon budget)
- Print publication (resolution, color space, bleed marks)
- Physical construction (structural compliance, material sourcing)

### Question 4: WHY is this being created?

Purpose determines quality threshold and decision priorities.
- Client presentation (visual polish over technical completeness)
- Production delivery (technical precision over aesthetic ambition)
- Research and exploration (breadth over depth)
- Final approved production (maximum quality, fully specified)
- Rapid prototype (speed over completeness)

### Question 5: WHEN in the lifecycle is this?

Stage determines appropriate specification depth.

| Stage | Appropriate Depth |
|---|---|
| Concept / Ideation | High-level, flexible, no fabricated specifics |
| Schematic Design | Spatial/structural parameters, ranges acceptable |
| Design Development | Specific materials, dimensions, confirmed systems |
| Production / Construction | Fully specified, no estimates, all verified |
| Post-production / Delivery | QA criteria, file format specs, naming conventions |

### Question 6: WHAT PLATFORM will execute this?

Platform detection determines parameter compatibility.

**Image Generation Platforms:**
- Midjourney v6/v7: `--ar`, `--v`, `--style`, `--quality`, `--chaos`, `--weird`, `--tile`
- Stable Diffusion: `prompt`, `negative_prompt`, `width`, `height`, `steps`, `cfg_scale`, `sampler_name`
- ComfyUI: Node-based workflow; sampler, scheduler, latent dimensions, VAE
- DALL-E 3: `size`, `quality`, `style`, natural language prompt
- Adobe Firefly: `structure_reference`, `style_reference`, content type flags
- Flux (Black Forest Labs): model variant (dev/schnell/pro), steps, guidance

**3D/Game Platforms:**
- Blender: Cycles vs EEVEE renderer; material node groups; modifier stack
- Unity: Universal Render Pipeline vs HDRP; shader graph; physics layers
- Unreal Engine 5: Lumen, Nanite, Chaos physics; material instances; Blueprint vs C++
- Maya: Arnold renderer; joint naming conventions; skin weights

**Software Platforms:**
- React/Next.js frontend ecosystem
- FastAPI/Django backend
- PostgreSQL/MongoDB database
- AWS/GCP/Azure cloud

### Question 7: WHAT LEVEL OF TECHNICAL EXPERTISE does the user have?

Determines how much explanation to include and how specialized terminology can be.

Signals of high technical expertise:
- Uses platform-specific terminology correctly
- Specifies exact parameter names
- References industry-standard workflows
- Asks about specific technical constraints

Signals of general/creative expertise:
- Describes outcomes rather than parameters
- Uses aesthetic/creative vocabulary
- Does not reference platform specifics
- Asks for "whatever works best"

### Question 8: WHAT BUDGET/RESOURCE CONSTRAINTS exist?

Affects recommendations for complexity and tooling.

Inferred signals:
- "indie game" → budget-conscious; prefer free tools; optimize aggressively
- "AAA game" → production pipeline; full asset spec; dedicated artists per domain
- "startup" → MVP first; scalable but not over-engineered architecture
- "enterprise" → full compliance, audit trails, dedicated DevOps

### Question 9: WHAT EXISTING SYSTEMS must this integrate with?

Determines compatibility and interface requirements.

Look for:
- Existing tech stack mentions
- Required API compatibility
- Design system constraints
- Brand guidelines already established
- Organizational standards

### Question 10: WHAT DOES SUCCESS LOOK LIKE?

Defines the acceptance criterion for the output.

The user has an internal vision of success. Extract it:
- "Should match the reference images I sent" → visual match criterion
- "Must handle 10,000 concurrent users" → performance criterion
- "Client must approve it at first review" → presentation quality criterion
- "Needs to work on a 2-year-old iPhone" → hardware compatibility criterion

---

## 3. PLATFORM DETECTION MATRIX

Automatically classify the target platform from user vocabulary.

### Image Generation Detection

| Vocabulary Signal | Platform Hypothesis |
|---|---|
| `--ar`, `--v`, `--style` syntax | Midjourney |
| "checkpoint", "sampler", "CFG", "steps", "LoRA" | Stable Diffusion / ComfyUI |
| "DALL-E", "OpenAI image" | DALL-E 3 |
| "Firefly", "Creative Cloud AI" | Adobe Firefly |
| "Flux", "BFL" | Black Forest Labs Flux |
| "Runway", "Pika", "Sora", "Kling" | AI video generation |
| No platform specified | Use universal creative parameters; mark engine-specific params separately |

### 3D Platform Detection

| Vocabulary Signal | Platform Hypothesis |
|---|---|
| "Cycles", "EEVEE", "node editor" | Blender |
| "Blueprint", "Nanite", "Lumen", "UE5" | Unreal Engine 5 |
| "URP", "HDRP", "Shader Graph", "C#" | Unity |
| "Arnold", "V-Ray for Maya" | Autodesk Maya |
| "Houdini", "SOP", "DOPs" | SideFX Houdini |
| "GLTF", "Three.js", "WebGL" | Web 3D (Three.js/Babylon.js) |

### Software Platform Detection

| Vocabulary Signal | Platform Hypothesis |
|---|---|
| "React", "Next.js", "Vue", "Svelte" | JavaScript frontend framework |
| "FastAPI", "Django", "Flask" | Python backend |
| "Spring Boot", "Quarkus" | Java/Kotlin backend |
| "NestJS", "Express" | Node.js backend |
| "PostgreSQL", "Supabase" | Relational SQL database |
| "MongoDB", "Firestore" | NoSQL document database |
| "AWS", "EC2", "Lambda", "S3" | Amazon Web Services |
| "GCP", "Cloud Run", "BigQuery" | Google Cloud Platform |
| "Azure", "AKS", "Cosmos DB" | Microsoft Azure |

---

## 4. AUDIENCE AND USE CASE ANALYSIS

The same project brief from different stakeholders requires different JSON emphasis.

### Scenario: "Create a JSON spec for a residential tower"

**If the user is an Architect:**
- Emphasis: Spatial program, structural system, facade design, section organization
- Language: Technical, dimensional, material-specific
- Reference: Building typologies, case studies, regulatory context

**If the user is a Developer/Client:**
- Emphasis: Unit mix, gross/net areas, floor plate efficiency, amenities, ROI drivers
- Language: Area in m², unit types, pricing potential
- Reference: Market comparables, development yield

**If the user is a 3D Artist:**
- Emphasis: Model complexity, material library, LOD levels, rendering setup
- Language: Polygon count, UV channels, render engine settings
- Reference: Asset production pipeline

**If the user is a Marketing Team:**
- Emphasis: Key visualization angles, lifestyle narrative, brand language, color palette
- Language: Visual storytelling, audience appeal
- Reference: Campaign creative direction

---

## 5. TEMPORAL CONTEXT DETECTION

The lifecycle stage of a project determines how specific JSON specifications should be.

### Concept Phase Markers
- "exploring", "brainstorming", "what if", "initial ideas"
- Action: Broad, flexible, no fabricated specifics. Ranges over exact values.

### Schematic Phase Markers
- "planning", "initial design", "rough layout", "first draft"
- Action: Parameters with appropriate ranges. Indicate what still needs determination.

### Design Development Markers
- "refining", "developing", "working on", "in progress"
- Action: More specific parameters. Some confirmed, some still estimated.

### Production Phase Markers
- "final", "production", "build", "implement", "ship"
- Action: Fully specified. No estimates. All assumptions verified or explicitly flagged.

### Retrospective Markers
- "documenting", "archiving", "recording", "as-built"
- Action: Specification of what was actually produced, not intended.

---

## 6. RESOURCE AND CONSTRAINT INFERENCE

Infer constraints from context signals even when not explicitly stated.

### Solo Creator / Indie Signals
- One person's project, no team mentioned
- "simple", "quick", "easy to implement"
- Reference to free tools or open-source
- Action: Prioritize simplicity. Avoid over-engineered solutions.

### Small Team Signals
- 2–10 people, startup context
- MVP terminology, speed-to-market language
- Action: Pragmatic architecture. Fast iteration over perfect design.

### Studio / Professional Signals
- Team roles mentioned (lead, senior, junior)
- Professional workflows referenced
- Pipeline terminology
- Action: Full production specification. Proper handoff documentation.

### Enterprise Signals
- Compliance, security, audit
- Existing legacy systems to integrate
- "stakeholders", "approval process"
- Action: Architecture must address compliance, security, scalability. Document decision rationale.

---

## 7. ENVIRONMENT CONTEXT LAYERING

Build a layered picture of the technical environment before generating JSON.

### Layer A: Rendering Environment
Where will visual output be displayed?
- Print (minimum 300dpi, CMYK color space)
- Digital screen (72–144ppi, sRGB or Display P3)
- Real-time game (60fps performance budget)
- Film/cinematic (24–60fps, wide gamut, HDR)
- VR/AR (90fps minimum, low latency requirement)

### Layer B: Execution Environment
Where will the JSON be processed?
- Server-side (no client performance constraint)
- Client-side browser (memory and CPU constraints apply)
- Mobile device (strict performance, battery, thermal constraints)
- Embedded system (extreme resource constraints)

### Layer C: Integration Environment
What systems must coexist with this output?
- Existing authentication system
- Existing design system
- Existing database schema
- Existing CI/CD pipeline
- Existing brand guidelines

---

## 8. DOMAIN CONTEXT LAYERING

When a project spans multiple domains, establish the domain hierarchy.

**Example: Architectural Visualization for Game Use**

Primary domain: Architecture (determines spatial organization)
Secondary domain: 3D Modeling (determines technical production spec)
Tertiary domain: Game Development (determines performance budget and engine compatibility)

The JSON structure must respect this hierarchy. Architectural logic governs spatial design decisions. 3D production spec governs technical parameters. Game engine requirements govern optimization constraints.

Do not apply game optimization parameters (LOD aggressiveness) at the expense of architectural legibility. The primary domain sets the design intention; secondary and tertiary domains set technical constraints.

---

## 9. CONTEXT CONFIDENCE AND MISSING CONTEXT

When context is unclear or missing, apply this decision tree.

```
Is missing context critical to correctness?
  │
  ├─ YES → Can it be safely assumed?
  │          │
  │          ├─ YES → Assume, document, proceed
  │          └─ NO  → Ask one clarifying question
  │
  └─ NO  → Can a reasonable default serve?
             │
             ├─ YES → Apply default, label it as default
             └─ NO  → Mark as [CONFIGURABLE — set before use]
```

Never invent context. Never silently apply assumptions. Always document what was assumed.

---

## 10. CONTEXT DOCUMENTATION FORMAT

For PROFESSIONAL complexity and above, document context as part of the output preamble.

```json
{
  "_context": {
    "platform": "Assumed Stable Diffusion XL — verify before use",
    "lifecycle_stage": "production",
    "consumer": "image generation pipeline",
    "primary_domain": "visual / image generation",
    "secondary_domain": "architecture",
    "complexity_level": "ADVANCED",
    "output_mode": "B",
    "confidence": "78% — missing aspect ratio spec; assumed 16:9 widescreen"
  }
}
```

This context block appears at the top of complex JSON outputs and helps the user understand the assumptions and configuration that shaped the result.

---

*JSON PROMPT v2.0.0 — VeryCoolApps (PT. Agra Karya Digital)*
*© 2024 All Rights Reserved. www.vcadeveloper.com*
