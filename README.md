# wotann-workflow

> **Not developed.** This was an early plan. The repository has no working code, and the features below were never finished.

Deterministic multi-agent orchestration for any agent harness.

Write a workflow as a small JavaScript module using `agent()`, `parallel()`, and `pipeline()`, then run it with the agents you already use: Claude Code, Codex CLI, opencode, Ollama, LM Studio, or a raw model API.

- **Durable runs**: every agent call is journaled; resume across restarts with prefix caching
- **Role-based routing**: planner, coder, reviewer, verifier mapped to different backends and models, with fallback chains
- **Budget checkpoints**: hard token, dollar, and wall-clock limits; runs pause for a decision instead of burning through
- **Weak-model harness**: schema-constrained outputs, repair loops, voting, and verification gates that make small models reliable
- **No lock-in**: one workflow file runs from any skills-aware harness, CI, or a bare terminal


## License

Apache-2.0
