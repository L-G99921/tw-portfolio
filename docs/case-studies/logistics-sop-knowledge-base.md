---
id: logistics-sop-knowledge-base
title: "Case study: rebuilding an SOP knowledge base with AI tooling"
description: "How I restructure standard operating procedures for a global logistics company into modular articles, and the AI tooling the documentation team uses to do it. Client details are anonymized."
sidebar_label: SOP knowledge base for logistics
tags: [case-study, explanation, knowledge-base, sop, ai-tooling]
---

# Case study: rebuilding an SOP knowledge base with AI tooling

| | |
|---|---|
| **Client** | A global logistics company (anonymized) |
| **Role** | Technical Writer and AI Workflow Specialist, contract |
| **Dates** | February 2026 to present |
| **Methods and tools** | Diátaxis, Google developer documentation style guide, a knowledge base platform, Jira, Whimsical, Claude and Claude Code, Python |

:::note
This page describes how I work, not the client's content. The client, its customers, program names, procedures, internal figures, and the tooling itself stay private.
:::

## The problem

The operations teams worked from standard operating procedures (SOPs) kept in long PDF and Word files, often one file per country or per role, with the same rules copied into several places.

Finding one step meant opening a long file, and a rule change had to be made in every copy. The knowledge base was also going to feed AI search, which retrieves poorly from long, repetitive documents.

## What I did

### Turned monolithic SOPs into modular articles

I migrate SOPs into the knowledge base and restructure them on the way in. I've done this for more than 10 operational programs.

- **One article, one job.** Following [Diátaxis](/docs/methodology), each article is a procedure for one process stage or one role, not a whole manual.
- **Shared content stays shared.** When several country guides repeat the same rules, I consolidate them into articles organized by process stage, and move the repeated rules into one shared standards article.
- **Every statement has a source.** Each sentence traces back to the source SOP, a recorded review session, or written feedback from a subject matter expert. When two sources disagree, the conflict goes to the expert, not into the article.

### Wrote procedures from recordings

Some processes had no written SOP, only recorded walkthroughs. For one program, I wrote more than 25 work instructions from review sessions with several roles. I checked each step against the video frame by frame, using ffmpeg to pull stills and the transcript to confirm the wording.

When a procedure lives in a PDF full of screenshots, a script extracts the images, matches each one to its step, and embeds it with a persistent URL, so the images don't break when the source file moves.

### Built the navigation and the diagrams

I build an overview page for each program that links its articles in the order an operator uses them. I draw the process flows as swimlane diagrams in Whimsical, one lane per team, so a reader can see where their work starts and ends.

## The AI tooling

The documentation team writes with Claude, and I maintain the tooling that makes its output follow the team's rules. The tooling isn't mine to share, so this section describes what it does, not how it's built.

### Shared Claude skills

A skill is a set of instructions and scripts that Claude loads for one kind of task. I maintain the team's catalog of more than 13 skills, which every technical writer on the team uses, with a versioned master copy and a changelog.

The skills cover the main tasks of the job:

- Writing work instructions from recordings
- Writing and reviewing knowledge base articles
- Auditing an article against the style guide and its source SOP
- Migrating PDF and Word files, including image extraction

Python checks run alongside the skills and catch what a model misses, such as broken structure or images without alt text.

### Keeping the knowledge base healthy

Using the knowledge base platform's API and Claude Code, I led a cleanup of the files behind the articles: duplicates, broken links, and missing alt text. Nothing moved without a pilot first, and every batch move was logged. A weekly report-only check now catches new problems without changing anything.

### Testing for AI search

I ran a retrieval-quality test of the knowledge base for AI search. It surfaced content gaps, duplicate articles, and articles that split badly into the chunks the search tool retrieves.

## Quality and project work

- **Jira:** I run documentation epics and stories end to end, including backlog cleanups that map stories to the real structure of the knowledge base.
- **Peer review:** I review colleagues' articles against the team's conventions.
- **Traceability:** Decisions with implementation managers and operations, account management, and warehouse teams go into structured review notes, so anyone can see why an article says what it says.

## What I took from it

- **Structure beats volume.** Most of the improvement came from splitting and deduplicating, not from writing more.
- **AI tools need house rules.** A model writes in the team's style only when the style is written down where the model can read it. The skills are that written-down style.
- **Automate the check, not the decision.** Scripts find duplicates and broken links. A person decides what to delete.

## Related pages

- [Documentation methodology](/docs/methodology): the frameworks behind this work
- [Writing guideline](/docs/writing-guideline): the style rules this site follows
- [Using these docs with AI](/docs/using-these-docs-with-ai): how this site is structured for AI tools
