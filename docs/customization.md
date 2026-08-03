# Customization

This workflow is designed to be edited.

## Useful Places To Customize

- `MOD_SEO_Normalize_Input`: change required fields, default country, language, or audience handling.
- `MOD_SEO_Generate_Seed_Keywords`: adjust the prompt that turns a rough topic into seed keywords.
- `MOD_SEO_Get_DataForSEO_Keyword_Ideas`: change DataForSEO settings such as location, language, and result limits.
- `MOD_SEO_Clean_Dedupe_Keywords`: adjust deduplication rules and field mapping.
- `API_SEO_Keyword_Research`: change the final scoring logic and response shape.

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

The starter kit returns JSON to the webhook caller. You can add final steps that save the report to:

- Google Sheets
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
