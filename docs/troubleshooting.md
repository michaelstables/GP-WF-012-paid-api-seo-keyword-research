# Troubleshooting

## The Main Workflow Stops At An Execute Workflow Node

Import all four module workflows from the `workflows/` folder.

The main workflow depends on:

- `MOD_SEO_Normalize_Input`
- `MOD_SEO_Generate_Seed_Keywords`
- `MOD_SEO_Get_DataForSEO_Keyword_Ideas`
- `MOD_SEO_Clean_Dedupe_Keywords`

## DataForSEO Returns An Authentication Error

Open the DataForSEO node and select your own DataForSEO credential.

The public workflow export does not include credentials. That is intentional.

## OpenRouter Returns An Authentication Error

Open the OpenRouter chat model node and select your own OpenRouter credential.

Also confirm the model name is available through your OpenRouter account.

## The Workflow Returns Too Many Keywords

Lower the seed keyword count or adjust the DataForSEO result limits.

For article planning, a smaller set of relevant keywords is usually more useful than a large spreadsheet of loosely related terms.

## The Keywords Look Off Topic

Tighten the input fields:

- Use a narrower seed keyword.
- Add a specific audience.
- State the content goal.
- Remove broad words that can drift into unrelated SERPs.

The cleaner the input, the better the paid API data becomes.

## The Workflow Costs More Than Expected

Run one small test before using broad seed lists.

Check the pricing pages for your own provider accounts and keep confidence or SERP expansion modes capped until you know your cost per run.
