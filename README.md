# Agent Learning Loop

Detect recurring execution friction, review learning candidates, and safely improve agent systems.

![Agent Learning Loop system diagram](docs/system-diagram.svg)

## What it is

A governed improvement loop that converts repeated failures into evaluated changes rather than hidden prompt drift. It is intentionally provider-neutral: the operating contract remains useful whether the work is performed by a person, a script, or an AI agent.

## How it works

1. **Observe friction.** Establish the required evidence, scope, and owner before work begins.
2. **Cluster problems.** Produce a named intermediate artifact that can be inspected independently.
3. **Candidate learning.** Apply the system-specific method while preserving source provenance.
4. **Human review.** Run the blocking review criteria and record exceptions explicitly.
5. **System update.** Release the result with enough evidence to verify what happened.

The detailed contract is in [docs/operating-contract.md](docs/operating-contract.md).

## Where it is useful

Designed for teams operating agents over many sessions. It is especially useful when work repeats, crosses tools or people, produces externally visible artifacts, or needs an audit trail.

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR-ACCOUNT/agent-learning-loop.git
cd agent-learning-loop
```

To install the included agent skill in a project, copy the skill directory into your agent's project-level skills folder:

```bash
mkdir -p .agents/skills/agent-learning-loop
cp -R skill/. .agents/skills/agent-learning-loop/
```

The documentation can also be used without an agent runtime. Start with the operating contract and adapt its inputs, outputs, and gates to your workflow manager.

## Example

The [fictional example](examples/example-workflow.md) demonstrates the process using an invented organization and synthetic observations. It contains no production analytics or customer information.

## Repository structure

```text
docs/operating-contract.md  Portable process and quality gates
docs/system-diagram.svg     Accessible workflow diagram
examples/                   Fictional, synthetic walkthrough
skill/SKILL.md              Model-agnostic agent instructions
SECURITY.md                 Public-data and disclosure policy
```

## Design principles

- Evidence before interpretation.
- Explicit inputs and inspectable outputs.
- Blocking gates for externally visible actions.
- Missing data is reported as missing, never invented.
- Examples remain fictional and contain no credentials or production results.

## Security and privacy

Do not commit credentials, environment files, customer names, private URLs, analytics exports, commerce results, or proprietary source material. See [SECURITY.md](SECURITY.md).

## License

MIT. See [LICENSE](LICENSE).
