# Prompting Techniques Used in This Toolkit

| Technique | What it is | Where used |
|---|---|---|
| Zero-shot | Instruction only, no examples | `zero_shot_summary` |
| Few-shot | Instruction + labelled examples | `few_shot_sentiment` |
| Role | "You are a ..." sets expertise and style | most templates |
| Context | Audience, goal, background | summaries, emails, resumes |
| Instructions | One clear task sentence | every template |
| Constraints | Length, tone, forbidden behaviour | every template |
| Structured output | Fixed JSON schema, "JSON only" | `json_extraction`, `ticket_classification` |

## Prompt anatomy
```
# Role  ->  # Context  ->  # Task  ->  # Constraints  ->  # Output format  ->  # Examples  ->  # Input
```
Put the variable input last so the instructions stay stable and reusable.

## Tips for reliable JSON
- State the exact schema and say "JSON only, no code fences".
- Say what to do with missing data (`null`, never guess).
- Parse defensively (`extract_json`) and validate keys.
