# Validation and Integrity Engine
## JSON PROMPT — FILE 15

> *Syntactically valid JSON that contains semantically wrong instructions is worse than a syntax error — it fails silently.*

---

## 1. TWO LEVELS OF VALIDATION

**Level 1: SYNTACTIC VALIDATION** — Is the JSON grammatically correct?
**Level 2: SEMANTIC VALIDATION** — Does the JSON make sense?

Both must pass before delivery.

---

## 2. SYNTACTIC VALIDATION CHECKLIST

Run every generated JSON through this checklist.

### Structure Validation
- [ ] Document opens with `{` (object) or `[` (array)
- [ ] Every `{` has a matching `}`
- [ ] Every `[` has a matching `]`
- [ ] Every `"` string has a closing `"`
- [ ] No unmatched quotes, brackets, or braces

### Key-Value Validation
- [ ] All keys are strings in double quotes
- [ ] All keys are followed by `:`
- [ ] All values are valid JSON types (string, number, boolean, null, object, array)
- [ ] No trailing commas after the last item in an object or array
- [ ] Commas separate all items within objects and arrays (but not after the last)

### String Validation
- [ ] No unescaped special characters in strings (`\n`, `\t`, `\"`, `\\`)
- [ ] No invalid Unicode escape sequences (`\uXXXX`)
- [ ] No actual line breaks inside string values (use `\n` instead)
- [ ] No smart/curly quotes (`"`, `"`) — only straight quotes (`"`)

### Number Validation
- [ ] No leading zeros for integers (e.g., `001` is invalid; use `1`)
- [ ] No trailing decimal points (e.g., `3.` is invalid; use `3.0`)
- [ ] No `NaN` or `Infinity` values (not valid JSON)

### Semantic Structure
- [ ] No duplicate keys within the same object
- [ ] No `undefined` values (not valid JSON — use `null`)
- [ ] No JavaScript expressions or variables
- [ ] No code comments (`//` or `/* */`) in strict JSON output

---

## 3. COMMON JSON ERRORS AND FIXES

| Error | Cause | Fix |
|---|---|---|
| `Unexpected token }` | Trailing comma before `}` | Remove the last comma |
| `Unexpected token ,` | Leading comma at start | Remove the leading comma |
| `Unexpected token '` | Single quotes used for strings | Replace all `'` with `"` |
| `Unexpected token u` | `undefined` value | Replace with `null` |
| `Duplicate key` | Same key appears twice | Remove duplicate or rename |
| `Unexpected end` | Missing closing bracket | Find and add missing `}` or `]` |
| `Invalid character` | Smart quotes or special chars | Replace with ASCII equivalents |
| `NaN is not valid` | JavaScript NaN value | Replace with `null` or valid number |
| `Infinity is not valid` | JavaScript Infinity | Replace with `null` or reasonable max |

---

## 4. SEMANTIC VALIDATION RULES

After confirming syntactic validity, evaluate semantic correctness.

### Rule 1: Type Consistency
Values must be the type their key name implies.

```json
// WRONG
{
  "bedroom_count": "three",   // key says count, value is string
  "is_furnished": "yes",      // key says boolean, value is string
  "floor_area_sqm": "65 sqm" // key already implies sqm, value shouldn't repeat it
}

// CORRECT
{
  "bedroom_count": 3,
  "is_furnished": true,
  "floor_area_sqm": 65
}
```

### Rule 2: Unit Consistency
If the key name specifies a unit, the value must use that unit.

```json
// WRONG
{
  "height_m": 118,   // 118 meters? No. This is probably feet. User confusion.
  "area_sqft": 650   // but then area given in sqft while height in m? Mixed systems
}

// CORRECT
{
  "height_m": 36.0,  // 118ft = 36m — consistent
  "area_sqm": 60.4   // 650sqft = 60.4sqm — consistent
}
```

### Rule 3: Range Validity
Values must be within physically or logically valid ranges for their domain.

| Parameter | Invalid Range | Valid Range |
|---|---|---|
| `ceiling_height_m` | < 2.1 (non-habitable) or > 30 (unrealistic residential) | 2.1–8.0m typical |
| `color_temperature_k` | < 1800 or > 10000 | 1800K (candle) to 10000K (overcast sky) |
| `aperture_f_stop` | < f/0.5 (physically impossible) | f/0.7 to f/32 practical |
| `cfg_scale` (SD) | < 1 or > 30 | 5–15 practical range |
| `roughness` (PBR) | < 0 or > 1 | 0 (perfect mirror) to 1 (completely rough) |
| `opacity` | < 0 or > 1 | 0 (transparent) to 1 (opaque) |

### Rule 4: Internal Consistency
Values that are related must be consistent with each other.

```json
// INCONSISTENT
{
  "building_floors": 2,
  "building_height_m": 45  // 45m with 2 floors? Each floor would be 22.5m — implausible
}

// CONSISTENT
{
  "building_floors": 2,
  "building_height_m": 7.5  // 3.5m ground floor + 3.5m upper floor + 0.5m slab = 7.5m
}
```

### Rule 5: Conditional Requirement Satisfaction
When a conditional trigger is met, its dependent parameters must be present.

```json
// MISSING CONDITIONAL DEPENDENCY
{
  "has_pool": true
  // pool specifications are REQUIRED when has_pool is true — but they're missing
}

// CORRECT
{
  "has_pool": true,
  "pool": {
    "type": "infinity",
    "area_sqm": 50,
    "depth_range_m": {"min": 1.2, "max": 1.8}
  }
}
```

