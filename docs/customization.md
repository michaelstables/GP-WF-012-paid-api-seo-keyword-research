# Customization

This workflow is designed to be edited.

## Useful Places To Customize

- `MOD_SEO_Normalize_Input`: change required fields, default country, language, or audience handling.
- `MOD_SEO_Generate_Seed_Keywords`: adjust the prompt that turns a rough topic into seed keywords.
- `MOD_SEO_Get_DataForSEO_Keyword_Ideas`: change DataForSEO settings such as location, language, and result limits.
- `MOD_SEO_Clean_Dedupe_Keywords`: adjust deduplication rules and field mapping.
- `MOD_SEO_Save_To_Google_Sheets`: change the final destination, spreadsheet, sheet tab, and saved fields.
- `ORCH_SEO_Keyword_Data_Collector`: change the run order, test input, and final summary.

## Orchestration Pattern

The main workflow is the orchestrator. It does not try to do every job itself.

Instead, it calls smaller module workflows:

- normalize the input
- generate seed keywords
- pull DataForSEO keyword ideas
- clean and deduplicate rows
- save the final table

That makes the workflow easier to repair. If the keyword data looks wrong, start with the DataForSEO module. If the saved rows are going to the wrong place, start with the Google Sheets module. You do not have to untangle the whole system at once.

## Scoring Ideas

The included scoring is intentionally simple. You can tune it for your own site by changing how much weight you give to:

- search volume
- keyword difficulty
- CPC
- competition
- search intent
- backlink pressure
- topic relevance

For a newer site, lower-difficulty and clearer intent usually matter more than raw search volume.

## Output Destinations

The starter kit saves rows to Google Sheets by default. You can replace the save module with:

- Airtable
- Notion
- Obsidian through a local file workflow
- a dashboard
- a content planning queue

Keep a human review step before deciding what to publish.

## Model Choices

OpenRouter is used for the seed keyword expansion step because it makes it easy to swap models.

You can replace it with:

- OpenAI
- Claude
- Gemini
- Ollama
- another n8n-supported chat model

If you remove the AI seed expansion step, you can also run the workflow from manually provided seed keywords.
