# Paid API SEO Keyword Research

This workflow kit turns a topic, niche, or seed keyword into a structured SEO keyword research report using n8n, OpenRouter, and DataForSEO.

This workflow is part of the [GetPrompting Free n8n Workflow Library](https://getprompting.com/free-n8n-workflow-library/). It is free to download and edit, but it requires paid API accounts to run the full research path.

Full tutorial: [How to Build an n8n SEO Keyword Research Workflow with Paid APIs](https://getprompting.com/n8n-seo-keyword-research-workflow-paid-apis/)

## What It Does

- Accepts a seed keyword, niche, audience, or article idea through a webhook request
- Normalizes the request into a predictable research object
- Uses an AI model through OpenRouter to expand a rough topic into better seed keywords
- Sends the seed list to DataForSEO for keyword data
- Cleans, deduplicates, and scores the keyword rows
- Returns a JSON response with keyword ideas, search volume, difficulty, CPC, intent, and opportunity scoring
- Keeps the final decision with the human writer or strategist

## Why This Exists

Free AI workflows are useful for learning structure, but some jobs are better when the workflow can pull real outside data.

SEO is one of those jobs. A model can suggest angles, but paid keyword APIs can add search volume, CPC, competition, difficulty, and SERP signals. The lesson in this workflow is not "paid APIs fix everything." The lesson is knowing when a paid data source gives the workflow enough extra signal to justify the cost.

## Output

The workflow returns a structured SEO research response with:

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

## Workflow Files

This is a modular n8n workflow kit. Import all five JSON files in the `workflows/` folder:

- `api-seo-keyword-research.json` - main webhook workflow
- `mod-seo-normalize-input.json` - normalizes the dashboard or webhook request
- `mod-seo-generate-seed-keywords.json` - expands a topic into seed keywords with OpenRouter
- `mod-seo-get-dataforseo-keyword-ideas.json` - pulls keyword ideas from DataForSEO
- `mod-seo-clean-dedupe-keywords.json` - cleans and deduplicates keyword rows

The root `workflow.json` is a convenience copy of the main webhook workflow. The full kit needs the module files too.

## Download Workflow JSON

- [Download the main workflow.json](https://raw.githubusercontent.com/michaelstables/GP-WF-012-paid-api-seo-keyword-research/main/workflow.json)
- [View the full workflow kit on GitHub](https://github.com/michaelstables/GP-WF-012-paid-api-seo-keyword-research)

## Requirements

- n8n
- DataForSEO account and n8n credential
- OpenRouter account and n8n credential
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
7. Confirm the main workflow can see the four module workflows.
8. Activate the main webhook workflow.
9. Send a test request to the webhook.
10. Review the keyword report before choosing what to write.

For more detail, see [Installation](docs/installation.md).

## Example Request

See `examples/sample-input.md` for a starter webhook payload.

## Example Output

See `examples/sample-output.md` for a shortened example of the final JSON response.

## Important Notes

The included workflow exports do not contain private API keys, OAuth tokens, password values, execution logs, or private n8n credential objects.

The workflow does include public-safe workflow IDs so the main workflow can call the bundled module workflows after import. Those IDs are used for workflow routing, not authentication.

Paid API results and costs will vary based on your accounts, request volume, location settings, and provider pricing.

## License

MIT License. Use it, remix it, and build something useful with it.
