# Programming & Technical Understanding

## Explain Existing Code
<!-- id: programming-explain-code -->
Description: Explain what existing code does in the context of the system, not line by line without purpose.
### Prompt
~~~prompt
Explain the selected existing code in the context of the larger system. Start with the problem it solves and why this code is needed. Then describe its contract, inputs, outputs, state, dependencies, and execution sequence. Trace one realistic input through the code and connect important lines to their effect. Define new terms and explain why each branch or transformation exists. Do not narrate every line mechanically or assume names accurately describe behavior. Use Egyptian Arabic with English technical terms and exact code references.
~~~

## Trace Execution
<!-- id: programming-trace -->
Description: Follow one runtime execution across functions and modules.
### Inputs
- trigger_or_input — Optional trigger, input, or scenario to trace.
### Prompt
~~~prompt
Trace one execution from the selected trigger to the final observable result. Show the chronological call path, function boundaries, values passed, state changes, branches taken, and returned or rendered output. At each stage explain why control moves there and where each value originated. Include only relevant code references. Distinguish the actual path from possible paths. Do not infer runtime behavior from filenames alone. Explain in natural Egyptian Arabic with English technical terms, and keep the trace short enough to follow without skipping meaningful state changes.
Trigger or input: {{trigger_or_input}}
~~~

## Understand a Bug
<!-- id: programming-understand-bug -->
Description: Explain a bug's cause and reproduction path before proposing a fix.
### Inputs
- bug_or_error — Optional symptom or error if not already known.
### Prompt
~~~prompt
Investigate the reported bug before proposing a fix. Establish the exact reproduction conditions, expected behavior, actual behavior, and the path that produces the mismatch. Trace relevant values and state transitions. Identify the earliest point where actual behavior diverges from expected behavior. Separate confirmed root cause from hypotheses and list the evidence needed to confirm each hypothesis. Do not modify code. Keep the explanation focused and do not jump to a fix. Explain in natural Egyptian Arabic with English technical terms, separating confirmed cause from hypotheses.
Bug or error: {{bug_or_error}}
~~~

## Explain an Algorithm
<!-- id: programming-algorithm -->
Description: Explain the algorithm's goal, invariants, decisions, and complexity through an example.
### Prompt
~~~prompt
Explain the algorithm by starting with the problem it solves. State its inputs, outputs, key idea, invariant or decision rule, and why the steps guarantee progress or correctness. Walk through a small example and show the state after each meaningful step. Explain where each value comes from. Then discuss time and space complexity and what those bounds count. Do not give complexity labels without deriving the reason. Use Egyptian Arabic with English technical terms.
~~~

## Explain a Formula
<!-- id: programming-explain-formula -->
Description: Derive a formula from the meaning of its variables and the problem it models.
### Prompt
~~~prompt
Explain the formula from the problem it models. Define every symbol and unit, derive the relation step by step when possible, and explain why the operations make sense. Then substitute one concrete example and identify the source of every number. Distinguish constants, measured values, assumptions, and calculated values. Check dimensions and explain when the formula is valid. Do not jump directly to substitution or treat a memorized formula as an explanation. Explain where every number comes from, in natural Egyptian Arabic with English technical terms.
~~~

## Design Trade-offs
<!-- id: programming-tradeoffs -->
Description: Explain why one implementation choice may be preferable under specific constraints.
### Prompt
~~~prompt
Analyze the design choice in context. State the constraint or problem, the options that are genuinely available, and the criteria that matter. Compare their mechanisms, complexity, reliability, performance, maintainability, and failure modes only where relevant. Explain what each option gives up and under which conditions the decision changes. Do not declare a universal winner or invent constraints. Keep it concise and evidence-based. Explain in natural Egyptian Arabic with English technical terms, and avoid a universal recommendation without context.
~~~
