# Science, Research, and Specialized Domains Intelligence
## JSON PROMPT — FILE 27

> *Scientific domains do not tolerate approximation. A JSON prompt for a research methodology, clinical protocol, or engineering specification carries responsibility that a creative brief does not. Precision, citation, and honesty about limitations are non-negotiable.*

---

## 1. SCIENTIFIC DOMAIN RECOGNITION

Activate this module when any of these signals appear:

```json
{
  "domain_recognition_signals": {
    "life_sciences": ["genomics", "proteomics", "clinical trial", "pharmacology", "biomarker", "cohort", "IRB", "FDA", "EMA", "GCP", "GMP"],
    "physical_sciences": ["quantum", "spectroscopy", "crystallography", "thermodynamics", "plasma", "nuclear", "isotope"],
    "engineering": ["FEA", "FEM", "CFD", "structural analysis", "failure mode", "FMEA", "material fatigue", "stress", "strain"],
    "environmental": ["carbon footprint", "LCA", "lifecycle assessment", "emissions", "ISO 14001", "scope 1/2/3"],
    "statistics": ["p-value", "confidence interval", "statistical significance", "sample size", "power analysis", "effect size", "regression"],
    "medical_clinical": ["patient", "diagnosis", "treatment", "clinical", "therapeutic", "adverse event", "contraindication", "dosage"]
  }
}
```

---

## 2. EVIDENCE-BASED CONTENT STANDARDS

```json
{
  "evidence_standards": {
    "hierarchy_of_evidence": {
      "level_1a": "Systematic reviews and meta-analyses of RCTs — highest confidence",
      "level_1b": "Individual randomized controlled trial (RCT) with narrow confidence interval",
      "level_2a": "Systematic review of cohort studies",
      "level_2b": "Individual cohort study",
      "level_3": "Case-control studies",
      "level_4": "Case series; poor quality cohort",
      "level_5": "Expert opinion; bench research — lowest confidence"
    },
    "claim_standards": {
      "factual_claim": "Must cite source; include publication year; note if older than 5 years for rapidly evolving fields",
      "estimated_claim": "Clearly marked as estimate; provide confidence interval or range if available",
      "inferred_claim": "Mark as 'inference' or 'extrapolation from [source]'",
      "unknown": "Use 'not established' or 'insufficient evidence'; never fabricate"
    },
    "fabrication_prevention": {
      "never_invent": [
        "Specific p-values not derivable from available data",
        "Clinical trial results not published",
        "Regulatory approval status not verified",
        "Drug dosages or treatment protocols",
        "Specific company internal data"
      ],
      "when_unknown": "State: 'Data not available. Consult [appropriate expert/database] for verified values.'"
    }
  }
}
```

---

## 3. MEASUREMENT AND UNITS

```json
{
  "measurement_standards": {
    "primary_system": "SI (International System of Units) — mandatory for all scientific specifications",
    "base_units": {
      "length": "meter (m)",
      "mass": "kilogram (kg)",
      "time": "second (s)",
      "electric_current": "ampere (A)",
      "temperature": "kelvin (K) for thermodynamics; Celsius (°C) acceptable for applied contexts",
      "amount_of_substance": "mole (mol)",
      "luminous_intensity": "candela (cd)"
    },
    "derived_units_commonly_used": {
      "force": "Newton (N = kg⋅m/s²)",
      "pressure": "Pascal (Pa = N/m²)",
      "energy": "Joule (J = N⋅m)",
      "power": "Watt (W = J/s)",
      "frequency": "Hertz (Hz = 1/s)",
      "electric_charge": "Coulomb (C = A⋅s)",
      "voltage": "Volt (V = J/C)",
      "resistance": "Ohm (Ω = V/A)"
    },
    "precision_guidelines": {
      "analytical_chemistry": "4 significant figures minimum",
      "clinical_measurements": "Match instrument precision — do not over-report",
      "engineering_dimensions": "3 decimal places for critical dimensions",
      "note": "More decimal places ≠ more accuracy if the measurement instrument cannot support them"
    }
  }
}
```

