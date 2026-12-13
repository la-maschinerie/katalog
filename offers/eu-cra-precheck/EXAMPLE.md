# Example: EU Cyber Resilience Act (CRA) Pre-Check

## Input
A commercial VPN software product, placed on the market by its manufacturer. This is the example input in the tool's input schema.
```json
{
  "answers": {
    "hasDigitalElements": true,
    "commercialActivity": true,
    "excludedCategory": "none",
    "economicOperatorRole": "manufacturer",
    "productCategory": "software",
    "importantClassISignals": ["vpn"],
    "importantClassIISignals": ["none_of_these"],
    "criticalSignals": ["none_of_these"]
  }
}
```

## Output (shortened)
```json
{
  "state": "DETERMINATE",
  "scopeResult": "in_scope",
  "productClass": "IMPORTANT_CLASS_I",
  "findingKeys": ["finding.important_class_i_detected"],
  "missingQuestionIds": [],
  "decisionTrace": [
    { "stepId": "step_out_of_scope_no_digital_elements", "matched": false, "citation": { "article": "Art. 2 Abs. 1 (Anwendungsbereich: keine direkte/indirekte Daten-/Netzwerkverbindung)" } },
    { "stepId": "step_in_scope_default", "matched": true, "citation": { "article": "Art. 6 (Pflicht zur Einhaltung Anhang I) + Art. 32 Abs. 1 (allgemeine Produkte, Konformitätsbewertung Modul A)" } },
    { "stepId": "step_class_important_i", "matched": true, "citation": { "article": "Art. 7 Abs. 1-2, Anhang III Klasse I" } },
    { "stepId": "step_class_critical", "matched": false, "citation": { "article": "Art. 8 Abs. 1-2, Anhang IV" } }
  ]
}
```
Produced on 2026-12-13 by running the rule core of the live service (`cra-evaluator@1.0.0`, rule pack `cra-eu-2024-2847` version 1) on the input above. The full `decisionTrace` lists every rule step, matched or not, each with its article. Article texts are in German notation. Same answers always give the same result. Not legal advice.
