# CRA Rule Check: EU Cyber Resilience Act pre-check for agents

A rule-based pre-check for the EU Cyber Resilience Act (Regulation (EU) 2024/2847). It answers whether a product is in scope, which product class applies and which vulnerability-handling evidence is missing, and names the article for every step. There is no language model inside: the same answers always give the same result. Not legal advice.

- Apify actor: `lamaschinerie/cra-rule-check-mcp` · https://apify.com/lamaschinerie/cra-rule-check-mcp
- Price: 0.10 USD per assessment (`cra_assess`). `cra_list_rule_packs` and `cra_get_questions` are not charged.
- Setup and token: [getting-started.md](getting-started.md)

## Tools
| Tool | What it does |
|---|---|
| `cra_list_rule_packs` | Lists the rule packs: `classification` and `documentation`. |
| `cra_get_questions` | Lists the question ids and allowed answers of one rule pack. |
| `cra_assess` | Evaluates your answers against a rule pack and returns the result with its decision trace. |

Call `cra_get_questions` first, so your agent asks the user only the questions the rule pack needs.

## Use it as a normal actor run
The input names the tool, the rule pack and the answers:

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

```bash
curl -s -X POST \
  "https://api.apify.com/v2/acts/lamaschinerie~cra-rule-check-mcp/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @answers.json
```

Result for the input above (shortened):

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

| Field | Meaning |
|---|---|
| `state` | `DETERMINATE`: all required questions answered, no contradictions. `INCOMPLETE_INPUT`: required questions are unanswered. `CONTRADICTORY_INPUT`: the answers contradict each other. Scope and class are only given for `DETERMINATE`. |
| `scopeResult` | Whether the product falls under the CRA. |
| `productClass` | The product class, for example `STANDARD`. |
| `missingQuestions` | Questions that still need an answer before a result is possible. |
| `decisionTrace` | Every rule step, matched or not, each with its article. |

## Use it as an MCP server
The actor also runs as a remote MCP server under the path `/mcp` (Streamable HTTP with plain JSON replies; methods `initialize`, `ping`, `tools/list`, `tools/call`). Your Apify token goes into the `Authorization` header:

```json
{
  "mcpServers": {
    "cra-rule-check": {
      "type": "http",
      "url": "https://lamaschinerie--cra-rule-check-mcp.apify.actor/mcp",
      "headers": { "Authorization": "Bearer ${APIFY_TOKEN}" }
    }
  }
}
```

Without a valid token the server answers `HTTP 401`. The agent then sees the three tools above and calls them like any other MCP tool.

## Example: ask the questions, then assess (JavaScript)
```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const actor = client.actor('lamaschinerie/cra-rule-check-mcp');

async function runTool(input) {
  const run = await actor.call(input);
  const { items } = await client.dataset(run.defaultDatasetId).listItems();
  return items[0];
}

// 1. Which questions does the classification rule pack need?
const questions = await runTool({ tool: 'cra_get_questions', rulePack: 'classification' });
console.log(questions);

// 2. Assess the answers you collected.
const result = await runTool({
  tool: 'cra_assess',
  rulePack: 'classification',
  answers: {
    hasDigitalElements: true,
    commercialActivity: true,
    excludedCategory: 'none',
    economicOperatorRole: 'manufacturer',
    productCategory: 'software',
    importantClassISignals: ['none_of_these'],
    importantClassIISignals: ['none_of_these'],
    criticalSignals: ['none_of_these'],
  },
});

if (result.state !== 'DETERMINATE') {
  console.log('Still needed:', result.missingQuestions);
} else {
  console.log(result.scopeResult, result.productClass);
}
```

## Notes
- The result is a structured pre-check based on fixed rules, not legal advice. Show the `decisionTrace` with its articles to the user, so they can check each step.
- Test record: [offers/cra-rule-check-mcp](../offers/cra-rule-check-mcp).
