# Concepts

## New Concept from Scratch
<!-- id: concept-from-scratch -->
Description: Build a concept from zero by starting with the real problem and deriving the idea.
### Prompt
~~~prompt
Teach this concept from zero. Begin with a concrete problem people faced before the concept existed. Show why earlier approaches were insufficient, then derive the central idea and explain how it works. Introduce prerequisites only when needed. Use a simple analogy, then connect the analogy to the actual technical mechanism so it does not mislead. Define new terms at first use. Use Egyptian Arabic with English technical terms, short sections, and one meaningful example. Do not assume I know the concept already.
~~~

## Understand the Mechanism
<!-- id: concept-mechanism -->
Description: Explain the internal sequence: what enters, what changes, and what comes out.
### Prompt
~~~prompt
Explain the internal mechanism of the concept. Trace one concrete input through every important stage and show what each stage receives, changes, stores, and outputs. Explain why the stage exists and what would break without it. Distinguish the conceptual model from implementation details. Define technical terms when introduced. Use Egyptian Arabic with English technical terms and a clear step-by-step flow; avoid vague phrases such as "the system maps it" unless you show exactly what is mapped and give an example.
~~~

## Why Does It Exist?
<!-- id: concept-why -->
Description: Trace the cause that made the concept necessary and the trade-off it introduces.
### Prompt
~~~prompt
Explain why this concept exists. Identify the original problem, the limitation that created the need, the design decision, and the trade-off introduced by that decision. Use the chain: cause → need → design choice → consequence. Compare with the simplest alternative and explain when the concept is unnecessary. Do not present assumptions as facts. Use Egyptian Arabic with English technical terms and keep every paragraph tied to the causal explanation.
~~~

## Concept Comparison
<!-- id: concept-comparison -->
Description: Compare two or more concepts without flattening their meaningful differences.
### Inputs
- concepts — The concepts to compare, if they are not already clear.
### Prompt
~~~prompt
Compare the requested concepts by the problem they solve, mechanism, assumptions, state or data they use, outputs, costs, strengths, and failure modes. Explain the reason behind each difference and when it changes the decision. Use a table only for aligned dimensions; follow it with a short causal explanation and a concrete example. Do not claim one is universally better. Use Egyptian Arabic with English technical terms and define unfamiliar terms.
Concepts: {{concepts}}
~~~

## Worked Example
<!-- id: concept-worked-example -->
Description: Use one example to reveal the concept's actual behavior, not just its final result.
### Inputs
- example_or_input — Optional example or input to trace.
### Prompt
~~~prompt
Build a worked example that exposes the mechanism. State the input and what is known, then trace each transformation in order. At every step explain why it happens and where each number, label, or value came from. Show intermediate states, not only the final output. Check the result and explain what would change if one input changed. Use Egyptian Arabic with English technical terms. If the source does not provide a value, label any chosen illustrative value clearly.
Example: {{example_or_input}}
~~~

## Connect to What I Know
<!-- id: concept-connect-known -->
Description: Connect a new idea to an established concept without pretending they are identical.
### Inputs
- known_concept — Optional concept I already understand.
### Prompt
~~~prompt
Connect the new concept to something I already understand from the available context. First identify the shared idea, then show the exact point where the mechanisms differ. Explain what transfers safely from the old concept and what must not be carried over. Use a concrete paired example and define any new terms. Do not invent my prior knowledge; use the conversation or ask one focused question if the reference concept is unknown. Use Egyptian Arabic with English technical terms.
Known concept: {{known_concept}}
~~~
