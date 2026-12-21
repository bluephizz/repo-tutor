# Calibrating to the learner

The aim is a good starting guess from about 6 to 12 ratings, not an exam. A repo may have 300 dependencies; ask only about the ones that shape how the code is understood.

## Scale

| Rating | Meaning |
|---|---|
| 0 | Never heard of it |
| 1 | Know the name and roughly what it is for |
| 2 | Followed a tutorial or read some |
| 3 | Used it in real work, with lookups |
| 4 | Comfortable |
| 5 | Could teach it or debug its internals |

Show the scale once. Ask as a numbered plain-text list so the user can answer in one line ("4, 1, 0"). Allow "not sure", treated as 1. Use AskUserQuestion, if available, for the goal and delivery questions, not for the ratings, since a 0 to 5 scale does not fit its options.

## Round 1: surface (ask with the goal and delivery questions)
- The main language
- The main framework
- The application domain's concepts (payments, compilers, rendering and so on), naming two or three of them so the learner knows what is meant

## Round 2: the system (3 to 6 items, chosen from round 1 and the survey)
Group related things into one item: "the data layer: PostgreSQL through an ORM". Cover the helper libraries, data stores, messaging and broad design patterns that the trunk will lean on.

## Round 3: fine grain (optional, at most 3 items)
Only where the answer would change the teaching, usually an area rated 2 or 3 that is central to the goal. Skip this round otherwise.

## Inferring instead of asking
- Parent rated 0 or 1: assume what sits under it is also new, and do not ask. Little Spring Boot means little Tomcat, Hibernate or JDBC.
- Parent rated 4 or 5: assume the everyday parts are known; ask only about an unusual or central one.
- A rating does not carry sideways: strong Java says nothing about the domain.

## Using the ratings

| Rating | Teaching |
|---|---|
| 0 to 1 | Short primer on the concept, with a plain example, before showing how the repo uses it |
| 2 to 3 | One or two lines of refresher, then the repo's usage |
| 4 to 5 | Only what this repo does differently from the usual |

Ratings are a starting point. If answers to checks or the user's questions show a different level, adjust and say so briefly. The user can change a rating at any time.

## Goal shapes the course

| Goal | Emphasis |
|---|---|
| Own it end to end | Every station, including history, workflows and sharp edges; full capstone |
| Contribute to one part | Ask which part. Brief orientation and boundaries, then depth on that part, its neighbors, conventions, tests; capstone is a change there |
| Use it | Public interface, configuration, behavior seen by a caller, failure modes; skip internal style |
| Review it | Architecture, design choices, trade-offs, risks and test coverage; capstone is a written assessment |

For anything else, ask what they want to be able to do afterwards and weight the stations to match.

## Delivery question
"Should the lessons stay in chat only, or also be saved as files you can return to?"
