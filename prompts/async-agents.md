---
description: Delegate work to async subagents when it speeds things up (default model per skill)
---
Load the `async-agents` skill. The user explicitly invokes it, which counts as authorization to delegate. Delegate whatever parts of the task benefit from running elsewhere or in parallel, and do the rest inline. Task (pi drops quotes and line breaks from slash arguments, so read it for intent and ask if an exact string matters): $@
