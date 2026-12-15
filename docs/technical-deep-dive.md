# Technical deep dive

This document is for an engineering lead who wants to know how the guarantees hold, not only that they do. It describes the design and the evidence behind it. Source code, schema and prompts stay private.

Status on 15 December 2026: a working prototype, run locally, with one prepared place and invented data. Everything below marked *measured* was run on that prototype; everything marked *next* does not exist yet.

---

## 1. The system in one paragraph

A person describes a place and corrects it in conversation. An interpreter (fixed rules or a language model, behind one interface) turns each sentence into **proposals**. A deterministic validator accepts or rejects each proposal against the current visible state. Valid proposals are read back from fixed templates and wait. Only a deterministic "yes" turns them into **decisions**, written in one transaction to an append-only, hash-chained log in PostgreSQL. The current state is a projection of that log that can be thrown away and rebuilt. A scene compiler turns the visible state into a plan, and interchangeable render engines draw the plan.

## 2. Invariants, and what enforces each

| # | Invariant | Enforced by | Checked by |
|---|---|---|---|
| 1 | Nothing reaches the record without a confirmed "yes" | The interpreter has no database connection; only the session, after classifying a yes, calls the write path | Contract tests; 0 unconfirmed writes over 60 held-out sentences with both interpreters (*measured*) |
| 2 | The history is never rewritten | Two independent barriers in the database: the application role has no UPDATE or DELETE permission, and a trigger blocks them for the owner role too | Contract tests that try both, as each role |
| 3 | A retried request has no double effect | Every write carries a request key; the key is checked **before** the version, so a retry returns the original result even if the world has moved on | "Cut the network" and "Send it again", 10 runs each (*measured*) |
| 4 | A confirmation applies only to what was read back | Each read-back stores the version it described; the write uses it as the expected version; a mismatch expires the proposal and the system asks again | Contract tests for concurrent decisions |
| 5 | The state can be rebuilt from the history, identically | Decisions and rebuild share the same pure apply function; state and decisions carry fingerprints in a canonical form | "Rebuild from history", 10 runs: same fingerprint, chain intact (*measured*) |
| 6 | A hidden detail never leaves the record | Hiding is applied while the state is computed from the log, before any screen, voice or model sees it, including views of past versions | Contract tests on every read path; the scene compiler refuses a state that carries a hidden item |
| 7 | Deletion is complete and checked | A separate role that can only call one function; afterwards every table is counted again with the application role | Contract tests; the count is shown to the person |
| 8 | One correction changes one thing | The write path applies in memory and compares fingerprints element by element; the scene replaces only the changed layer | "1 changed · 11 untouched" is computed, not written |

The design rule behind the table: **a guarantee lives where the component that could break it cannot reach.** Prompts, conventions and code review are not on the list.

## 3. The write path

One transaction per decision. Any exception rolls back everything: no revision, no decision, no version change, and the request key stays free.

```mermaid
sequenceDiagram
    autonumber
    participant S as Session
    participant R as Record service
    participant DB as PostgreSQL

    S->>R: decide(world, type, actor, request key, expected version, data)
    R->>DB: BEGIN, lock the world row
    Note over R,DB: Decisions on the same world queue here. Different worlds run in parallel
    R->>R: Check form: known type, exact fields, normalised text
    R->>DB: Read the log of this world
    R->>R: Fold the log into the current state, hiding applied
    R->>R: Request fingerprint = keyed hash of (type, actor, data), salt per world
    alt request key already used with the same content
        R-->>S: repeated, with the original result
    else request key used with different content
        R-->>S: rejected: key reused
    end
    alt expected version is not the current one
        R-->>S: stale version: the proposal expires
    end
    R->>R: Apply in memory, compare fingerprints element by element
    alt nothing visible changes
        R-->>S: no change. No new version
    end
    R->>DB: INSERT revision, INSERT decision with sequence n+1 and chained hash
    R->>DB: Rewrite only the changed rows of the projection, bump version and fingerprint
    R->>DB: COMMIT
    R-->>S: applied: version, fingerprint, what changed
```

