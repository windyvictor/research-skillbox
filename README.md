# Research Skillbox

**English | [中文](./README.cn.md)**

> A collection of 12 AI Agent Skills built around the full research workflow, academic career development, and general-purpose thinking.

Together they cover a practical loop: **read papers → think through problems → do research → write papers → apply for funding → build a knowledge base**. The collection also includes graduate-career guidance, Chinese official-document writing, clear explanation, and a general thinking toolkit.

Each Skill is a reusable professional workflow written for an AI Agent. It defines when to trigger, what evidence to require, what process to follow, and how to tell whether the task is complete. The aim is to replace improvised prompting with traceable, actionable methods.

## Important status notice

> [!IMPORTANT]
> This repository is a **navigation hub, not an installable Skill bundle**. The old monorepo files have been removed from the current branch. Always use the standalone repositories below for the latest versions, installation instructions, issues, and contributions. The former bundle remains recoverable from Git history.

The original `research-skillbox` monorepo was split into 11 standalone repositories on **November 3, 2026**. [research-blue-team](https://github.com/windyvictor/research-blue-team) was published later, after that split, and is included in the current directory. The earlier `paper-deep-reading` Skill has been replaced by [research-paper-reading](https://github.com/windyvictor/research-paper-reading), which merges broad and deep reading into one Skill. On **December 30, 2026**, `academic-deai-writing` was merged into [writing-research-papers](https://github.com/windyvictor/writing-research-papers) and its repository was retired, and `socratic-reading` was renamed [socratic-book-reading](https://github.com/windyvictor/socratic-book-reading). Card review was split out of [zettelkasten-notes](https://github.com/windyvictor/zettelkasten-notes) into the new [zettelkasten-review](https://github.com/windyvictor/zettelkasten-review). Each Skill now has its own release history, bilingual README, tests or evaluation cases where applicable, and installation entry point.

The former `ai-research-methodology` Skill is no longer maintained as a separate entry point. Its useful material has been integrated into the relevant reading, writing, grant, research, and career Skills.

## Current standalone Skills

| Skill | Purpose |
|---|---|
| [ai-gongwen-writing](https://github.com/windyvictor/ai-gongwen-writing) | Draft and revise Chinese official documents and workplace writing by genre, audience, and action goal. |
| [clear-explainer](https://github.com/windyvictor/clear-explainer) | Diagnose comprehension barriers and explain concepts through text, diagrams, interactive pages, or video. |
| [graduate-research-career](https://github.com/windyvictor/graduate-research-career) | Provide actionable guidance for graduate research, advisor collaboration, publishing, and academic careers. |
| [grant-proposal-ai](https://github.com/windyvictor/grant-proposal-ai) | Plan and write evidence-grounded grant proposals under current program requirements. |
| [modern-thinking-toolkit](https://github.com/windyvictor/modern-thinking-toolkit) | Apply a small set of suitable models to complex decisions, systems, games, learning, and critical thinking. |
| [research-paper-reading](https://github.com/windyvictor/research-paper-reading) | Read academic papers broadly or closely: explain the method, check proofs and experiments, and identify research gaps and directions. |
| [research-blue-team](https://github.com/windyvictor/research-blue-team) | Challenge the claims that decide the work — an idea, an experiment, a proof, a paper, a grant — and calibrate every objection by whether it would change a decision. |
| [research-copilot](https://github.com/windyvictor/research-copilot) | Collaborate rigorously on proofs, research design, algorithms, experiments, novelty, and reproducibility. |
| [socratic-book-reading](https://github.com/windyvictor/socratic-book-reading) | Use Socratic questioning and analytical reading for books, including single chapters and textbooks. |
| [writing-research-papers](https://github.com/windyvictor/writing-research-papers) | Write and revise research papers, literature reviews, submissions, and reviewer responses from traceable evidence, and clean up formulaic prose without changing the science. |
| [zettelkasten-notes](https://github.com/windyvictor/zettelkasten-notes) | Turn reading and ideas into reusable, connected notes that support future writing. |
| [zettelkasten-review](https://github.com/windyvictor/zettelkasten-review) | Check draft cards against their sources and pass on only the ones that need the user's judgment. |

## Choose a Skill by scenario

| I want to… | Start with |
|---|---|
| Read papers broadly or closely, check proofs and experiments, or decide which paper deserves a close read | [research-paper-reading](https://github.com/windyvictor/research-paper-reading) |
| Write a paper, literature review, submission, or reviewer response | [writing-research-papers](https://github.com/windyvictor/writing-research-papers) |
| Remove formulaic AI-style prose without changing scientific meaning | [writing-research-papers](https://github.com/windyvictor/writing-research-papers) |
| Work on a proof, research idea, algorithm, experiment, novelty claim, or reproduction | [research-copilot](https://github.com/windyvictor/research-copilot) |
| Challenge the deciding claims in an idea, experiment, proof, paper, or grant | [research-blue-team](https://github.com/windyvictor/research-blue-team) |
| Prepare a grant or project proposal | [grant-proposal-ai](https://github.com/windyvictor/grant-proposal-ai) |
| Turn reading and ideas into a durable knowledge system | [zettelkasten-notes](https://github.com/windyvictor/zettelkasten-notes) |
| Review draft cards or work through a backlog of AI-written drafts | [zettelkasten-review](https://github.com/windyvictor/zettelkasten-review) |
| Read a book through inspectional, analytical, or syntopical reading | [socratic-book-reading](https://github.com/windyvictor/socratic-book-reading) |
| Navigate graduate research, advisor collaboration, publishing, or academic careers | [graduate-research-career](https://github.com/windyvictor/graduate-research-career) |
| Explain a difficult concept, mechanism, or process clearly | [clear-explainer](https://github.com/windyvictor/clear-explainer) |
| Draft Chinese official documents or workplace materials | [ai-gongwen-writing](https://github.com/windyvictor/ai-gongwen-writing) |
| Analyse a complex decision, system, game, or learning problem | [modern-thinking-toolkit](https://github.com/windyvictor/modern-thinking-toolkit) |

## Example workflows

- **From papers to a literature review:** `research-paper-reading` → `zettelkasten-notes` → `writing-research-papers`
- **From a research idea to a grant proposal:** `research-copilot` → `research-blue-team` → `grant-proposal-ai` → `writing-research-papers`
- **From a book to reusable writing material:** `socratic-book-reading` → `zettelkasten-notes` → `writing-research-papers`
- **From a technical result to a clear presentation:** `research-copilot` or `research-paper-reading` → `clear-explainer`
- **Before standing by a paper or grant claim:** `writing-research-papers` or `grant-proposal-ai` → `research-blue-team`

## Which repository should I use?

- To install or update a Skill, clone its standalone repository.
- To report a Skill-specific problem or propose a change, open an issue in that Skill's repository.
- Use this repository as a stable directory and historical record.

```bash
git clone https://github.com/windyvictor/research-paper-reading.git
```

Replace `research-paper-reading` with the Skill you need. See each repository's README for platform-specific installation and usage.

Thank you for visiting and starring this project. This public hub preserves the collection's identity and history while the 12 Skills continue to evolve independently.

## License and historical material

The existing license and third-party notices continue to apply to the legacy snapshot in this repository. Each standalone repository contains its own license and source notes; consult that repository before reuse or redistribution.
