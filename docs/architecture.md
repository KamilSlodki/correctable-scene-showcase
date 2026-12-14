# Architecture

A condensed view of the private architecture document. Internal schemas, prompts and specifications are not published.

## Context

```mermaid
flowchart TB
    P([Person]) -- "describes, corrects, confirms, hides, deletes" --> S[Correctable Scene]
    S -- "read-backs and the scene" --> P
    S -. "text and visible state, only if a model is chosen" .-> L[Language model provider]
    L -. "proposals" .-> S
```

With the rule-based interpreter and local voice, nothing leaves the machine.

## Containers

```mermaid
flowchart TB
    subgraph Browser
        Page[Page<br/>HTML, JavaScript, WebGL]
    end
    subgraph Server
        Web[Web server<br/>Python]
        Conv[Conversation<br/>interpret, validate, read back]
        Scene[Scene<br/>compile and draw]
        Rec[Record<br/>the only writer]
        Voice[Voice<br/>optional]
    end
    DB[(PostgreSQL 16)]
    Page <--> Web
    Web --> Conv
    Web --> Scene
    Web --> Voice
    Conv -- "only after a yes" --> Rec
    Scene -- "read only" --> Rec
    Rec --> DB
```

| Container | Responsibility |
|---|---|
| Page | Conversation, scene, record panel and history |
| Conversation | Turns a sentence into validated proposals, reads them back, classifies the answer |
| Scene | Compiles the confirmed state into a plan and draws it |
| Record | Stores decisions, calculates the state, checks the chain |
| Voice | Listens and speaks locally; without it, the browser's own voice is used |

## Flow 1: a correction

```mermaid
sequenceDiagram
    actor P as Person
    participant C as Conversation
    participant I as Interpreter
    participant V as Validator
    participant R as Record
    participant S as Scene
    P->>C: The big boat was red, not blue
    C->>I: text and visible state
    I-->>C: proposal with the words that support it
    C->>V: check
    V-->>C: valid
    C-->>P: I'll change the boat's color from blue to red. Is that right?
    Note over R: nothing saved yet
    P->>C: Yes
    C->>R: decision, request key, expected version
    R-->>C: new version and fingerprint
    S->>R: read confirmed state
    S-->>P: only that boat changes
```

## Flow 2: the connection drops after "yes"

```mermaid
sequenceDiagram
    participant U as Page
    participant R as Record
    U->>R: decision, key K, version 12
    R->>R: saved as version 13
    R--xU: the answer is lost
    U->>R: the same decision, key K
    R-->>U: already applied, version 13
```

One decision, one new version, however many times it is sent.

## Guarantees and where they live

| Guarantee | Enforced by |
|---|---|
| A model cannot write | The interpreter receives no connection; only confirmed decisions reach the record |
| History is append-only | Database permissions and a trigger, independent of each other |
| Alterations are detectable | Each decision carries the fingerprint of the previous one |
| No double effects | A key on every request |
| Nothing half saved | One transaction per decision |
| Hidden details never leave | Removed when the state is calculated |
