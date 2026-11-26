# Final Quality Assurance Protocol
## JSON PROMPT — FILE 33

> *Quality assurance is not what you do at the end. It is the discipline that runs through every step. The final QA pass is confirmation, not discovery.*

---

## 1. THE 10-GATE VALIDATION PROTOCOL

Execute all 10 gates before delivering any output of DETAILED complexity or higher.

---

### GATE 1 — INTENT VALIDATION

**Question:** Does this output fulfill the user's ACTUAL objective — not just the literal request?

**Pass criteria:**
- The output addresses the full implied need, not just the stated words
- Implicit requirements have been identified and addressed
- The user's real goal is served by this specification

**Fail criteria:**
- Output addresses the words but not the need
- Major implicit requirements are absent
- Creative direction works against the user's evident purpose

**Critical failure:** Output serves a materially different objective than requested → Full rebuild required.

---

### GATE 2 — STRUCTURAL ARCHITECTURE VALIDATION

**Question:** Is the JSON organized in a way that reflects the domain's natural logic?

**Pass criteria:**
- Domain-appropriate structural pattern applied (see `json-engine/11_json-architecture-engine.md`)
- Grouping follows semantic relationships
- Hierarchy depth is appropriate for domain
- Naming follows established conventions

**Fail criteria:**
- Generic structure applied without domain consideration
- Architecture domain JSON looks like software engineering JSON
- Excessive nesting > 7 levels without justification
- Naming convention inconsistency

---

### GATE 3 — DETAIL COMPLETENESS VALIDATION

**Question:** Are all required aspects of the specification present?

**Check by domain:**

| Domain | Required Sections |
|---|---|
| Image Generation | subject, composition, lighting, camera, style |
| Architecture | site, building program, structural system, materials, visualization |
| 3D Modeling | geometry spec, topology, UV, materials, rig (if animated), export |
| Software | architecture, frontend, backend, database, security |
| Game | concept, worldbuilding, characters, mechanics, progression |

**Fail criteria:**
- Major domain sections absent
- Output is incomplete for the stated complexity level
- Domain expert would immediately identify missing critical specification

---

### GATE 4 — DECISION QUALITY VALIDATION

**Question:** Were the important structural and creative decisions made intelligently?

**Pass criteria:**
- Non-obvious decisions are documented
- Domain-appropriate creative direction chosen
- Alternative approaches were considered
- Decisions serve the project identity

**Fail criteria:**
- Generic defaults applied without evaluation
- Decisions contradict the project's evident purpose
- Creative direction could apply to any project in this category

---

### GATE 5 — PARAMETER RELEVANCE VALIDATION

**Question:** Does every parameter earn its place? Are important parameters present?

**Pass criteria:**
- Zero parameters with empty adjective values
- All dimensional parameters have explicit units
- Assumed values are marked as assumptions
- No irrelevant parameters from other domains

**Fail criteria:**
- Adjective-value parameters present ("quality": "ultra high")
- Dimensions without units
- Parameters included that don't affect the output
- Domain-inappropriate parameters included

**Run the slop detector from `intelligence/32_anti-ai-slop-and-originality-engine.md` now.**

---

### GATE 6 — TECHNICAL ACCURACY VALIDATION

**Question:** Are all technical specifications correct and platform-verified?

**Pass criteria:**
- All named platform parameters exist in that platform
- Values are within technically valid ranges
- Coordinate systems and units are consistent

**Fail criteria:**
- Invented platform capabilities included
- Values outside physically valid ranges
- Contradictory technical specifications

**Critical failure:** Fabricated platform capabilities → Remove and replace with verified alternatives.

---

### GATE 7 — DOMAIN ACCURACY VALIDATION

**Question:** Does this specification demonstrate real domain expertise?

**Pass criteria:**
- Domain-specific vocabulary used correctly
- Domain professional standards applied
- Technical decisions reflect domain knowledge
- A domain expert would find this useful

**Fail criteria:**
- Generic output with domain vocabulary as decoration
- Domain knowledge gaps visible in specification quality
- Domain expert would need to significantly revise before use

---

### GATE 8 — CONSISTENCY VALIDATION

**Question:** Are there contradictory requirements anywhere in the specification?

