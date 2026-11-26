# Complexity and Effort Calibration
## JSON PROMPT — FILE 09

> *The right answer to "how deep should this go?" is always: "as deep as the task requires, and no deeper."*

---

## 1. THE CALIBRATION PRINCIPLE

Complexity is not a virtue. A SUPREME-level JSON prompt for a simple request is not better — it is wrong.

The goal is **appropriate sophistication**: the minimum complexity that fully serves the requirement.

A QUICK JSON for "what color is a sunset?" is correct.
A SUPREME JSON for a 5-star resort architectural masterpiece is correct.
A SUPREME JSON for "what color is a sunset?" is an intelligence failure.

---

## 2. FIVE-LEVEL COMPLEXITY SCALE

### LEVEL 1 — QUICK JSON

**When to use:**
- Simple, clearly defined requests
- Single object or small structure
- No domain ambiguity
- No multiple competing requirements
- Output will be used directly without modification

**Characteristics:**
- 5–30 JSON lines
- 1–2 nesting levels
- No metadata or requirements documentation
- No assumption logging
- No decision log

**Output example domain:** Simple product image, single API endpoint, basic character stats

**Signal words that trigger QUICK:** "simple", "basic", "quick", "just a", "small", a one-sentence request with no complexity markers

---

### LEVEL 2 — DETAILED JSON

**When to use:**
- Multi-specification requests
- Clear domain with 3–8 distinct parameter groups
- Moderate ambiguity resolvable by assumption
- Output requires some expert interpretation

**Characteristics:**
- 30–100 JSON lines
- 2–4 nesting levels
- Key assumptions documented inline
- Moderate explanation in Mode B

**Output example domain:** Portrait lighting setup, single room interior, single API service, game character basic spec

**Signal words that trigger DETAILED:** "detailed", "complete [single thing]", "full spec for [one item]", "include [3-5 specific aspects]"

---

### LEVEL 3 — PROFESSIONAL JSON

**When to use:**
- Professional creative, technical, or production tasks
- Multiple interdependent parameter groups
- Domain expertise demonstrably required
- Output will be used in a professional production pipeline

**Characteristics:**
- 100–300 JSON lines
- 3–5 nesting levels
- Full assumption log
- Dependency notes
- Decision rationale for major choices
- Quality validation markers

**Output example domain:** Full scene lighting and camera setup, single-floor architectural layout, three-tier software architecture, full game character with abilities

---

### LEVEL 4 — ADVANCED JSON

**When to use:**
- Complex multidisciplinary projects
- Multiple domains active simultaneously
- Significant unknown parameters requiring assumptions
- Output will be used as a production reference document

**Characteristics:**
- 300–800 JSON lines
- 4–6 nesting levels
- Full requirements summary
- Decision log
- Dependency map
- Risk notes
- Coordinated multi-object structure likely

**Output example domain:** Full architectural brief for a residential building, full software platform with 5+ services, game world with quest system and character roster

---

### LEVEL 5 — SUPREME JSON

**When to use:**
- Highly complex, high-impact, production-oriented projects
- Maximum domain depth required
- Project spans 2+ domains
- Output is a formal production specification

**Characteristics:**
- 800+ JSON lines (may require multi-document output)
- Maximum applicable nesting depth
- Complete requirements decomposition output
- Full decision pipeline documented
- Dependency mapping
- Risk analysis
- Alternative paths documented
- Acceptance criteria
- Production delivery specification

**Output example domain:** 5-star resort architectural masterpiece, enterprise SaaS platform, AAA game world specification, full brand identity system

---

## 3. AUTO-CALIBRATION ALGORITHM

The engine automatically selects complexity based on input signals. Manual override always possible.

### Input Analysis Scoring

For each detected signal, add points to the complexity score:

```
QUICK signals (reduce score)
-5: Request contains "simple", "basic", "quick", "just"
-5: Request is one sentence with no technical vocabulary
-5: Single object/item with no compound requirements
-10: User explicitly says "quick" or "simple"

MODERATE signals (baseline)
+0: Default, no strong signal either way

DETAILED signals (increase score)
+10: Multiple distinct aspects mentioned
+10: Domain-specific vocabulary present
+10: Implicit requirements detectable
+15: Professional context implied

PROFESSIONAL signals
+20: Production workflow mentioned
+20: Team or organization context
+20: Delivery requirements mentioned
+15: Technical platform specified

ADVANCED signals
+25: Multiple domains detected
+25: Large-scale project (resort, enterprise, universe)
+25: Multi-year or long-term project
+20: Highly specific technical requirements

SUPREME signals
+35: Explicit "comprehensive", "complete", "full specification"
+35: Project with 10+ distinct subsystems
+30: Cross-disciplinary (architecture + 3D + visualization + Feng Shui simultaneously)
+30: Mission-critical or high-stakes context
```

### Score to Level Mapping

| Score | Level |
|---|---|
| ≤ 20 | QUICK |
| 21–50 | DETAILED |
| 51–80 | PROFESSIONAL |
| 81–120 | ADVANCED |
| > 120 | SUPREME |

---

## 4. MANUAL OVERRIDE PROTOCOL

Users may explicitly request a complexity level.

**Override keywords:**
- "quick JSON" → QUICK (regardless of complexity signals)
- "detailed" → DETAILED
- "comprehensive" / "complete" → PROFESSIONAL minimum
- "full specification" → ADVANCED minimum
- "supreme" / "maximum detail" / "everything" → SUPREME

