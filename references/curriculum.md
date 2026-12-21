# Station by station

Each station: what to cover, the visual that usually fits, and how to tell the learner has it. Skip items the repo does not have.

## 0 Orientation
Cover: the problem solved, the users or callers, the tech stack, the repo's top-level layout, size, age.
Visual: context diagram; annotated tree of top-level folders.
Check: learner can say in one sentence what goes in and what comes out.

## 1 Boundaries and entrypoints
Cover: every way control enters (HTTP, CLI, events, schedules, exports), every external system touched, what is trusted on each side.
Visual: boundary flowchart; table of entrypoint, file, trigger.
Check: "Where would you start reading for <behavior>?"

## 2 Data flow and state
Cover: one end-to-end trace; core data types and how their shape changes; where state lives, who may change it, its lifecycle; transactions, caching, concurrency.
Visual: sequence diagram; state or ER diagram.
Check: predict what happens on one failure along the path.

## 3 Architecture and patterns
Cover: modules and their responsibilities, direction of dependencies, layering rules and where they are broken, design patterns actually present. Name a pattern only when the code has its structure, and say what problem it solves here.
Visual: component dependency graph; table of module, owns, must not know about.
Check: "Which module should hold <new behavior>?"

## 4 Coding style and conventions
Cover: the conventions from investigation section 4, each with a short real excerpt; which are tool-enforced; known exceptions.
Visual: table of convention, example, enforced by.
Check: learner sketches the signature or outline of a new function or file in house style.

## 5 Library and design choices
Cover: the dependencies and decisions that shape the code, including the non-obvious ones. For each: what it does here, what it replaces, the cost, and the evidence for why.
Visual: decision table with a label column; a quadrant or comparison chart only if based on measured values.
Check: "What would have to change in the requirements for this choice to become wrong?"

## 6 Workflows
Cover: setup, run, test, lint, build, configuration and env vars (names only), migrations, release, deploy, logs and debugging.
Visual: pipeline flowchart; command table with side effects noted.
Check: learner lists the steps from a code change to production.

## 7 Sharp edges and failure modes
Cover: hidden coupling, ordering assumptions, untested areas, security-relevant paths, performance limits, workarounds with their history, high-churn files.
Visual: table of hazard, location, symptom, how to stay safe; churn bar chart.
Check: "You changed <X>. What else must change?"

## 8 Capstone
Offer a realistic task drawn from the repo's TODOs, issues or recent history. The learner plans it; you review against code. Where they miss something, open a branch back to the station that covers it.