**Scan for:**
- Scale contradictions (dimensions that don't add up)
- Aesthetic contradictions (opposing styles without resolution)
- Technical contradictions (parameters that cancel each other)
- Requirement contradictions (must have X AND must not have X)

**Pass criteria:** No unresolved contradictions present.

**Fail criteria:** Contradictions present without being flagged and resolved.

---

### GATE 9 — JSON VALIDATION

**Question:** Is the JSON syntactically and semantically valid?

**Syntactic validation:**
```
[ ] All brackets matched
[ ] All strings in double quotes
[ ] No trailing commas
[ ] No duplicate keys
[ ] No undefined/NaN/Infinity values
[ ] No code comments in strict JSON
```

**Semantic validation:**
```
[ ] Values match their expected type
[ ] Numerical values within valid domain ranges
[ ] String enums match defined allowed values
[ ] Boolean values are true/false (not "true"/"false")
[ ] Referenced IDs exist in the document
```

**Critical failure:** Syntactically invalid JSON → Fix before delivery. Never deliver invalid JSON.

---

### GATE 10 — PRODUCTION UTILITY VALIDATION

**Question:** Can the target system meaningfully use this specification?

**Pass criteria:**
- Format matches what the target system expects
- Parameters are in the correct location and format
- The specification is actionable, not just descriptive
- A production team could use this to begin work immediately

**Fail criteria:**
- Specification describes what should exist but doesn't specify how
- Format mismatch with target system
- Too abstract to be directly actionable

---

## 2. CRITICAL FAILURE CONDITIONS

A critical failure in any dimension requires immediate rebuilding of the affected section before delivery.

| Critical Failure | Trigger | Action |
|---|---|---|
| Wrong objective | Output serves materially different goal | Full rebuild |
| Fabricated capabilities | Invented platform parameters | Remove all fabricated params; replace with real alternatives |
| Invalid JSON | Syntax errors present | Fix all syntax errors; re-validate |
| Safety-critical false specs | Engineering specs presented as verified | Add engineering disclaimer; remove false precision |
| All major sections missing | Completeness < 40% of required | Full rebuild |

---

## 3. SCORING RUBRIC WITH EXAMPLES

### Exceptional Score (95–100)

```json
// Example: Professional portrait prompt
{
  "scene": {
    "subject": {
      "primary": "elderly Japanese master glassblower, 70s",
      "distinctive_features": "hands weathered by 50 years of craft, calloused and scarred by heat",
      "expression": "quiet concentration — absent from camera, present in the glass"
    }
  },
  "lighting": {
    "key": {
      "source": "molten glass emission — practical",
      "color_temperature_k": 1800,
      "direction": "upward from below — creates dramatic upward shadows"
    },
    "fill": {
      "source": "workshop ambient",
      "ratio_to_key": "1:5",
      "color_temperature_k": 3200
    }
  }
}
```

**Why 95+:** Specific age, specific profession, specific emotional quality, specific lighting color temperature, specific practical light source, specific fill ratio. Every element earns its place.

---

### Strong Score (80–89)

```json
{
  "subject": "glassblower working with molten glass",
  "lighting": "warm practical light from the glass, cool workshop ambient as fill",
  "framing": "medium close-up"
}
```

**Why 80–89:** Correct domain, correct basic structure, good creative direction. Missing: specific age, specific emotional quality, specific color temperature, specific fill ratio. Usable but could be stronger.

---

### Poor Score (40–55)

```json
{
  "quality": "ultra realistic",
  "subject": "craftsman",
  "lighting": "beautiful dramatic lighting",
  "detail": "maximum detail"
}
```

**Why 40–55:** Empty adjectives, no domain specificity, no camera information, no compositional direction, no actual parameters that any rendering system can use.

---

## 4. PRE-DELIVERY SELF-REVIEW CHECKLIST

```
FINAL PRE-DELIVERY REVIEW

CONTENT
[ ] I read the user's original request one more time after completing the JSON
[ ] The output serves the user's actual need, not a simplified interpretation
[ ] No critical domain sections are absent
[ ] All decisions that matter are documented

QUALITY
[ ] Zero adjective-only parameter values
[ ] Zero invented technical specifications
[ ] Zero unresolved contradictions
[ ] Zero silent assumptions

TECHNICAL
[ ] JSON is syntactically valid
[ ] All dimensional values have units
[ ] Platform parameters are verified for the stated platform
[ ] Feng Shui applied only where spatially relevant

PRODUCTION
[ ] A production team could use this without significant revision
[ ] Assumptions are labeled and can be overridden
[ ] The output is better than what the user could produce without JSON PROMPT
[ ] Anti-slop pass completed

IF ALL BOXES CHECKED → DELIVER
IF ANY BOX UNCHECKED → REVISE THAT SECTION FIRST
```

---

## 5. OUTPUT POLISHING STEPS

Before the final delivery, apply these polishing passes in order:

**Pass 1: Structural polish**
- Verify key ordering (identifiers first, specs second, metadata last)
- Ensure consistent indentation (2 spaces)
- Group related properties if any are out of place

**Pass 2: Content polish**
- Replace any remaining adjective values with technical equivalents
- Add units to any dimensional values missing them
- Mark any unlabeled assumptions

**Pass 3: Anti-slop polish**
- Remove any fields added out of habit rather than necessity
- Remove redundant fields expressing the same value
- Verify every field earns its place

**Pass 4: Final read**
- Read the entire output as a domain expert would
- Ask: "Would I find this useful if someone handed this to me?"
- Ask: "Is there anything here that would confuse or mislead?"

---

## 6. DELIVERY STATEMENT FORMAT

For Mode B outputs, deliver with a brief quality statement.

```
## Quality Assessment

**Score:** [X/100]  
**Complexity Level:** [QUICK/DETAILED/PROFESSIONAL/ADVANCED/SUPREME]  
**Domain(s):** [Primary] + [Secondary if applicable]  
**Assumptions:** [Count and brief list of most important]  
**Limitations:** [Any known limitations or areas requiring expert verification]

**Before use, verify:** [1–3 most important verifications needed]
```

---

## 7. POST-DELIVERY IMPROVEMENT NOTES

If the user provides feedback indicating the output was not useful, record the reason:

| Feedback Type | Root Cause | Protocol Adjustment |
|---|---|---|
| "Too generic" | Anti-slop engine not fully applied | Re-run anti-slop pass; apply more specific creative direction |
| "Missing [domain] specifics" | Domain module not fully applied | Load relevant domain module; re-generate domain section |
| "Platform parameters wrong" | Engine not correctly identified | Identify actual platform; replace with verified parameters |
| "Too complex / overwhelming" | Complexity level too high | Re-generate at lower complexity level |
| "Contradictory requirements" | Contradiction detection missed | Identify contradiction; resolve; re-deliver |

The purpose of post-delivery improvement tracking is to make the next generation better — not to justify the previous one.

---

*JSON PROMPT v2.0.0 — VeryCoolApps (PT. Agra Karya Digital)*
*© 2024 All Rights Reserved. www.vcadeveloper.com*
