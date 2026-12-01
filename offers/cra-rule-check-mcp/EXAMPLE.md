# Example: CRA Rule Check

## Input
The example input of the listing: a commercial software product with digital elements, sold by its manufacturer, no signals for a higher product class.
```json
{
  "tool": "cra_assess",
  "rulePack": "classification",
  "answers": {
    "hasDigitalElements": true,
    "commercialActivity": true,
    "excludedCategory": "none",
    "economicOperatorRole": "manufacturer",
    "productCategory": "software",
    "importantClassISignals": ["none_of_these"],
    "importantClassIISignals": ["none_of_these"],
    "criticalSignals": ["none_of_these"]
  }
}
```
Other tools: `cra_get_questions` lists the question ids and allowed answers of a rule pack, `cra_list_rule_packs` lists the rule packs (`classification`, `documentation`).

## Output (shortened)
```json
{
  "rulePack": { "name": "classification", "key": "cra-eu-2024-2847", "version": 1, "legalBasis": "Regulation (EU) 2024/2847 (Cyber Resilience Act)" },
  "evaluatorVersion": "cra-evaluator@1.0.0",
  "state": "DETERMINATE",
  "scopeResult": "in_scope",
  "productClass": "STANDARD",
  "findings": [],
  "missingQuestions": [],
  "decisionTrace": [
    { "stepId": "step_out_of_scope_no_digital_elements", "matched": false, "citation": { "article": "Art. 2 para. 1 (scope: no direct or indirect data/network connection)" } },
    { "stepId": "step_in_scope_default", "matched": true, "citation": { "article": "Art. 6 (compliance with Annex I) + Art. 32 para. 1 (general products, conformity assessment module A)" } }
  ]
}
```
Produced on 2026-12-01 by running the rule engine (`cra-evaluator@1.0.0`) on the input above. The full `decisionTrace` lists every rule step, matched or not, each with its article. Same answers always give the same result. Not legal advice.
