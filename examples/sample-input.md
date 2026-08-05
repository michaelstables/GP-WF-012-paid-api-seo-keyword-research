# Sample Input

Use this shape when editing the `Set_User_Input` node in the orchestrator workflow.

```json
{
  "niche_or_seed_keyword": "AI workflow preflight checklist",
  "audience": "solo creators and small business owners building practical AI workflows",
  "content_goal": "Find article topics that have clear search intent and can support a practical tutorial",
  "location_code": 2840,
  "language_code": "en",
  "research_mode": "keyword_research",
  "confidence_top_n": 10
}
```

## Notes

- `location_code: 2840` is the United States in many DataForSEO endpoints.
- `language_code: en` requests English keyword data.
- Start with one narrow topic before testing broader seed ideas.
- The orchestrator passes this input into the module workflows in order.