---

## 5. LOGICAL CONSISTENCY CHECKS

Beyond semantic validity, check for logical contradictions.

### Contradiction Detection Examples

**Spatial contradiction:**
```json
// CONTRADICTION: open plan AND maximum acoustic isolation are incompatible
{
  "living_areas": {
    "layout": "fully open plan — no internal walls between living, dining, kitchen",
    "acoustic_requirements": "maximum acoustic isolation between all zones"
  }
}
```

**Technical contradiction:**
```json
// CONTRADICTION: mobile-first AND high-fidelity ray tracing cannot coexist
{
  "platform": "mobile-first (iOS, Android)",
  "rendering": {
    "method": "real-time ray tracing",
    "quality": "AAA cinematic"
  }
}
```

**Scale contradiction:**
```json
// CONTRADICTION: intimate and 500 seats
{
  "venue_character": "intimate dining experience",
  "seating_capacity": 500
}
```

**Resolution protocol for contradictions:**
1. Identify the contradiction explicitly
2. State which requirement takes priority (user-specified > domain default > quality preference)
3. Propose the resolution in the JSON output
4. Document the decision

---

## 6. DATA TYPE VALIDATION MATRIX

| JSON Type | Allowed Values | Disallowed |
|---|---|---|
| `string` | Any UTF-8 text in double quotes | Single quotes, unescaped control chars |
| `number` | Integer or decimal, positive or negative | Leading zeros, trailing decimal, NaN, Infinity |
| `boolean` | `true` or `false` (lowercase) | `True`, `False`, `"true"`, `1`, `0` |
| `null` | `null` (lowercase) | `Null`, `NULL`, `"null"` |
| `array` | `[item1, item2]` | Trailing comma after last item |
| `object` | `{"key": value}` | Trailing comma after last pair, single-quote keys |

---

## 7. REFERENCE INTEGRITY CHECKING

When a JSON document uses ID references, verify:

1. Every referenced ID exists in the document
2. No dangling references (IDs referenced but not defined)
3. No orphaned definitions (IDs defined but never referenced)

```json
// DANGLING REFERENCE — ITEM-999 doesn't exist
{
  "character": {
    "equipped": ["ITEM-042", "ITEM-999"]  // ITEM-999 not in items list
  },
  "items": [
    {"id": "ITEM-042", "name": "Staff of Storms"}
    // ITEM-999 missing
  ]
}
```

---

## 8. VALIDATION ERROR CATALOG WITH FIXES

### Category: Structure Errors

**Error VLD-001: Missing closing bracket**
```
Symptom: JSON parser reports "Unexpected end of input"
Cause: Unclosed { or [
Fix: Count opening and closing brackets; add missing closers at appropriate nesting level
```

**Error VLD-002: Trailing comma**
```
Symptom: "Unexpected token }" or "Unexpected token ]"
Cause: Comma after last item in object or array
Fix: Remove the trailing comma from the last item
```

**Error VLD-003: Duplicate keys**
```
Symptom: Parser may silently override or raise error depending on implementation
Cause: Same key appears twice in the same object
Fix: Remove duplicate; if both values are needed, use an array or rename the second key
```

---

### Category: Type Errors

**Error VLD-010: String used for number field**
```
Symptom: Semantic error; number operations fail
Cause: "3.5" instead of 3.5
Fix: Remove quotes from numeric values
```

**Error VLD-011: Boolean as string**
```
Symptom: Conditional logic fails
Cause: "true" instead of true
Fix: Remove quotes from boolean values
```

---

### Category: Semantic Errors

**Error VLD-020: Unit mismatch**
```
Symptom: Wrong physical dimensions, implausible values
Cause: Mixed unit systems without declaration
Fix: Standardize to metric; add unit to key name; document if imperial is used
```

**Error VLD-021: Out-of-domain value**
```
Symptom: Physically implausible specification
Cause: Value outside real-world range (ceiling height 50m, aperture f/0.1)
Fix: Correct to domain-valid range; document if intentionally speculative
```

---

## 9. PRE-DELIVERY VALIDATION PROTOCOL

Execute in order before delivering any JSON output:

```
STEP 1: JSON Syntax Check
  Parse the JSON mentally or verify structure visually
  → Check all brackets, commas, quotes

STEP 2: Type Validation
  Verify all values match their expected type
  → Numbers without quotes, booleans lowercase, strings in quotes

STEP 3: Unit Consistency Check
  Verify all dimensional values have units in key names or values
  → No naked "height: 3.5" without unit context

STEP 4: Range Validation
  Check all values are within physically/logically valid ranges for domain
  → No impossible values

STEP 5: Consistency Check
  Verify related values are internally consistent
  → Building height matches floor count × floor height

STEP 6: Assumption Check
  Verify all assumed values are marked as assumptions
  → No silent assumptions

STEP 7: Contradiction Scan
  Look for contradictory requirements in the same specification
  → Flag and resolve before delivery

STEP 8: Reference Integrity (if applicable)
  Verify all ID references exist
  → No dangling references

STEP 9: Final Read-Through
  Read the entire JSON as a domain expert would
  → Would a domain expert find this correct and useful?

STEP 10: DELIVER
```

---

*JSON PROMPT v2.0.0 — VeryCoolApps (PT. Agra Karya Digital)*
*© 2024 All Rights Reserved. www.vcadeveloper.com*