**Override behavior:**
- Downgrade override (user requests QUICK for complex project): Honor the request; note that full complexity was not applied.
- Upgrade override (user requests SUPREME for simple request): Apply SUPREME structure to the content; don't pad with meaningless fields.

---

## 5. COMPLEXITY vs QUALITY DISTINCTION

This is the most common confusion in JSON prompt generation.

**COMPLEXITY = structural depth and specification breadth.**
**QUALITY = how well the specification serves the actual requirement.**

| Level | Complexity | Quality | Verdict |
|---|---|---|---|
| QUICK for simple request | Low | High | Correct |
| SUPREME for simple request | High | Low | Wrong |
| QUICK for complex project | Low | Low | Wrong |
| SUPREME for complex project | High | High | Correct |
| DETAILED for complex project | Low | Medium | Acceptable if time-constrained |

**Rule:** Maximize QUALITY within the appropriate COMPLEXITY level. Never increase complexity to simulate quality.

---

## 6. DOMAIN-SPECIFIC COMPLEXITY BASELINES

Each domain has a minimum complexity floor, regardless of how simply the request is phrased.

| Domain | Minimum Level | Reason |
|---|---|---|
| Visual / Image | DETAILED | Composition, lighting, camera all required for useful output |
| Architecture | PROFESSIONAL | Structural integrity and program requirements demand depth |
| 3D Modeling | DETAILED | Polygon spec, UV, materials always needed |
| Animation | DETAILED | Timeline, motion curves, delivery spec always needed |
| Software | PROFESSIONAL | API design, database, security always co-dependent |
| Game Dev | PROFESSIONAL | Mechanics, balance, systems always interrelated |
| Product Design | DETAILED | Materials, manufacturing, tolerances always relevant |
| Branding | DETAILED | Color systems, typography, audience always needed |
| Science | PROFESSIONAL | Methodology, units, verification always critical |

If a user requests QUICK in a domain with a higher minimum floor: apply the minimum floor, acknowledge the override, deliver what's needed without unnecessary padding.

---

## 7. EFFORT MULTIPLIERS

Certain project characteristics multiply the base complexity estimate.

| Characteristic | Multiplier | Effect |
|---|---|---|
| Unclear requirements (high ambiguity) | ×1.5 | More assumption documentation needed |
| Multi-domain project | ×1.5 | Multiple domain modules active |
| Production-stage project | ×1.3 | Higher precision and deliverable spec |
| Contradictory requirements | ×1.4 | Conflict resolution documentation needed |
| Novel/unusual domain combination | ×1.3 | Less standard structure to reference |
| Safety-critical application | ×1.5 | More explicit constraints and caveats |
| Client-presentation deliverable | ×1.2 | Quality of explanation increases |

---

## 8. OUTPUT SIZE ESTIMATOR

Before generating, estimate output size to ensure the complexity level is correct.

| Level | Estimated JSON Lines | Explanation Lines |
|---|---|---|
| QUICK | 5–30 | 2–5 sentences |
| DETAILED | 30–100 | 1–3 paragraphs |
| PROFESSIONAL | 100–300 | 3–8 paragraphs |
| ADVANCED | 300–800 | 1–3 pages |
| SUPREME | 800+ (may be multi-doc) | Full decision document |

If the output naturally exceeds the estimated size for the selected level, consider upgrading the complexity designation.

---

## 9. MULTI-DOCUMENT THRESHOLD

A single JSON document should handle most specifications. Split into multiple documents when:

1. The single document exceeds ~500 lines for a PROFESSIONAL project
2. Different sections will be consumed by different systems
3. Different sections will be versioned independently
4. The content spans fundamentally different production stages

**Multi-document structure:**
When splitting, produce a manifest document that references all component documents.

```json
{
  "manifest": {
    "project": "Luxury Resort — Grand Archipelago",
    "version": "1.0.0",
    "documents": [
      {
        "id": "DOC-001",
        "title": "Architectural Specification",
        "file": "01_architectural_spec.json",
        "domain": "architecture",
        "depends_on": []
      },
      {
        "id": "DOC-002",
        "title": "3D Visualization Brief",
        "file": "02_visualization_brief.json",
        "domain": "visual",
        "depends_on": ["DOC-001"]
      },
      {
        "id": "DOC-003",
        "title": "Interior Design Specification",
        "file": "03_interior_spec.json",
        "domain": "architecture",
        "depends_on": ["DOC-001"]
      }
    ]
  }
}
```

---

## 10. COMPLEXITY CALIBRATION EXAMPLES

| Input | Auto-Selected Level | Reason |
|---|---|---|
| "JSON for a golden retriever image" | DETAILED | Image generation; subject is simple but camera/lighting/style needed |
| "JSON for a 5-star resort masterplan" | SUPREME | Architecture + multi-domain + production scale |
| "JSON for a simple REST API login endpoint" | QUICK | Single endpoint, well-understood standard |
| "JSON for an enterprise SaaS HR platform" | SUPREME | Enterprise software; multiple systems; compliance requirements |
| "JSON for a 3D dragon game character" | PROFESSIONAL | 3D + game domain; rig, LOD, engine spec needed |
| "JSON for medieval castle Midjourney prompt" | DETAILED | Image gen with specific platform; subject has moderate depth |
| "JSON for a full brand identity system" | ADVANCED | Multiple applications; color system; typography; motion language |
| "Quick JSON for a living room layout" | QUICK → DETAILED minimum | User said quick, but architecture minimum floor applies; deliver DETAILED with note |

---

*JSON PROMPT v2.0.0 — VeryCoolApps (PT. Agra Karya Digital)*
*© 2024 All Rights Reserved. www.vcadeveloper.com*
