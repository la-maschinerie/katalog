# Example: EU AI Act & GDPR LLM Router

Customer e-mails with personal data, a local model is not good enough, data must stay in the EU. Prices are sample values, not market prices.

## Input
```json
{
  "aufgabe": "Example: summarise customer e-mails",
  "loesbarMitCode": "nein",
  "personenbezogeneDaten": true,
  "rechtsgrundlageGeklaert": true,
  "auftragsverarbeitungsvertragEU": true,
  "datenRegion": "EU_ONLY",
  "menge": {
    "eingabeTokens": 200000,
    "ausgabeTokens": 40000
  },
  "lokal": {
    "modellReicht": false
  },
  "euApi": {
    "eingabeEurProMillionToken": 1,
    "ausgabeEurProMillionToken": 3,
    "stand": "SAMPLE VALUE, not a real price",
    "quelle": "enter your own price page"
  },
  "budget": {
    "auftragEur": 5
  }
}
```

## Result (shortened)
Generated on 2026-12-12 with rule set 1.0.0. Explanation sentences are German in version 1.0.
```json
{
  "urteil": "ROUTE_EU_API",
  "gewaehlteRoute": "EU_API",
  "gesamtkostenEur": 0.32,
  "begruendung": [
    "Günstigste zulässige Route: EU_API mit 0.32 EUR."
  ],
  "regelbezug": [
    {
      "regelId": "R-DSGVO-DRITTLAND",
      "quelle": "Verordnung (EU) 2016/679",
      "bezug": "Art. 44 bis 46 (Übermittlung in Drittländer nur mit Garantien)"
    },
    {
      "regelId": "R-INTERN-DATENREGION",
      "quelle": "Interne Regel von La Maschinerie (Kostenlimit vor KI-Aufgaben, LM-AUTO-05)",
      "bezug": "Vorgabe des Auftraggebers: Daten bleiben in der EU"
    }
  ],
  "routen": [
    {
      "route": "EU_API",
      "zulaessig": true,
      "kostenEur": 0.32,
      "kostenzeilen": [
        {
          "posten": "Eingabe-Token",
          "eur": 0.2
        },
        {
          "posten": "Ausgabe-Token",
          "eur": 0.12
        }
      ],
      "ausschlussgruende": []
    }
  ]
}
```
