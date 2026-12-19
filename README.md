<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/phone-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/phone-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="AI by Erick. Animated: a customer's request passes a wall into the business, where an AI employee drafts the reply. Sales calls bounce off. Each reply passes checks and the owner's Send tap before it goes back to the same customer." src="assets/banner-light.svg" width="100%">
</picture>

### I build the harness that makes AI agents production-ready.

**Models are probabilistic. Production can't be.**

The model is the brain. The harness is the work: context from every system the workflow touches, steps with set roles, code that decides what is allowed, a record of everything, and tests that run before production does.

Forward Deployed AI Engineer, Detroit.

## Selected work

**[callctl](https://github.com/erickcxc/callctl)**: an open-source AI call center you run from your terminal. Each agent is a YAML file.
*The hard part:* not slipping on a real call. Simulated callers phone every agent before a real person does: the panicked caller, the spelled-out name, the time slot that's already full. Each call is graded on what the agent did, checked in code, and on what it said. Every slip gets traced, fixed and kept as a test.

**[ai-employee](https://github.com/erickcxc/ai-employee)**: an agent that answers calls, texts and email, and drafts the replies, inside the systems a business already runs.
*The hard part:* making it safe to let an agent talk to customers. Nothing sends unless a person approves a stored draft, and a second agent reads every draft against the whole conversation first.

**[voice-ci](https://github.com/erickcxc/voice-ci)**: AI callers phone a voice agent before a change ships. The deploy fails if a call leaves the wrong record behind.
*The hard part:* grading a call on what it changed, the booking and the database record, not on how it sounded.

## Contributions

I contribute to open-source AI tooling. Merged after maintainer review:

- **[NVIDIA/AutoFA](https://github.com/NVIDIA/AutoFA/pull/59)**

Found and reported:

- **[NVIDIA/AutoFA #69](https://github.com/NVIDIA/AutoFA/issues/69)**: a startup check that can hang when a model endpoint stops responding.

## How I build

- **Code decides, models advise.** Hard rules live in code. Anything that can't be undone goes through a gate the model can't skip.
- **Everything leaves a record.** Every input, decision, approval and action, with the model cost of each call.
- **Failures are expected.** Retries, runs that resume where they stopped, and evals that catch regressions before a change ships.
- **Delete scaffolding, keep controls.** As models improve, structure that patched old models goes. Approvals, limits and tests stay.

Built with AI coding agents, terminal first: Claude Code, Codex, OpenCode, Antigravity, Grok Build. I own the design, the tests and the judgment.

[erickpaniagua.com](https://erickpaniagua.com) · [sibyerick@gmail.com](mailto:sibyerick@gmail.com)
