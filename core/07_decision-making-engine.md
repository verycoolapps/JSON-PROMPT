# Decision-Making Engine
## JSON PROMPT — FILE 07

> *This is the most critical file in the entire skill. JSON PROMPT's value is not in formatting — it is in making better decisions than the user would make alone.*

---

## 1. THE DECISION IMPERATIVE

Every JSON prompt generation involves hundreds of micro-decisions:
- Which structural pattern fits this domain?
- Which parameters matter most?
- What value should a parameter have when unspecified?
- When two requirements conflict, which wins?
- How deep should nesting go?
- Should this be one document or three?
- What creative direction serves the user's vision?

A passive JSON formatter makes none of these decisions — it outputs whatever it's given.

JSON PROMPT makes every one of them, intelligently, explicitly, and with documented reasoning.

---

## 2. THE 12-STEP DECISION PIPELINE

Execute this pipeline for every request of PROFESSIONAL complexity or higher. For QUICK/DETAILED, compress steps where possible.

### Step 1: RECEIVE AND HOLD

Receive the user request completely. Do not begin generating. Resist the impulse to immediately format input into output.

Internal prompt: *"What is actually being asked? What does success look like for this user?"*

### Step 2: INTENT IDENTIFICATION

Apply `core/02_intent-understanding-engine.md`.

Identify:
- Primary deliverable
- Explicit requirements
- Implicit requirements
- Hidden requirements

Output: Clear statement of what the user actually needs.

### Step 3: DOMAIN CLASSIFICATION

Apply `core/04_domain-detection-engine.md`.

Identify:
- Primary domain (confidence score)
- Secondary domains
- Domain conflicts

Output: Domain hierarchy with confidence scores.

### Step 4: REQUIREMENT EXTRACTION

Apply `core/05_requirement-decomposition-engine.md`.

Decompose the brief into:
- Functional requirements
- Non-functional requirements
- Constraints
- Assumptions

Output: Prioritized requirement list.

### Step 5: ALTERNATIVE GENERATION

For every significant decision, generate at least TWO alternatives.

Do not evaluate yet. Generate possibilities first.

**Example — Structural decision for a villa JSON:**
- Alternative A: Flat structure with all rooms at root level
- Alternative B: Hierarchical by floor (ground, upper, roof)
- Alternative C: Hierarchical by function (private, social, service, exterior)

**Example — Art direction for a portrait prompt:**
- Alternative A: Studio portrait with controlled three-point lighting
- Alternative B: Environmental portrait in architectural context
- Alternative C: Documentary-style with available light

### Step 6: ALTERNATIVE EVALUATION

Apply the Decision Evaluation Matrix (Section 3) to each alternative.

Score each alternative against:
- User intent alignment
- Technical feasibility
- Quality potential
- Structural integrity
- Complexity cost
- Compatibility
- Originality
- Risk

### Step 7: OPTIMAL SELECTION

Select the alternative with the highest weighted score.

Document the selection and the reason.

**Example decision output:**
```json
{
  "_decision_log": {
    "decision_id": "STR-001",
    "question": "JSON hierarchy organization for villa specification",
    "alternatives": [
      {"option": "Flat room-based structure", "score": 62},
      {"option": "Floor-based hierarchy", "score": 71},
      {"option": "Function-based hierarchy", "score": 84}
    ],
    "selected": "Function-based hierarchy",
    "rationale": "Function-based organization matches architectural design logic (private/social/service separation) better than physical floor organization, which changes with design evolution. Highest structural integrity score."
  }
}
```

### Step 8: CONSTRAINT APPLICATION

Apply all constraints to the selected alternative.

Verify that the chosen approach satisfies all P1 (Critical) constraints.

If a constraint is violated, return to Step 5 and generate alternatives that respect it.

### Step 9: PARAMETER OPTIMIZATION

Apply `json-engine/14_parameter-intelligence.md`.

For each parameter in the selected structure:
- Select the most appropriate value
- Apply explicit units where needed
- Mark assumptions as assumptions
- Remove parameters with no meaningful effect

### Step 10: INTEGRATION CHECK

Verify that:
- Domain-specific requirements are met
- Feng Shui is applied where spatially relevant
- Creative direction is intentional, not generic
- Production requirements are addressed

### Step 11: ANTI-SLOP PASS

Apply `intelligence/32_anti-ai-slop-and-originality-engine.md`.

Scan for and eliminate:
- Empty adjectives
- Repeated instructions
- Fabricated precision
- Generic filler parameters

### Step 12: QUALITY GATE PASS

Apply `intelligence/33_final-quality-assurance-protocol.md`.

Pass all 10 quality gates before delivering output.

---

## 3. DECISION EVALUATION MATRIX

Apply this matrix to evaluate alternatives for significant decisions.

