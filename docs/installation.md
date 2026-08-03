# Installation

## Requirements

- n8n
- DataForSEO account
- OpenRouter account
- DataForSEO n8n community node

This workflow uses paid API services. It is free to download, but it is not a free-to-run workflow unless your provider accounts include free credits.

## Import The Workflow Kit

Import every file in the `workflows/` folder:

1. `mod-seo-normalize-input.json`
2. `mod-seo-generate-seed-keywords.json`
3. `mod-seo-get-dataforseo-keyword-ideas.json`
4. `mod-seo-clean-dedupe-keywords.json`
5. `api-seo-keyword-research.json`

The main workflow calls the four module workflows. If you import only `workflow.json`, the webhook will not complete the full research run.

## Set Up Credentials

Create these credentials inside your own n8n instance:

- OpenRouter API credential
- DataForSEO API credential

Then open the imported nodes that use those services and select your credentials.

The public workflow export does not include private credential references or secret values.

## Activate The Main Workflow

Activate:

```txt
API_SEO_Keyword_Research
```

The webhook path is:

```txt
/seo-keyword-research
```

Your full webhook URL depends on your n8n install. A local test URL may look like:

```txt
http://localhost:5678/webhook/seo-keyword-research
```

## Test Request

Send a JSON body like the one in `examples/sample-input.md`.

After the run completes, the webhook should return a JSON report with keyword rows, scoring, and a short summary.

## Cost Control

Start with one narrow seed keyword.

Before using this workflow heavily, check:

- DataForSEO request pricing
- OpenRouter model pricing
- location and language settings
- number of seed keywords generated
- whether confidence mode is enabled

The safest first run is a small test with one topic and one audience.
