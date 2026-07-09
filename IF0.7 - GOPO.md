---
id: IF0.7
name: GOPO
type: idea-file
parents:
  - ../IF0 - Idea Files.md
status: active
maintainers:
  - Zemm111
created: 2026-07-03
---

# GOPO

> Governable Onchain Policy Object. General infrastructure for agent-driven projects: puts policy files onchain, makes them readable to agents, and governable by any contract structure.

## What a GOPO is

A GOPO (Governable Onchain Policy Object) is an onchain contract that holds a policy file — a text document that instructs agents how to operate. While it originated for autonomous company Credit Agents (telling them how to evaluate contributions and mint Credits), the pattern generalizes to any agent-driven system that needs governable, deterministic policy access.

This is where policy lives: onchain, versionable, readable by agents, and governable by whatever structure the project chooses (multisigs, DAOs, Hats Protocol, or any governance layer).

A GOPO does four things:

1. **Stores policy text onchain** — the full policy content (e.g., `policy.md`), accessible to agents via a simple read function.
2. **Allows governed edits** — policy updates go through whatever governance the project sets (a multisig, a DAO vote, Hats-based roles, custom contracts).
3. **Associates with keys** — each GOPO declares what it represents (a repo URL, a contract address, an idea file path, or other identifiers).
4. **Optionally locks** — once a policy is finalized, a GOPO can be made immutable for provable commitment.

**Example use case (Idea Files):** The Credit Agent for an autonomous company reads the project's GOPO, pulls the current policy version, and uses it to determine how Credits mint. Governance updates the GOPO; the agent reads the update; the credit graph adjusts accordingly.

**Broader applications:** Any agent system that needs governable instructions — DAO execution bots, automated treasury managers, protocol parameter controllers, cross-chain bridges, or future agent infrastructures we haven't imagined yet.

## Why this is interesting

As agents become capable of managing complex systems, they need deterministic instruction sets — policies that tell them how to behave. Right now, these policies typically live offchain (GitHub repos, docs sites, hardcoded prompts). That works for simple cases, but it creates three problems as systems mature:

**Agents need deterministic access.** If an agent has to clone a repo and parse a file path every time it runs, the system has a dependency on external availability (GitHub, IPFS, Arweave) and a surface for manipulation (swapping files between execution passes). Onchain storage makes the policy canonical and tamper-evident.

**Governance needs a clean target.** Systems want to govern their agent policies — change parameters, update decision criteria, adjust operational bounds. If the policy lives offchain, governance becomes a GitHub merge permission or API key access. That works for small teams; it doesn't work when systems graduate to real decentralized ownership (multisigs, DAOs, token-holder votes, delegated roles). A GOPO gives governance a single onchain target that can compose with any existing governance tool.

**Policies are verbose.** A good policy for an agent can be several kilobytes — decision rubrics, operational hierarchies, weighting logic, edge cases, examples. Most onchain text storage assumes tweets or short captions. A GOPO needs to handle real documents, and it needs to make them economically feasible for projects to put onchain without burning their treasury.

GOPOs solve all three. They're the primitive that makes agent policy governable, auditable, and deterministic — for any project, not just Idea Files.

## What's essential

**Text capacity.** GOPOs must handle multi-kilobyte policy files. A minimal rubric might be 2 KB; a mature project's policy could be 10–20 KB. The contract needs storage structures that make this feasible and readable.

**Simple read interface.** An agent should call one function — `getPolicy(address gopo)` — and receive the current policy text. No pagination, no IPFS pointers, no offchain dependencies. Onchain, synchronous, deterministic.

**Governed write interface.** Policy updates go through the governance layer the project chooses. The GOPO should work with any access-control pattern: a single owner, a multisig, a DAO contract, Hats Protocol roles, or future governance tools. The GOPO doesn't implement governance; it enforces whatever the access-control layer says.

**Versioning.** When a policy updates, the GOPO should keep the prior version and emit an event with the change. Agents can log which policy version was used for each execution pass, and disputes can reference specific versions. Immutable history, mutable state.

**Association keys.** Each GOPO declares what it represents. Common associations: a repo URL, a Credit contract address, an idea file path. Registries can index GOPOs by these keys so projects can find their policy and agents can verify they're reading the right one.

**Optional finality lock.** Some policies are meant to be immutable once set — a project's genesis policy, a network invariant, a commitment made to early contributors. The GOPO should support a one-way lock that prevents further edits. Default: unlocked and governable.

## Notes on building it

The GOPO is a smart contract. For Idea Files, deployment would be on Base (same chain as Credits), but the pattern is chain-agnostic. Implementation questions to resolve:

**Text storage.** How to store verbose policy text onchain efficiently. Candidates: contract storage (simple but expensive), events (cheap but harder to query), a hybrid (metadata onchain, full text in emitted logs). Trade-off between read performance and deployment cost.

**Access control.** Use OpenZeppelin's `Ownable` or `AccessControl` as a base. The GOPO doesn't care what governance structure the owner uses — that's outside its scope. It just checks: does this caller have write permission? If yes, update policy. If no, revert.

**Version history.** Store each version's hash and timestamp in a mapping. Emit a `PolicyUpdated(version, previousHash, newHash, timestamp)` event. Full historical text may live in event logs rather than storage (cheaper).

**Association keys.** The GOPO should expose `repoURL()`, `creditContract()`, and `ideaFilePath()` view functions. These are set at deploy and optionally updateable by the owner. Registries use these to index GOPOs and map them to projects.

**Deployment pattern.** For Idea Files, projects likely deploy their GOPO at the same time they deploy their Credit contract (part of the graduation flow). The registry should track both addresses together.

Full spec should live in an orbit file when implementation begins. This idea file crystallizes the "what" and "why"; the orbit file is the "how."

## Open questions

**What onchain structure is best for storing multi-kilobyte text?** Contract storage is expensive; events are cheap but harder to read. A hybrid approach (summary onchain, full text in event logs) might be optimal. Needs research into EVM storage costs and agent read patterns.
