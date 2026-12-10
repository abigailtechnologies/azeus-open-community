# Logical architecture

This is a public design overview, not production topology.

```text
Conversation workspace → Azeus Core
                         ├─ Conversation engine → chosen storage
                         └─ Authorized context → model selection → provider interface
                            → compatible local endpoint OR selected hosted provider
Azeus Core → Open, operator-managed  |  Cloud, managed
```

The thread and the inference request are separate. Switching models is designed to carry only authorized context and respect the chosen model's limits. Self-hosted storage does not make hosted inference local. Open is designed without a mandatory Cloud account, specified infrastructure provider, compulsory telemetry or promotional branding. Modular interfaces are a design goal, not a stable extension API.

TypeScript, React, Next.js, pnpm and a PostgreSQL storage adapter are used in private development. The Vercel AI SDK is a selected direction, not a verified dependency of the current build. Public installation, supported configurations and exact interfaces still need release verification. No provider endorsement is implied.
