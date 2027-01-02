---
title: Open Facilitation Library
---

Open standards for AI-assisted facilitation and deliberative democracy: portable method specs, plus the research and reference behind them — all open source.

[Project website → openfac.org](https://openfac.org/)

## Seminars

The OFL seminar series brings together experts in facilitation, deliberative democracy, and AI-assisted dialogue.

[[knowledge-base/seminars/index|Browse all seminars]] | Recent: [[knowledge-base/seminars/jorim-dembrane|Jorim Theuns]], [[knowledge-base/seminars/cecile-green|Cecile Green]], [[knowledge-base/seminars/andy-paice|Andy Paice]], [[knowledge-base/seminars/alice-siu|Alice Siu]], [[knowledge-base/seminars/jigsaw|Jigsaw]], [[knowledge-base/seminars/martin-carcasson|Martin Carcasson]]

## Research

Key papers and research topics supporting OFL development.

| Paper | Description |
|-------|-------------|
| [[knowledge-base/research/WHoW-Framework\|WHoW Framework]] | Cross-domain moderation analysis (Chen et al. 2024) |
| [[knowledge-base/research/fora-corpus\|Fora Corpus]] | 262 facilitated dialogues from MIT (Schroeder et al. 2024) |
| [[knowledge-base/research/agent-facilitates-crowd-discussion\|D-agree Platform]] | Automated facilitation agent at crowd scale (Ito et al. 2022) |
| [[knowledge-base/research/jigsaw-facilitation-ai-era\|Facilitation in the AI Era]] | Ethnographic study of 22 expert facilitators (Jigsaw 2025) |
| [[knowledge-base/research/cueing-the-crowd\|Cueing the Crowd]] | LLM conversational cues for brainstorming (Rayan et al. 2025) |
| [[knowledge-base/research/evaluation-facilitation-llm-era\|LLM Facilitation Survey]] | Comprehensive survey on LLM-based facilitation (Korre et al. 2025) |
| [[knowledge-base/research/generative-social-choice\|Generative Social Choice]] | LLM-augmented democratic processes (Fish et al. 2025) |
| [[knowledge-base/research/ai-moderation-chatbots\|AI Moderation Chatbots]] | AI moderation and chatbot facilitation |
| [[knowledge-base/research/convokit-datasets\|ConvoKit Datasets]] | Datasets for facilitation research |

**More:** [[knowledge-base/research/bringing-everyone-to-table|LLM vs Human Facilitation]] | [[knowledge-base/research/facilitation-techniques|Techniques]] | [[knowledge-base/research/deliberative-mini-publics|Mini-Publics]] | [[knowledge-base/research/storytelling-deliberation|Storytelling]]

[[knowledge-base/research/index|Browse all research →]]

## Knowledge Base

Core concepts and definitions shared across OFL projects.

- [[knowledge-base/glossary\|Glossary]] - Term definitions
- [[knowledge-base/conversation-types\|Conversation Types]] - Deliberative, generative, transformative
- [[knowledge-base/ai-facilitation-approaches\|AI Facilitation Approaches]] - Fine-tuning vs inference-time
- [[knowledge-base/teardowns\|Teardowns]] - How many platforms orchestrate AI facilitation agents

## Architecture

OFL's core artifact is the **method spec**: a portable, forkable definition of a facilitation method that any capable runtime can execute (Harmonica is the reference implementation). Each method spec has two halves:

- **A protocol** — the method itself, as a forkable spec: its stages, roles, facilitator prompts, and what carries between them. Fork it, adapt it, run it on any capable runtime.
- **Evals** — how you know it ran well: rubrics scored against the conversation, interoperable with [weval](https://weval.org)'s open eval format.

Seventeen methods are published in the [method-specs registry](https://github.com/Open-Facilitation-Library/method-specs); browse them under [[method-specs/protocols/index|protocols]].

The rest of the library is the research and reference these specs draw on — abstract **patterns** (facilitation methodologies described with the Why-How-Who framework) and **teardowns** (how many real platforms orchestrate AI facilitation agents today).

## A standard owned by facilitators

Good facilitation has to be defined by the people who facilitate. OFL is built so the definition they produce, the evaluations and the knowledge, stays a shared resource they own and govern, closer to a data cooperative than to data a platform extracts. The specs also map to the field rather than walling it off: each one cross-maps to [Group Works](https://groupworksdeck.org/) patterns and [IAF](https://iaf-world.org/) competencies.

[[the-standard|How the standard is owned and governed →]]

## Evaluation

Every method spec is paired with evals: per-stage, per-method rubrics scored against real conversation turns, so "good facilitation" is inspectable and measurable by the method's own logic rather than assumed. Interoperable with [weval](https://weval.org)'s open format.

- [[evals/index|Evaluation frameworks]]: how the per-stage evals work, and how the criteria stay honest
- [[evals/why-how-who-framework|Why-How-Who framework]]: a research lens for comparing methods across traditions

[[evals/index|Browse evaluation →]]

## Support

**[Donate on Giveth](https://giveth.io/project/open-facilitation-library)** — Help fund research, development, and community building.

## Contributing

1. Add research summaries
2. Propose evaluation criteria
3. Submit pull requests with documentation
