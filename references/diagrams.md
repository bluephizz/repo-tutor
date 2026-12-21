# Visuals

## Pick by question

| Question | Visual |
|---|---|
| What talks to the outside? | Context flowchart |
| What depends on what? | Component graph |
| What happens in what order? | Sequence diagram |
| What states can it be in? | State diagram |
| How is data related? | ER diagram |
| Where does it branch? | Flowchart with decisions |
| Where are things? | Annotated file tree |
| How do options compare? | Table |
| Where is the change or size concentrated? | Bar chart from real counts |

## Rules
- One question per visual, at most about 9 nodes. Split anything larger.
- Label nodes with real module, file or symbol names, and edges with what moves along them.
- Solid edges are verified; dashed edges are inferred.
- Chart only numbers you measured, and say how. No invented scores or percentages.
- Follow each visual with a sentence saying what to notice.
- In the Claude Code terminal, use ASCII trees, arrows and tables in chat. Use the Mermaid templates below in saved files.
- In Mermaid, quote labels containing punctuation: `A["auth/verify()"]`.

## Templates

Component graph:

```mermaid
flowchart LR
  R["routes"] -->|request| S["services"]
  S -->|query| D["repository"]
  S -.->|"[Inferred] events"| Q["queue"]
```

Sequence:

```mermaid
sequenceDiagram
  participant C as Client
  participant H as Handler
  participant DB as Database
  C->>H: POST /orders
  H->>DB: insert
  DB-->>H: id
  H-->>C: 201
```

State:

```mermaid
stateDiagram-v2
  [*] --> Pending
  Pending --> Paid: payment confirmed
  Pending --> Cancelled: timeout
  Paid --> [*]
```

ASCII fallback:

```
client ──POST /orders──▶ handler ──insert──▶ db
                            ┊
                            ┈┈[Inferred]┈┈▶ queue
```

Template names above are placeholders. Replace every one with names from the repo.