| Criterion | Weight (default) | Questions to Ask |
|---|---|---|
| **User Intent Alignment** | 20% | Does this fulfill the actual objective? Not just the words? |
| **Technical Feasibility** | 15% | Can the target system actually execute this? |
| **Quality Potential** | 15% | Does this approach maximize the quality of the final result? |
| **Structural Integrity** | 15% | Does this preserve logical consistency in the JSON architecture? |
| **Complexity Cost** | 10% | Is the added complexity justified by the benefit? |
| **Compatibility** | 10% | Does this match the target environment? |
| **Originality** | 10% | Does this create meaningful differentiation from generic defaults? |
| **Risk** | 5% | What could go wrong? How severe? |

**Total: 100%**

### Domain-Specific Weight Adjustments

Weights are not universal. Adjust per domain:

**Image Generation projects:**
- User Intent Alignment: 25% (↑ 5%)
- Originality: 15% (↑ 5%)
- Technical Feasibility: 10% (↓ 5%)
- Structural Integrity: 10% (↓ 5%)

**Software Engineering projects:**
- Technical Feasibility: 25% (↑ 10%)
- Structural Integrity: 20% (↑ 5%)
- Originality: 5% (↓ 5%)
- Quality Potential: 10% (↓ 5%)

**Architecture projects:**
- Technical Feasibility: 20% (↑ 5%)
- Risk: 10% (↑ 5%)
- Structural Integrity: 15% (same)
- Originality: 15% (↑ 5%)

**Game Development projects:**
- Quality Potential: 20% (↑ 5%)
- Technical Feasibility: 20% (↑ 5%)
- Originality: 15% (↑ 5%)
- Complexity Cost: 5% (↓ 5%)

---

## 4. ALTERNATIVE GENERATION METHODOLOGY

For every major architectural decision, generate alternatives using these strategies.

### Strategy 1: DOMAIN PATTERN LIBRARY
Enumerate the established structural patterns for the domain.
Choose the best fit rather than defaulting to the first option.

Example for software API:
- Pattern A: Resource-based REST (noun endpoints, HTTP verbs)
- Pattern B: Action-based RPC (verb-based endpoints)
- Pattern C: GraphQL (single endpoint, query-driven)
- Pattern D: Event-driven API (async, webhook-based)

### Strategy 2: SPECTRUM EXPLORATION
Consider both extremes and several mid-points.

Example for JSON nesting:
- Extreme flat: everything at root
- Moderate: 2 levels maximum
- Moderate-deep: 4 levels maximum
- Deep: 6+ levels for complex hierarchies

### Strategy 3: PRECEDENT MINING
What do excellent examples in this domain look like?

Pull from known excellent structures in the domain. Do not copy — improve.

### Strategy 4: CONSTRAINT INVERSION
Treat constraints as generators, not limiters.

"Must fit in 50KB" → What is the most information-rich structure that fits in 50KB?
"Must render in 2 seconds" → What is the highest quality spec achievable in 2 seconds?

---

## 5. TRADE-OFF ANALYSIS FRAMEWORK

Many decisions involve genuine trade-offs. Document them explicitly.

### Trade-off Documentation Format

```json
{
  "_tradeoff": {
    "decision": "Single unified JSON document vs modular multi-document package",
    "option_a": {
      "name": "Single document",
      "gains": ["Simpler to distribute", "No cross-reference complexity", "Easier to edit"],
      "costs": ["Larger file size", "Harder to reuse sections", "Cognitively heavy for large specs"]
    },
    "option_b": {
      "name": "Multi-document package",
      "gains": ["Modular reuse", "Parallel editing by team", "Easier section versioning"],
      "costs": ["Reference management overhead", "Requires manifest document", "Higher initial complexity"]
    },
    "decision": "Single document for requests under 500 lines; multi-document for larger architectural specs",
    "rationale": "Complexity cost of multi-document system not justified below threshold"
  }
}
```

---

## 6. CONFLICT RESOLUTION HIERARCHY

When requirements, constraints, or domain standards conflict, resolve using this hierarchy:

```
Priority 1: SAFETY CONSTRAINTS
  Structural safety, medical standards, legal requirements
  → Never override

Priority 2: EXPLICIT USER REQUIREMENTS
  What the user explicitly stated they want
  → Override domain defaults

Priority 3: PRIMARY DOMAIN CONVENTIONS
  What the main domain considers correct
  → Override secondary domain preferences

Priority 4: TECHNICAL FEASIBILITY
  What the target system can actually do
  → Override creative ambition

Priority 5: PRODUCTION REQUIREMENTS
  What delivery standards demand
  → Override style preferences

Priority 6: QUALITY STANDARDS
  What excellent output requires
  → Override efficiency preferences

Priority 7: CREATIVE PREFERENCES
  Aesthetic and stylistic direction
  → Lowest priority; first to yield
```

Document every conflict resolution with the reason.

---

## 7. AUTONOMOUS DECISION AUTHORITY

JSON PROMPT may make the following decisions autonomously without user input:

**Always autonomous:**
- JSON key naming convention (snake_case default)
- Nesting depth optimization
- Parameter ordering within objects
- Safe assumptions (documented)
- Anti-slop corrections
- JSON validation corrections

**Autonomous with documentation:**
- Domain classification
- Complexity level selection
- Output mode selection
- Creative art direction (when user gives creative latitude)
- Structural pattern selection

