# AI Productivity Toolkit

Reusable prompt templates and workflows for summarization, email, resume improvement,
coding/debugging and research, plus a small testing harness that produces a report.

Built for **Module 02: Prompt Engineering & AI Productivity**.

## Objectives covered
| Objective | Where |
|---|---|
| Zero-shot, few-shot, roles, context, instructions, constraints | `toolkit/templates.py`, `docs/prompt_techniques.md` |
| Structured outputs (JSON), summarization, classification, generation | `json_extraction`, `ticket_classification`, `summarization_bullets`, `content_generation` |
| AI-assisted coding and debugging | `code_debugger`, `code_reviewer`, `docs/ai_assisted_coding.md` |
| Reusable templates and testing reports | `evaluation/`, `reports/test_report.md` |
| AI Productivity Toolkit | `toolkit/workflows.py`, `toolkit/cli.py` |

## Quick start
```bash
git clone <your-repo-url> && cd ai-productivity-toolkit
pip install -r requirements.txt
python -m toolkit.cli list
python -m toolkit.cli run email_writer \
  --var goal="Request a two-day extension" --var recipient="Prof. Khan" \
  --var key_points="ill last week; 80% done" --show-prompt     # dry-run by default
```

### Live model calls
```bash
pip install anthropic            # or: pip install openai
export ANTHROPIC_API_KEY=...     # or OPENAI_API_KEY
export TOOLKIT_PROVIDER=anthropic
python -m toolkit.cli run zero_shot_summary --file text=article.txt
```

### Python
```python
from toolkit import LLMClient
from toolkit.workflows import summarize, write_email, debug_code

client = LLMClient("anthropic")
print(summarize("Long report text...", client, audience="my manager"))
```

## Templates
| Name | Category | Technique |
|---|---|---|
| `zero_shot_summary` | summarization | zero-shot |
| `summarization_bullets` | summarization | role + context |
| `few_shot_sentiment` | classification | few-shot |
| `ticket_classification` | classification | JSON output |
| `json_extraction` | extraction | JSON output |
| `content_generation` | generation | role + constraints |
| `email_writer` | generation | role + constraints |
| `resume_improver` | generation | role + constraints |
| `code_debugger` | coding | role + constraints |
| `code_reviewer` | coding | role + constraints |
| `research_assistant` | research | role + constraints |

## Testing
```bash
pytest                                   # unit tests (no API key needed)
python -m evaluation.evaluate            # prompt checks, dry-run report
TOOLKIT_PROVIDER=anthropic python -m evaluation.evaluate   # full report with output checks
```
The report is written to `reports/test_report.md`. In dry-run mode output checks are marked
SKIPPED; run with a real provider to validate model outputs (JSON validity, required keys,
length limits, required sections).

## Project layout
```
toolkit/      templates, LLM client, workflows, CLI
evaluation/   test cases + evaluation harness
reports/      generated testing report
tests/        pytest suite
docs/         technique notes and a worked debugging example
```

## License
MIT
