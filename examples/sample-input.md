# Sample Input

Use this as the JSON body for a webhook test request.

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
- Start with `keyword_research` before testing any more expensive validation mode.
