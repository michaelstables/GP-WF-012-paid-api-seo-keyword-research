# Installation

## Requirements

- n8n
- DataForSEO account
- OpenRouter account
- Google Sheets account
- DataForSEO n8n community node

This workflow uses paid API services. It is free to download, but it is not a free-to-run workflow unless your provider accounts include free credits.

## Import The Workflow Kit

Import every file in the `workflows/` folder:

1. `mod-seo-normalize-input.json`
2. `mod-seo-generate-seed-keywords.json`
3. `mod-seo-get-dataforseo-keyword-ideas.json`
4. `mod-seo-clean-dedupe-keywords.json`
5. `mod-seo-save-to-google-sheets.json`
6. `orch-seo-keyword-data-collector.json`

The orchestrator workflow calls the five module workflows. If you import only `workflow.json`, the research run will stop at the first missing module.

The root `workflow.json` is a convenience copy of `orch-seo-keyword-data-collector.json`.

## Set Up Credentials

Create these credentials inside your own n8n instance:

- OpenRouter API credential
- DataForSEO API credential
- Google Sheets OAuth credential

Then open the imported nodes that use those services and select your credentials.

The public workflow export does not include private credential references or secret values.

## Configure Google Sheets

Open `MOD_SEO_Save_To_Google_Sheets`, select your Google Sheets credential, and choose the spreadsheet where you want the keyword rows saved.

The package uses a placeholder sheet ID. That is intentional. The public export should not point to a private spreadsheet.

## Run The Main Workflow

Run:

```txt
ORCH_SEO_Keyword_Data_Collector
```

Start with the default test input, then edit `Set_User_Input` when you are ready to research your own topic.

After the run completes, the workflow should save clean keyword rows to Google Sheets and return a short run summary.

## Cost Control

Start with one narrow seed keyword.

Before using this workflow heavily, check:

- DataForSEO request pricing
- OpenRouter model pricing
- Google Sheets save destination
- location and language settings
- number of seed keywords generated
- whether confidence mode is enabled

The safest first run is a small test with one topic and one audience.
