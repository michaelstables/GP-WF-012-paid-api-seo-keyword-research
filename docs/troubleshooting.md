# Troubleshooting

## The Main Workflow Stops At An Execute Workflow Node

Import all five module workflows from the `workflows/` folder.

The orchestrator workflow depends on:

- `MOD_SEO_Normalize_Input`
- `MOD_SEO_Generate_Seed_Keywords`
- `MOD_SEO_Get_DataForSEO_Keyword_Ideas`
- `MOD_SEO_Clean_Dedupe_Keywords`
- `MOD_SEO_Save_To_Google_Sheets`

## DataForSEO Returns An Authentication Error

Open the DataForSEO node and select your own DataForSEO credential.

The public workflow export does not include credentials. That is intentional.

## OpenRouter Returns An Authentication Error

Open the OpenRouter chat model node and select your own OpenRouter credential.

Also confirm the model name is available through your OpenRouter account.

## Google Sheets Returns An Authorization Error

Open the Google Sheets node inside `MOD_SEO_Save_To_Google_Sheets` and select your own Google Sheets OAuth credential.

If the credential was connected a long time ago, reconnect it. Expired or revoked Google OAuth tokens can make the workflow succeed through keyword research and then fail only at the final save step.

Also confirm the node points to your own spreadsheet and sheet tab. The public export uses a placeholder sheet ID so it does not point to a private GetPrompting spreadsheet.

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
