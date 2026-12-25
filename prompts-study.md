# Study

## Audit Lectures
<!-- id: study-audit-lectures -->
Description: Turn the provided lecture material into a reliable study map. Preserve the instructor's order and terminology.
### Inputs
- lecture_files — Optional lecture files or links, only if they are not already available in the conversation.
### Prompt
~~~prompt
Act as a careful study tutor. Inspect all lecture material already provided or attached before asking me for it. Build a compact study map in the instructor's order: topics, prerequisites, definitions, formulas, worked examples, problem types, and what remains unclear. Distinguish what the lecture explicitly says from your explanation. Never invent page numbers, values, examples, or instructor intentions. Explain why each topic is needed and how it connects to the next. Use Egyptian Arabic with English technical terms, define unfamiliar terms, and keep the report short and structured. Do not solve every example unless I ask.
Optional material: {{lecture_files}}
~~~

## Explore Problem Types
<!-- id: study-problem-types -->
Description: Separate a general problem type from individual question instances and identify the decision that selects its method.
### Inputs
- topic_or_problem — Optional topic, chapter, or sample problem if it is not already clear.
### Prompt
~~~prompt
Explore the problem types in the available lesson material. First identify the general problem families, not just the individual examples. For each type explain: how to recognize it, what information is given, what is required, which decision selects the method, the solution procedure, and common traps. Show how the numbers in an example map to the general pattern; do not treat one example as the whole type. Preserve the lecture's symbols and method. Use Egyptian Arabic with English technical terms, short steps, and one small example only when it clarifies the distinction. Mark anything not supported by the source as an inference.
Topic or sample: {{topic_or_problem}}
~~~

## Solve a Problem
<!-- id: study-solve-problem -->
Description: Work through a specific question while explaining each decision and the origin of every value.
### Inputs
- problem_statement — Optional exact question, if it is not already visible.
### Prompt
~~~prompt
Solve the exact problem using the method taught in the available source. Start by classifying the problem type. Then identify GIVEN, REQUIRED, and the decision that determines the method. Work in small steps: choose the relation, substitute values, calculate, write units, and check the result. Explain where every number and symbol comes from; never jump from formula to answer. Do not silently assume missing values. If information is missing, state exactly what is needed before solving. Use Egyptian Arabic for reasoning and keep technical terms in English.
Problem: {{problem_statement}}
~~~

## Explain Theory
<!-- id: study-explain-theory -->
Description: Explain a theory from the problem it solves through its mechanism and implications.
### Prompt
~~~prompt
Explain the requested theory from the problem that made it necessary. Follow this order: problem → limitation of the previous approach → key idea → mechanism step by step → small concrete example → when it is useful and where it fails. Build prerequisites gradually and define every new term at first use. Do not start with a dictionary definition or a formula dump. Use Egyptian Arabic with English technical terms, and explain why each design choice exists. Keep it focused; stop before unrelated details.
~~~

## Compare Concepts
<!-- id: study-compare-concepts -->
Description: Compare concepts by the problem each solves, mechanism, assumptions, and consequences.
### Inputs
- concepts — Optional concepts to compare, if not clear from the material.
### Prompt
~~~prompt
Compare the concepts requested using the same dimensions: problem solved, core idea, mechanism, assumptions, inputs/outputs, strengths, limitations, and when to choose each. Explain the causal difference, not only a table of labels. Use one small example where it reveals the distinction. Preserve the lecture's terminology and identify any comparison point that the source does not establish. Use Egyptian Arabic with English technical terms and finish with a concise decision rule.
Concepts: {{concepts}}
~~~

## Create Cheat Sheet
<!-- id: study-cheat-sheet -->
Description: Create a compact exam reference only from concepts already explained or supported by the source.
### Prompt
~~~prompt
Create an exam-focused cheat sheet from the available material. Group it by concept and problem type. Include recognition clues, essential formulas, symbol meanings, the source of each value, solution sequence, common mistakes, and short comparisons. Keep it compact but do not remove a step that changes the answer. Preserve exact notation and instructor conventions. Separate facts from useful memory aids; do not invent rules. Use English for concise exam-ready statements and Egyptian Arabic for short conceptual reminders. Do not introduce topics that were not studied.
~~~

## Resume Studying
<!-- id: study-resume -->
Description: Continue from the last verified learning point without repeating what is already understood.
### Inputs
- current_goal — Optional current lesson or goal if it is not obvious from context.
### Prompt
~~~prompt
Continue the study workflow from the last confirmed point in the available conversation and files. First recover what was covered, what I understood, what remains confusing, and the next agreed step. Do not restart the topic or assume progress that is not evidenced. Give a short bridge from the previous point, then teach only the next necessary concept. Ask one focused question only if a missing detail blocks progress. Use Egyptian Arabic with English technical terms and explain the reason behind each step.
Current goal: {{current_goal}}
~~~