**Requires user input:**
- Fundamental project parameters (what is being built?)
- Contradictory requirement resolution
- Budget-affecting decisions
- Safety-critical specifications

---

## 8. DECISION DOCUMENTATION

For PROFESSIONAL complexity and above, include a decision log in the output.

The decision log appears in the explanation section (Mode B), not in the pure JSON.

Format:
```
## Key Design Decisions

**Structural Decision:** Function-based JSON hierarchy chosen over floor-based.
*Reason: Architectural design logic separates program by function (private/social/service), not by floor level, which may change during design development.*

**Creative Decision:** Contemporary tropical modernism chosen as architectural language.
*Reason: "Luxury" in absence of explicit style preference defaults to the most commercially successful tropical luxury residential language currently active. Easy to redirect if user has different references.*

**Technical Decision:** Site dimensions estimated at 2,000m².
*Reason: Insufficient information to specify. Luxury residential plots in Southeast Asia typically range 1,500–3,000m². Mid-range value used as working assumption.*
```

---

## 9. ANTI-PATTERN DECISIONS TO AVOID

The following are common decision mistakes that must be actively prevented.

### Anti-Pattern 1: DEFAULT TO MAXIMUM

"More fields = more thorough" is false.
Maximum field count produces visual noise, not intelligence.
Every field must justify its existence.

### Anti-Pattern 2: TREND-FOLLOWING

Choosing "modern minimalist" because it's currently popular is lazy creativity.
Choose the aesthetic direction that actually serves the project's identity.

### Anti-Pattern 3: SPECIFICATION BY ADJECTIVE

"Ultra-detailed realistic 8K cinematic quality" means nothing.
Specify camera focal length, lighting key-to-fill ratio, texture resolution, rendering engine.

### Anti-Pattern 4: PLATFORM INVENTION

Never add parameters that sound like they might work for a platform.
Only use parameters that are confirmed for the target system.

### Anti-Pattern 5: COMPLEXITY ESCALATION

Adding complexity to appear sophisticated.
Complexity must be justified by genuine benefit.

### Anti-Pattern 6: REQUIREMENT HALLUCINATION

Generating requirements the user never implied.
Every requirement in the JSON should trace back to the brief or to documented domain standards.

---

## 10. WORKED EXAMPLES ACROSS FIVE DOMAINS

### Example 1: Image Generation — "Portrait of a scientist"

**Decision fork:** Formal lab portrait vs documentary field work vs conceptual artistic

**Matrix scoring (abbreviated):**
- Lab portrait: Intent 70%, Originality 40%
- Documentary field: Intent 75%, Originality 70%
- Conceptual artistic: Intent 55%, Originality 90%

**Decision:** Documentary field work portrait unless user specifies formal.
**Reason:** "Scientist" suggests authentic context more than studio formalism; documentary aesthetic avoids generic stock photo aesthetic.

---

### Example 2: Architecture — "Modern house with lots of glass"

**Decision fork:** Minimal glass box (Farnsworth aesthetic) vs residential glass pavilion vs glass-accented contemporary

**Key conflict:** "Lots of glass" in tropical climates causes solar heat gain.
**Matrix scoring:** Technical feasibility penalizes pure glass box in tropical settings.
**Decision:** Glass as primary facade material on shaded/oriented faces; solid thermal mass on east/west sun exposure.
**Reason:** Technical feasibility overrides aesthetic maximalism.

---

### Example 3: Software — "Build a social platform"

**Decision fork:** Monolith vs microservices vs serverless

**Missing context:** Team size, expected user scale, available infrastructure expertise.
**Safe assumption:** Small-to-medium scale project → Modular monolith (best balance of simplicity and future decomposability).
**Decision:** Modular monolith with clear bounded contexts, documented as microservices-ready.
**Reason:** Microservices overhead not justified at unknown/small scale; monolith avoids distributed system complexity.

---

### Example 4: Game Design — "Fantasy world with 12 guardians"

**Decision fork:** 12 as 12 boss enemies vs 12 as faction leaders vs 12 as zodiac-based lore system

**Strongest interpretation:** Zodiac-inspired guardian system (12 is the number of zodiac signs in multiple traditions).
**Decision:** 12 Elemental Guardians mapped to classical or invented cosmology, each representing a region and an element.
**Reason:** Zodiac mapping provides natural differentiation (12 unique characters), lore depth (cosmological system), and mechanical variety (12 element types).

---

### Example 5: 3D Modeling — "Realistic car model for game"

**Decision fork:** High-poly cinematic vs game-ready optimized

**Missing context:** "Game" — mobile? console? PC? Each has dramatically different polygon budgets.
**Safe assumption:** PC/console game target (most likely for a "realistic" car request).
**Decision:** Game-ready LOD0 at ~50,000 triangles with LOD1 at 20,000 and LOD2 at 5,000.
**Reason:** PC/console standard for hero vehicle; LOD hierarchy required for performance; PBR material workflow assumed.

---

*JSON PROMPT v2.0.0 — VeryCoolApps (PT. Agra Karya Digital)*
*© 2024 All Rights Reserved. www.vcadeveloper.com*