Details that matter:

- **Key before version.** Checking idempotency first is what lets a client retry blindly after a lost response.
- **No content in the idempotency store.** The comparison keeps a keyed hash with a per-world salt, not the request itself, so deleting a world also removes anything that could identify its content.
- **Belt and braces.** Unique indexes on (world, sequence) and (world, request key) would make the insert fail if the row lock were ever bypassed.
- **Fault injection.** The write path has named failure points after each insert. Tests raise an error at each one and check that nothing partial remains.

## 4. From sentence to decision

```mermaid
stateDiagram-v2
    [*] --> Interpreted: person speaks
    Interpreted --> Rejected_by_validator: invalid or out of scope
    Interpreted --> Ambiguous: more than one possible target
    Ambiguous --> [*]: "Which boat do you mean?" (the system never picks)
    Interpreted --> Pending: valid, read back from a template
    Pending --> Saved: "yes", write applied
    Pending --> No_change: "yes", nothing visible would change
    Pending --> Expired: "yes", but the version moved
    Pending --> Declined: "no"
    Pending --> Parked: two answers that are neither yes nor no
    Saved --> [*]
```

- **The interpreter's contract.** Input: the sentence and the *visible* state. Output: proposals in a closed format, each with the literal words from the sentence that support it. It may throw any error; the session then answers that it did not understand, and stores no proposal.
- **The validator** rejects values the person did not say, targets that do not exist or are hidden, and mixtures that would need a choice ("hide it or remove it?").
- **Yes and no are classified by code**, not by the model. A "yes, and the lighthouse was white" confirms the pending change and then treats the rest as a new sentence.
- **Everything the system says comes from fixed templates.** No model writes a reply, so every reply can be tested letter by letter, and a hidden value can never be spoken.
- **Swapping the model is a configuration change.** Rules, a hosted model and a local model sit behind the same interface. Because safety does not depend on the interpreter, a weaker one only makes people repeat themselves.

## 5. Data model, in concepts

| Concept | Nature | Notes |
|---|---|---|
| Decision log | Append-only, ordered per world, hash-chained | The source of truth |
| Revisions | Append-only content of each decision | Separated from the decision so a "remove" needs no content |
| Projection | Materialised current state per element, and active hiding rules | Disposable; rebuilt from the log on demand |
| Conversation | Sessions, turns and proposals with their final status | Past turns that mention a hidden value are shown masked |
| Deletion receipt | World id, time, number of decisions, last chained hash | No content survives |

Four database roles: an owner for installation; the application, which can append but never change history; a read-only role reserved for model adapters, which sees only the visible state; and a deletion role that can execute one function and read no table.

## 6. Privacy by construction

![A hidden detail: off the scene, off the list, still in the history](../assets/screenshots/09-hidden-everywhere.png)

*"Leave the dog out", confirmed. The dog is gone from the scene and the list (11 details), the history records "hid something" without the value, and the counter says it is still saved but never shown, read aloud or drawn.*

- **Filter at the source.** Hiding is part of folding the log, so every reader (page, voice, model, past versions, the scene compiler) gets a state that never contained the value. Restoring an old version does not lift a hiding rule; only an explicit, confirmed "show it again" does.
- **Deletion against an append-only log.** The deletion function runs with definer rights, locks the world, disables the append-only trigger for that world's rows inside its own transaction, deletes, re-enables it and writes a receipt. The application role then counts every table again.

![Verified deletion: every place where the world was kept, counted again](../assets/screenshots/10-verified-deletion.png)

*After "Delete my world" and its own separate yes. Table names are blurred in this image; each row is a count made after the deletion.*

## 7. From record to scene

The scene never reads the record. The compiler turns the visible state into a plan with a fixed position for each element; engines receive only the plan. A new engine therefore cannot show something that was not confirmed, and a diff by fingerprint tells the page which single layer to replace.