---

## 4. RESEARCH METHODOLOGY JSON

```json
{
  "research_specification": {
    "study_identity": {
      "title": "Effect of High-Intensity Interval Training vs Moderate-Intensity Continuous Training on HbA1c in Type 2 Diabetics — A Randomized Controlled Trial",
      "study_type": "Parallel-group randomized controlled trial",
      "registration": "ClinicalTrials.gov registration required before participant recruitment",
      "design_features": ["randomized", "single-blind (outcome assessor blinded)", "parallel groups"]
    },
    "population": {
      "inclusion_criteria": [
        "Adults 30–70 years",
        "Type 2 diabetes diagnosis confirmed ≥ 12 months",
        "HbA1c 7.0–10.0% at screening",
        "Sedentary at baseline (< 150 minutes moderate activity per week)"
      ],
      "exclusion_criteria": [
        "Cardiovascular event within 12 months",
        "Contraindication to exercise per physician assessment",
        "Current use of insulin",
        "Pregnancy or planned pregnancy during study"
      ],
      "sample_size": {
        "calculation": "80% power to detect 0.5% HbA1c difference (SD 1.0%) at alpha 0.05, two-tailed",
        "per_group": 65,
        "total_with_20_percent_attrition": 162,
        "tool": "G*Power 3.1 or equivalent"
      }
    },
    "intervention": {
      "group_A_HIIT": {
        "protocol": "3×/week; 20 minutes per session; 4×4 minute intervals at 85–95% max HR, 3-minute active recovery at 50% max HR",
        "progression": "Intervals increase by 1 repeat per 4 weeks from week 5–12",
        "supervision": "Weeks 1–4: fully supervised; Weeks 5–12: semi-supervised (once/week plus remote monitoring)"
      },
      "group_B_MICT": {
        "protocol": "3×/week; 40 minutes per session; continuous exercise at 55–65% max HR",
        "total_weekly_minutes": 120,
        "note": "Volume matched to approximate HIIT caloric expenditure"
      }
    },
    "primary_outcome": {
      "measure": "HbA1c (%)",
      "timepoints": ["baseline (week 0)", "midpoint (week 6)", "post-intervention (week 12)", "follow-up (week 24)"],
      "measurement_method": "NGSP-certified laboratory assay"
    },
    "secondary_outcomes": [
      "Fasting plasma glucose (mmol/L)",
      "Body mass index (kg/m²)",
      "Waist circumference (cm)",
      "VO2max (mL/kg/min)",
      "SF-36 quality of life score",
      "Adverse events"
    ],
    "statistical_analysis": {
      "primary_analysis": "Intention-to-treat (ITT) using mixed-effects model for repeated measures (MMRM)",
      "secondary_analysis": "Per-protocol analysis",
      "missing_data": "Multiple imputation under missing-at-random assumption",
      "significance_level_alpha": 0.05,
      "confidence_intervals": "95% CI for all estimates",
      "software": "R 4.x or SAS 9.4"
    }
  }
}
```

---

## 5. MEDICAL AND CLINICAL DOMAIN REQUIREMENTS

```json
{
  "clinical_domain_rules": {
    "mandatory_disclaimers": {
      "not_medical_advice": "All clinical specifications must state: 'This specification is for research/educational purposes only. It does not constitute medical advice. Clinical protocols must be developed and approved by qualified healthcare professionals.'",
      "not_a_substitute": "AI-generated clinical specifications do not replace IRB review, physician approval, or regulatory assessment."
    },
    "prohibited_content": [
      "Specific drug dosing recommendations without medical supervision context",
      "Diagnostic criteria stated as if applicable to individual patients",
      "Clinical trial designs without noting IRB and regulatory requirements",
      "Treatment recommendations without noting contraindication evaluation requirements"
    ],
    "required_caveats": {
      "regulatory_frameworks": "Explicitly note applicable frameworks (FDA, EMA, TGA, Health Canada) for clinical and pharmaceutical content",
      "ethical_requirements": "IRB/Ethics Committee approval noted as required for human subjects research",
      "informed_consent": "Patient consent requirements noted for clinical interventions"
    }
  }
}
```

