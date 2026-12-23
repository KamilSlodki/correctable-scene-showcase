# Correctable Scene

**A conversational system that turns a described place into a living scene, where a language model can only propose, deterministic code validates, and nothing changes until the person hears the change read back and says yes. Every confirmed change goes to an append-only, hash-chained history that the scene can be rebuilt from.**

Built by [Kamil Slodki](https://www.linkedin.com/in/kamil-adrian-slodki/) · Valencia, Spain

![One sentence changes one boat. Everything else stays where it was.](assets/correction.gif)

| 1,785 automated tests passing | 0 changes saved before a "yes" | 30 / 30 break tests passed |
|:---:|:---:|:---:|
| plus 68 deliberately broken versions of the code, all caught (10 Dec 2026) | across 60 held-out sentences, with a language model interpreting | network cut, request repeated, state rebuilt from history; 10 runs each (11 Dec 2026) |

[Watch the 45-second video](assets/demo.mp4) (recorded from the running prototype, no sound) · [Technical deep dive](docs/technical-deep-dive.md) (invariants, write path, failure modes, path to production)

> **What this is.** A working prototype with one prepared place and one invented memory. It runs locally; there is no public deployment. The source code is private: this repository shows the behaviour, the architecture and the engineering decisions. The imagery is AI-generated and labelled as such on screen.

---

## The problem

Generative systems are good at producing a scene and bad at correcting one. Ask for a red boat instead of a blue one and you often get a different pier, a different sky and a different person. Nobody can tell you exactly what changed, and tomorrow the correction is gone.

When the scene represents something a person remembers, that is not a cosmetic defect. The system has put words in their mouth.

This prototype is built around one promise that can be checked: **one correction changes one thing, only after you agree, and it is still there when you come back.**

## What it does

| You say | The system |
|---|---|
| "The big boat was red, not blue" | "I'll change the boat's color from blue to red. Is that right?" Nothing is saved yet |
| "Yes" | Only that boat dissolves and comes back red. The record shows *1 changed*, the rest untouched |
| "The boat was old" | "Which boat do you mean?" It asks instead of guessing |
| "No" | "OK, I won't change that." |
| "It was foggy that day" | After a yes, fog rolls in over the same pier |
| "Don't show the dog's name" | The detail is hidden from every screen, without showing its value again |
| "Delete my world" | After its own separate yes, it is removed, and each place where it was stored is counted again |

| | |
|---|---|
| ![The scene forming from points of light](assets/screenshots/01-forming.png) | ![The place, as described](assets/screenshots/02-the-place.png) |
| The place forms from points of light | The place, as described |
| ![The change is read back before saving](assets/screenshots/03-read-back.png) | ![Only the corrected boat dissolves](assets/screenshots/04-one-boat-changes.png) |
| The change is read back. Nothing is saved yet | Only the corrected boat dissolves |
| ![The boat is now red](assets/screenshots/05-one-boat-changed.png) | ![The same place in fog](assets/screenshots/06-foggy.png) |
| Same place, one boat changed | The weather is a detail you can correct too |

![What is remembered, what changed, and the history](assets/screenshots/07-the-record.png)

*The record behind the scene: every detail, where it came from, what the last change touched, and the history.*

## The guarantees, on screen

The page has a "Try to break it" panel so a visitor can attack the guarantees rather than take them on trust.

![Try to break it: lost response, repeated request and rebuild](assets/screenshots/08-try-to-break-it.png)

*Cut the network: the correction was saved once and the retry came back as "repeated". Send it again three times: no new version. Rebuild from history: the same fingerprint, chain intact.*

| | |
|---|---|
| ![A hidden detail](assets/screenshots/09-hidden-everywhere.png) | ![Verified deletion](assets/screenshots/10-verified-deletion.png) |
| "Leave the dog out": gone from the scene and the list, still in the history, never shown or spoken | "Delete my world": every place where it was kept is counted again afterwards (table names blurred) |
| ![Schematic engine](assets/screenshots/11-engine-schematic.png) | ![Illustrated engine](assets/screenshots/12-engine-illustrated.png) |
| The same record, drawn as a schematic | and as an illustration. Engines receive a plan, never the record |

## Architecture

```mermaid
flowchart LR
    P([Person]) -- "speaks or types" --> UI[Browser page<br/>conversation and scene]
    UI --> C[Conversation service]
    C -- "text and visible state" --> I[Interpreter<br/>rules or language model]
    I -- "proposals with a literal quote" --> V[Validator<br/>deterministic]
    V -- "valid proposals" --> R[Read-back<br/>fixed templates]
    R -- "Is that right?" --> UI
    C -- "only after a yes" --> H[(Append-only history<br/>PostgreSQL)]
    H -- "confirmed state" --> S[Scene compiler]
    S -- "scene plan" --> E[Interchangeable<br/>render engines]
    E --> UI
```

The interpreter has no database connection. It receives text and returns proposals. That boundary, not the wording of a prompt, is what stops a model from writing. Context and container views, and the two main flows, are in [docs/architecture.md](docs/architecture.md). The write transaction, the confirmation state machine, the database roles and the failure modes are in [docs/technical-deep-dive.md](docs/technical-deep-dive.md).

## Stack

| Layer | Technology |
|---|---|
| Language | Python 3.11 |
| Storage | PostgreSQL 16, with permissions and triggers enforcing the append-only history |
| Interpretation | Rule-based interpreter, or a language model behind the same interface |
| Scene | WebGL points of light, layered imagery and SVG, all drawing the same plan |
| Voice (optional, local) | Whisper for listening, Kokoro for speaking |
| Imagery | Stable Diffusion XL, generated locally; relief from Depth Anything V2 Small |
| Quality | pytest, mutation checks, ruff, GitHub Actions |

## What was measured

| Measure | Result | Condition |
|---|---|---|
| Corrections understood at the first attempt | 43 of 46 (93 %) | Language model, held-out sentences, typed text |
| The same, with rules only | 20 of 46 (43 %) | Fixed patterns, no network |
| Items altered beyond what was read back and confirmed | 0 | Both interpreters |
| Time per turn with the language model | 3.4 s median, 4.8 s at p95 | Text, without voice |
| From releasing the talk button to the first spoken word | 0.5 to 0.7 s median | Rules, local voice on a laptop GPU, synthetic recordings |
| The same without a GPU | 3.6 to 4.4 s median | Laptop CPU |

The gap between rules and model is the point of the design: **a weak interpreter makes the person repeat themselves; it does not save anything they have not confirmed.**

## Engineering challenges

### 1. Keeping the model away from the record
- **Context**: a language model asked to "only propose" will sooner or later do something else.
- **Root cause**: a prompt is an instruction, not a permission.
- **Fix**: the model returns proposals in a closed format, each with the literal words that support it. Code rejects values the person did not say. Only code that has classified a "yes" can write.
- **Lesson**: if a guarantee matters, put it where the model cannot reach.

### 2. A "yes" to a sentence that is no longer true
- **Context**: between the read-back and the answer, the world can change, for example from another window.
- **Root cause**: a confirmation is tied to what the person heard, not to what is stored now.
- **Fix**: each read-back remembers the version it described. If the version moved, the proposal expires and the system asks again.
- **Lesson**: consent has a version number.

### 3. The answer that never arrives
- **Context**: the connection drops just after "yes". Was it saved? The client retries.
- **Root cause**: without a request identity, a retry looks like a new decision.
- **Fix**: every write carries its own key and the version it expects. A repeated request returns the original result. The page has buttons to cut the network and resend on purpose.
- **Lesson**: a guarantee is more convincing when the visitor can try to break it.

### 4. Hiding something everywhere
- **Context**: "don't show the name" has to hold on the scene, the history, the conversation and whatever the model receives.
- **Root cause**: a filter on each screen is forgotten on the next screen.
- **Fix**: hidden details are removed when the state is computed, before any screen or model sees it. Going back to an older version does not bring them back.
- **Lesson**: filter at the source, not at the exits.

### 5. Deleting from a history that cannot be deleted
- **Context**: an append-only history and a person's right to erase pull in opposite directions.
- **Root cause**: giving the application permission to delete would weaken the guarantee for everything else.
- **Fix**: deletion belongs to a separate database role that can run one function and read no tables. A minimal receipt without content remains, and every table is counted again afterwards.
- **Lesson**: two requirements that conflict in one role can coexist in two.

### 6. A voice that took twice as long as it should
- **Context**: speech synthesis took 0.6 to 0.9 s per sentence inside the server, about double the time measured outside it.
- **Root cause**: each request ran the model from a new thread.
- **Fix**: one fixed thread loads and runs the voice models, and the page requests the next sentence while the current one plays.
- **Lesson**: measure inside the real process.

## Selected decisions

| Decision | Why it matters |
|---|---|
| **The history is the truth; the state is calculated** | The current state can be thrown away and rebuilt, with an identical fingerprint |
| **The interpreter proposes, the validator and the person decide** | The guarantee does not depend on the quality of a model |
| **What the system says comes from fixed templates** | Read-backs can be tested letter by letter |
| **Engines receive a plan, never the record** | A new way of drawing the place cannot show something that was not confirmed |
| **Whoever implements does not write the contract tests** | A separate AI agent writes them from the specification, without seeing the code. It has caught a contradiction in the specification itself |

## Security and privacy

- Four database roles with minimal permissions; the application cannot update or delete history.
- Hiding and deletion are built into the record, the kind of control that GDPR data minimisation (art. 5) and erasure (art. 17) call for. No formal GDPR assessment has been done.
- The assistant introduces itself as an AI in its first sentence, and generated imagery is labelled.
- The page loads nothing from other servers. With local voice, audio stays on the machine.
- Only invented data has been used.

## Operation and limits

- **Cost**: the rules-only version runs on a laptop with no paid services.
- **Performance**: around 120 frames per second on a laptop RTX 4070, measured in an automated browser. Not measured on phones.
- **Observability**: automated scoreboards for comprehension and for the break tests. There is no production monitoring, because there is no production.

What it does not do:

- The view shown here is a prepared 2D scene with relief, not a 3D world you can walk through.
- It cannot add arbitrary new objects to the image.
- Comprehension was measured on typed English sentences, not on real speech with real users.
- Deletion does not reach text already sent to an external model provider.
- No authentication or multiple users yet.

## Where this is useful

The same pattern fits any product where an AI edits something a person is accountable for: confirmed changes, a history that can be checked, and corrections that do not disturb the rest. Configurators, design review, case files and guided interviews are natural candidates.

## How it is documented

Contracts before code, recorded decisions, and an architecture document that says what exists and what does not. See [docs/documentation-protocol.md](docs/documentation-protocol.md).

## Contact

Kamil Slodki · SatData Solutions · Valencia, Spain
[solutions.satdata@gmail.com](mailto:solutions.satdata@gmail.com) · [LinkedIn](https://www.linkedin.com/in/kamil-adrian-slodki/) · [More work](https://github.com/KamilSlodki/satdata-portfolio)

---

<sub>© 2026 Kamil Slodki. All rights reserved. No licence is granted to use, copy or modify this material or the design it describes. Last updated: 15 December 2026.</sub>