| | |
|---|---|
| ![Schematic engine](../assets/screenshots/11-engine-schematic.png) | ![Illustrated engine](../assets/screenshots/12-engine-illustrated.png) |
| Schematic: the plan drawn as cards | Illustrated: the same plan as vector art |

The painted engine uses locally generated image layers, with colour applied through masks so that a colour correction recolours one layer and its reflection. A points-of-light engine renders the same plan in WebGL.

## 8. How it is tested

![Try to break it: lost response, repeated request and rebuild, all checked on screen](../assets/screenshots/08-try-to-break-it.png)

*The visitor can break it on purpose. Cut the network: the correction was saved once (version 12 to 13) and the retry came back as "repeated". Send it again three times: no new version. Rebuild from history: the same fingerprint, chain intact.*

| Layer | What | Result |
|---|---|---|
| Contract tests | Written by a separate AI agent from the specification only, without seeing the implementation; the implementer may not edit them | Part of 1,785 passing tests (10 Dec 2026) |
| Mutation checks | Deliberately broken versions of the code, to prove the tests can fail | 68 of 68 caught (10 Dec 2026) |
| Fault injection | An error raised after each insert of the write path | No partial state in any case |
| Break tests | Lost response, repeated request, rebuild; 10 runs each | 30 of 30 (11 Dec 2026) |
| Comprehension scoreboard | 60 held-out sentences written by a third party, never used to tune the rules or the model | Rules 20/46 (43 %), language model 43/46 (93 %), 0 unconfirmed writes in both |
| Static checks and CI | ruff, the full test suite and the mutation run, as one gate script | GitHub Actions; the scoreboards are run separately |

The separate test author has caught a contradiction in the specification itself, which is the point: whoever builds something should not be the only one deciding what "correct" means.

## 9. Failure modes

| Failure | Behaviour |
|---|---|
| Response lost after "yes" | The client retries with the same key and gets the original result |
| Two windows confirm at once | The second waits for the first, sees a newer version and expires; the person is asked again |
| The interpreter throws an error | "I didn't get a change from that"; nothing is stored |
| The interpreter proposes something not said | The validator rejects it: it lacks a supporting quote or the value is not in the sentence |
| Crash in the middle of a write | The transaction rolls back; the key stays free; a retry succeeds once |
| Projection corrupted or deleted | Rebuilt from the log; the fingerprint must match |
| Someone edits history directly in the database | Blocked by permission and trigger; the chained hash would expose it anyway |

## 10. Known limits and the path to production

What a reviewer should know:

- **Every decision folds the world's whole log.** That is simple and fine for a conversation-sized history; *next*: periodic snapshots with the fold starting from the last one, checked against a full rebuild in CI.
- **Writes are serialised per world** by a row lock. Different worlds do not contend. That fits one person editing one world.
- **No authentication, no multi-tenancy, no encryption at rest yet.** *Next*: identity per person, tenant isolation with row-level security, per-world encryption keys so that deleting a key also covers backups.
- **Deletion does not reach text already sent to a hosted model.** *Next*: a provider with zero data retention, or a local model, and the visible state minimised further before it leaves.
- **Observability is scoreboards, not monitoring.** *Next*: traces per turn (interpretation, validation, write, render), a metric for proposals expired or parked, and alerting on any write without a matching confirmation, which must stay at zero.
- **Comprehension was measured on typed English**, not on real speech with real users.

## 11. Decisions worth arguing about

| Decision | Alternative considered | Why this one |
|---|---|---|
| Event log with a rebuilt projection | Mutable rows with an audit table | The audit is the data; rebuild is a test anyone can run |
| PostgreSQL permissions and triggers as the guard | Guarding in application code | Survives a bug in the application and a careless administrator |
| Fixed templates for every reply | Model-written replies | Testable, translatable, and cannot leak a hidden value |
| Proposals with a literal supporting quote | Free-form tool calls | Lets code check that the person actually said it |
| Interpreter without database access | A model with read tools | The boundary is structural, not a promise in a prompt |
| Engines that receive only a plan | Engines reading the record | A new renderer cannot widen what is shown |