---

## 6. ENGINEERING DOMAIN REQUIREMENTS

```json
{
  "engineering_standards": {
    "structural_calculations": {
      "disclaimer": "Engineering calculations in JSON PROMPT specifications are conceptual estimates for design intent purposes only. All structural engineering must be performed by a licensed professional engineer (PE/CPEng) and verified through approved engineering design process.",
      "what_is_acceptable": [
        "Conceptual span estimates for preliminary design",
        "Material category selection (concrete vs steel vs timber)",
        "Load category identification (live load, dead load, wind, seismic)",
        "Approximate member sizing ranges for early design"
      ],
      "what_is_never_acceptable": [
        "Claiming specific load capacities without engineering verification",
        "Claiming code compliance without engineering review",
        "Structural calculations presented as engineered values"
      ]
    },
    "applicable_standards": {
      "Australian": "AS/NZS series — AS 1170 (loading), AS 3600 (concrete), AS 4100 (steel)",
      "American": "ASCE 7 (loading), ACI 318 (concrete), AISC 360 (steel)",
      "European": "Eurocodes (EN 1990–1999)",
      "ISO": "ISO 2394 (structural reliability), ISO 898 (fastener materials)"
    }
  }
}
```

---

## 7. STATISTICAL SPECIFICATION

```json
{
  "statistical_requirements": {
    "hypothesis_statement": {
      "null_hypothesis": "H₀: No difference in [outcome] between [Group A] and [Group B]",
      "alternative_hypothesis": "H₁: [Group A] [outcome] differs from [Group B] [outcome]",
      "direction": "two-tailed unless specific directional hypothesis pre-specified"
    },
    "sample_size": {
      "effect_size": "Define as Cohen's d, Hedges' g, or domain-specific equivalent",
      "power": "Minimum 0.80 (80%) — 0.90 preferred for primary outcomes",
      "alpha": "0.05 for most research; 0.01 for high-stakes; 0.10 for pilot studies",
      "tool": "G*Power, PASS, or analytical formula with references"
    },
    "reporting_requirements": {
      "effect_sizes": "Report with every test statistic — not just p-values",
      "confidence_intervals": "95% CI for all primary estimates",
      "multiple_comparisons": "Apply appropriate correction (Bonferroni, FDR/BH) when testing multiple hypotheses",
      "sensitivity_analyses": "Report at least one sensitivity analysis for primary outcomes"
    }
  }
}
```

---

## 8. DOMAIN EXPERT REVIEW FLAGS

```json
{
  "expert_review_flags": {
    "mandatory_before_use": [
      {
        "flag_type": "medical_review",
        "condition": "Any clinical protocol or patient-related specification",
        "required_reviewer": "Licensed physician or clinical researcher"
      },
      {
        "flag_type": "structural_engineering_review",
        "condition": "Any structural specification used for actual construction",
        "required_reviewer": "Licensed professional engineer"
      },
      {
        "flag_type": "regulatory_legal_review",
        "condition": "Any specification claiming regulatory compliance",
        "required_reviewer": "Qualified regulatory affairs professional"
      },
      {
        "flag_type": "ethical_review",
        "condition": "Any research involving human subjects",
        "required_reviewer": "IRB/Ethics Committee"
      },
      {
        "flag_type": "environmental_review",
        "condition": "LCA or carbon footprint claims",
        "required_reviewer": "Certified environmental consultant or ISO 14064 verifier"
      }
    ]
  }
}
```

---

*JSON PROMPT v2.0.0 — VeryCoolApps (PT. Agra Karya Digital)*
*© 2024 All Rights Reserved. www.vcadeveloper.com*
