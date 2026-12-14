# Documentation protocol

How the private project is documented, and what is projected here.

| Layer | In the private project | In this repository |
|---|---|---|
| **arc42** | One architecture document that marks each part as built, in progress or non-existent | [architecture.md](architecture.md), condensed |
| **C4** | Context, container and component diagrams | Context and container, in [architecture.md](architecture.md) |
| **Decision records** | 31 numbered decisions, many with the condition that would reverse them | Five, in the [README](../README.md#selected-decisions) |
| **Runbooks** | Local start-up, manual test script, scripted demo checked letter by letter | Not published |
| **Lessons from failures** | Written down with their cause and the check that prevents a repeat | Six, in the [README](../README.md#engineering-challenges) |

## Working rules

- **Contract first.** Anything that touches the record has a written contract before it has code.
- **Independent tests.** Contract tests are written by a separate AI agent that sees the specification and not the implementation. If a test and the code disagree, the test is not adapted to the code.
- **Tests must be able to fail.** Each guarantee has at least one deliberately broken version of the code that the tests have to catch.
- **Stated limits.** What has not been measured is written down as not measured.
- **Third-party material.** Code, models and images are recorded with their licence before they are committed.

These rules come from an engineering playbook the author maintains across projects, including an adversarial review step: findings are challenged by a second reviewer before they are accepted.
