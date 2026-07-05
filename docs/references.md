# References

These projects are references, not vendored dependencies yet.

## Connection Layer

### python-sc2 / burnysc2

- Repo: https://github.com/BurnySc2/python-sc2
- Role: Python binding and runtime wrapper for the StarCraft II API.
- Provides: SC2 client launch/connect, websocket protocol handling, BotAI, run_game, maps, units, and the game loop.
- Why it matters: this is the core transport and local match execution layer.

## Bot Framework

### ares-sc2

- Repo: https://github.com/AresSC2/ares-sc2
- Role: Higher-level bot framework built on top of python-sc2 / burnysc2.
- Provides: AresBot, managers, behaviors, build order runner, macro/combat helpers, unit roles, placement, pathing, cache, and performance helpers.
- Why it matters: this is a strong candidate foundation for autonomous bots that agents can steer through high-level commands.

## Commander Interface Demo

### Asklear/code-agent-sc2

- Repo: https://github.com/Asklear/code-agent-sc2
- Role: Public demo of a coding agent steering an ares-sc2 bot through a small command channel.
- Relevant ideas: state.json / orders.json, constrained command vocabulary, low-frequency high-level commands, state snapshots for the agent, and bot-owned micro.
- Caution: the current project shape is a single StarCraft II bot and commander demo. This repo should generalize player count, agent types, and game support instead of copying those product boundaries.

## Design Notes

- Keep agent decisions low-frequency and high-level.
- Keep mid- and high-frequency behavior deterministic inside the bot.
- Separate state and order channels per player or agent to preserve fog of war and avoid information leaks.
- Do not encode LLM, StarCraft II, or two-player assumptions into top-level architecture names.
