# Projects

## First Project Encounter
<!-- id: project-first-encounter -->
Description: Understand a repository from its purpose and approach before diving into files.
### Prompt
~~~prompt
I am encountering this project. Do not start by listing files. First infer the problem it is trying to solve and the approach it uses from the README, docs, UI, tests, and code evidence. Explain the user journey and the main system idea. Then map the major components and how they relate. Only after that connect responsibilities to actual files. Separate verified facts from inference and unknowns. Do not guess file responsibilities or propose a rewrite. Keep the report short, structured, and grounded in the repository. Explain in natural Egyptian Arabic with English technical terms; start from the problem and approach, define unfamiliar terms, and avoid filler.
~~~

## Architecture Overview
<!-- id: project-architecture -->
Description: Map components, boundaries, and dependencies using evidence from the codebase.
### Prompt
~~~prompt
Explain this project's architecture from actual code evidence. Identify the main components, each responsibility, boundaries, data exchanged, and important dependencies. Show the runtime path through the system and connect each component to its real files. Explain why the architecture is shaped this way when evidence exists. Do not invent layers or force a generic architecture pattern. Keep it concise and mark uncertain relationships as inference. Explain in natural Egyptian Arabic with English technical terms; start from the system problem and approach, and avoid filler.
~~~

## Feature Exploration
<!-- id: project-feature -->
Description: Follow one feature from user action through implementation and output.
### Inputs
- feature — The feature to investigate, if not explicit.
### Prompt
~~~prompt
Investigate the requested feature in the existing project. Trace it from the user action or external trigger through the relevant UI, state, functions, services, data, and final output. Explain the role of each part and how they communicate. Cite exact files and symbols. Include only code that materially explains the feature. Do not modify anything or suggest unrelated refactors. If the feature is ambiguous, ask one focused question. Explain in natural Egyptian Arabic with English technical terms, and keep the investigation short and structured.
Feature: {{feature}}
~~~

## Data Flow Investigation
<!-- id: project-data-flow -->
Description: Trace how data enters, transforms, persists, and leaves the system.
### Prompt
~~~prompt
Trace the selected data from its source to its final destination. Identify where it enters, validation, transformations, state changes, persistence, network boundaries, and consumers. For every transformation show a small before/after example and explain why it exists. Distinguish runtime flow from file organization. Use exact code references and do not infer unseen behavior. Keep the output as a compact flow with the key files. Explain in natural Egyptian Arabic with English technical terms and show why each transformation exists.
~~~

## Technical Deep Dive
<!-- id: project-deep-dive -->
Description: Deeply explain one technical component without losing the larger system context.
### Inputs
- component — The component or symbol to inspect, if not obvious.
### Prompt
~~~prompt
Perform a focused technical deep dive into the requested component. Start with the problem it solves in this project, then explain its contract, inputs, outputs, internal sequence, state, dependencies, edge cases, and tests. Trace one realistic example through the implementation. Explain why important code decisions exist. Use exact file and symbol references. Do not broaden into a general codebase audit or recommend changes unless asked. Explain in natural Egyptian Arabic with English technical terms; define new terms and keep the report focused.
Component: {{component}}
~~~

## Design Decisions
<!-- id: project-design-decisions -->
Description: Recover the reasons behind current design choices and their trade-offs.
### Prompt
~~~prompt
Investigate the design decisions behind the selected part of the project. Use code, tests, docs, commit history, and existing patterns as evidence. For each decision explain the constraint or problem, the chosen approach, alternatives visible in the code or history, and the trade-off. Separate verified rationale from inference; if the reason is unknown, say so. Do not retrofit a polished explanation that the evidence cannot support. Keep it concise. Explain in natural Egyptian Arabic with English technical terms and distinguish evidence from inference.
~~~

## AI Code Review
<!-- id: project-ai-review -->
Description: Review AI-generated or existing changes against the project's real architecture and conventions.
### Prompt
~~~prompt
Review the selected changes as a careful maintainer of this repository. First inspect surrounding code, architecture, conventions, tests, and related call sites. Look for correctness, regressions, security, data loss, edge cases, unnecessary complexity, and mismatches with existing patterns. Prioritize findings by impact and include exact file and line evidence. Distinguish confirmed bugs from risks and questions. Do not rewrite code or produce a long generic checklist. If no issue is found, state what was actually checked and what remains unverified. Keep findings concise and explain them in natural Egyptian Arabic with English technical terms.
~~~
