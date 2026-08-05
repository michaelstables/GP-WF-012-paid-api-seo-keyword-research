# Paid API SEO Keyword Research

This workflow kit turns a topic, niche, or seed keyword into a structured SEO keyword research report using n8n, OpenRouter, DataForSEO, and Google Sheets.

This workflow is part of the [GetPrompting Free n8n Workflow Library](https://getprompting.com/free-n8n-workflow-library/). It is free to download and edit, but it requires paid API accounts to run the full research path.

Full tutorial: [How to Build an n8n SEO Keyword Research Workflow with Paid APIs](https://getprompting.com/n8n-seo-keyword-research-workflow-paid-apis/)

## What It Does

- Accepts a seed keyword, niche, audience, or article idea through a manual orchestrator workflow
- Normalizes the request into a predictable research object
- Uses an AI model through OpenRouter to expand a rough topic into better seed keywords
- Sends the seed list to DataForSEO for keyword data
- Cleans, deduplicates, and scores the keyword rows
- Saves the clean keyword rows into Google Sheets
- Builds a run summary with keyword count, total search volume, and sample keyword ideas
- Keeps the final decision with the human writer or strategist

## Why This Exists

Free AI workflows are useful for learning structure, but some jobs are better when the workflow can pull real outside data.

SEO is one of those jobs. A model can suggest angles, but paid keyword APIs can add search volume, CPC, competition, difficulty, and SERP signals. The lesson in this workflow is not "paid APIs fix everything." The lesson is knowing when a paid data source gives the workflow enough extra signal to justify the cost.

## Output

The workflow saves a structured keyword table and returns a run summary with:

- run status
- normalized research request
- source seed keywords
- keyword rows
- search volume
- keyword difficulty
- CPC
- competition level
- search intent
- opportunity score
- confidence summary
- total search volume
- Google Sheets save status

## Workflow Files

This is a modular n8n workflow kit. Import all six JSON files in the `workflows/` folder:

- `orch-seo-keyword-data-collector.json` - main orchestrator workflow
- `mod-seo-normalize-input.json` - normalizes the starting research request
- `mod-seo-generate-seed-keywords.json` - expands a topic into seed keywords with OpenRouter
- `mod-seo-get-dataforseo-keyword-ideas.json` - pulls keyword ideas from DataForSEO
- `mod-seo-clean-dedupe-keywords.json` - cleans and deduplicates keyword rows
- `mod-seo-save-to-google-sheets.json` - saves the clean keyword rows to Google Sheets

The root `workflow.json` is a convenience copy of the main orchestrator workflow. The full kit needs the module files too.

## Why This Workflow Has More Modules

Most beginner GetPrompting workflows are intentionally small. This one is different because it teaches orchestration.

An orchestrator workflow is the workflow that controls the run. It prepares the input, calls smaller module workflows in order, passes data between them, and returns the final summary. The modules do the focused work.

That structure is useful here because SEO research has several jobs that should stay separate:

- one module cleans the input
- one module expands seed keywords
- one module talks to DataForSEO
- one module cleans the returned keyword rows
- one module saves the final rows

Keeping those jobs separate makes the workflow easier to test, replace, and extend. If you want to swap OpenRouter for another model provider, you edit the seed keyword module. If you want to save into Airtable instead of Google Sheets, you edit the save module. The orchestrator stays readable.

## Download Workflow JSON

- [Download the main workflow.json](https://raw.githubusercontent.com/michaelstables/GP-WF-012-paid-api-seo-keyword-research/main/workflow.json)
- [View the full workflow kit on GitHub](https://github.com/michaelstables/GP-WF-012-paid-api-seo-keyword-research)

## Requirements

- n8n
- DataForSEO account and n8n credential
- OpenRouter account and n8n credential
- Google Sheets account and n8n credential
- The DataForSEO n8n community node installed
- Basic comfort importing multiple workflows into n8n

This workflow will not run as-is without your own paid API credentials.

## Quick Start

1. Download or clone this repository.
2. Install the DataForSEO n8n community node if your n8n instance does not already have it.
3. Import every JSON file from the `workflows/` folder into n8n.
4. Create your own OpenRouter credential in n8n.
5. Create your own DataForSEO credential in n8n.
6. Open the OpenRouter and DataForSEO nodes and select your credentials.
7. Open the Google Sheets module and choose your target spreadsheet and sheet tab.
8. Confirm the orchestrator workflow can see the five module workflows.
9. Run the orchestrator workflow.
10. Review the saved keyword rows before choosing what to write.

For more detail, see [Installation](docs/installation.md).

## Example Request

See `examples/sample-input.md` for a starter orchestrator input.

## Example Output

See `examples/sample-output.md` for a shortened example of the final JSON response.

## Important Notes

The included workflow exports do not contain private API keys, OAuth tokens, password values, execution logs, or private n8n credential objects.

The workflow does include public-safe workflow IDs so the orchestrator can call the bundled module workflows after import. Those IDs are used for workflow routing, not authentication.

Paid API results and costs will vary based on your accounts, request volume, location settings, and provider pricing.

## License

MIT License. Use it, remix it, and build something useful with it.
