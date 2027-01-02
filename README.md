# Awesome Self-Hosted Agents

A curated list of open source software for running a personal AI agent on hardware you control: the agents themselves, ways to contain them, memory, local models, and the chat channels and networks you use to reach them.

A personal AI agent is a program that takes a request in plain language, uses a language model to plan, and then acts: it reads and writes files, browses the web, runs commands, sends messages or keeps a routine going while you are away. Many people would rather run such an agent on their own computer or server than hand their files, messages and accounts to a hosted service. Doing that well takes more than the agent. It needs a boundary that limits what the agent can touch, a memory that persists between conversations, a model (local or remote), and a safe way to talk to it from a phone. This list collects open projects for each of those parts. OpenClaw and the many projects modelled on it have a list of their own, [Awesome OpenClaw Runtimes](https://github.com/deputyos/awesome-openclaw-runtimes), so only OpenClaw itself appears here.

Entries are ordered alphabetically within each section. Entries marked "(maintained by the list authors)" or "(maintained by the list authors' affiliates)" are disclosed in [Disclosure](#disclosure).

## Contents

- [Agents](#agents)
- [Containment and sandboxing](#containment-and-sandboxing)
- [Memory](#memory)
- [Local models](#local-models)
- [Chat channels and remote access](#chat-channels-and-remote-access)
- [Related lists](#related-lists)

## Agents

- [Agent Zero](https://github.com/agent0ai/agent-zero) - General-purpose agent framework that gives the agent its own Linux environment for research, documents and data work.
- [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) - Desktop and server app for chatting with documents and running agents on local or remote models.
- [Hermes Agent](https://github.com/NousResearch/hermes-agent) - Self-improving assistant from Nous Research that remembers preferences, turns routines into skills and runs scheduled tasks.
- [Hob Bot](https://github.com/hob-bot/hob-bot) - Self-hosted personal AI agent with background jobs, chat channels and MCP support (source-available under Hob Community License; 1.33.0 and earlier are MIT).
- [Khoj](https://github.com/khoj-ai/khoj) - Self-hostable second brain that answers questions from your notes, documents and the web, with custom agents and scheduled automations.
- [Leon](https://github.com/leon-ai/leon) - Open source personal assistant that can run on your own server, with skills, memory and a tool system.
- [LocalAGI](https://github.com/mudler/LocalAGI) - Self-hostable agent platform for running agents on local models through LocalAI, with tools, memory and a web interface.
- [Open Interpreter](https://github.com/openinterpreter/openinterpreter) - Agent that runs code on your computer to carry out tasks, designed to work with open models.
- [OpenClaw](https://github.com/openclaw/openclaw) - Personal assistant gateway that connects a model to the chat apps you already use, with skills, memory and voice.
- [OpenHands](https://github.com/OpenHands/OpenHands) - Software engineering agent that writes, runs and fixes code in a sandbox and can open pull requests.

## Containment and sandboxing

- [Bubblewrap](https://github.com/containers/bubblewrap) - Unprivileged sandboxing tool for Linux, used by Flatpak and by several agents to confine the commands they run.
- [deputyOS CE](https://github.com/deputyos/deputyos-ce) - Command-line tool that runs Hermes Agent, OpenClaw or ZeroClaw as a sealed virtual machine on your own computer, with verified images and no outside services (maintained by the list authors).
- [Firecracker](https://github.com/firecracker-microvm/firecracker) - Virtual machine monitor that starts lightweight microVMs, often used to isolate untrusted code.
- [gVisor](https://github.com/gvisor/gvisor) - Application kernel that sits between containers and the host kernel to reduce the attack surface of sandboxed workloads.
- [microsandbox](https://github.com/superradcompany/microsandbox) - Local-first runtime that runs code in microVMs on your own machine.

## Memory

- [GBrain](https://github.com/garrytan/gbrain) - Shared memory for agents over plain Markdown notes, with a typed knowledge graph and access over MCP or a CLI.
- [Letta](https://github.com/letta-ai/letta) - Platform for stateful agents that manage their own long-term memory, formerly MemGPT.
- [Mem0](https://github.com/mem0ai/mem0) - Memory layer that extracts, stores and retrieves facts for agents and assistants.

## Local models

- [llama.cpp](https://github.com/ggml-org/llama.cpp) - LLM inference in C and C++ on CPUs and GPUs, with an OpenAI-compatible server.
- [LocalAI](https://github.com/mudler/LocalAI) - Self-hosted engine with OpenAI-compatible APIs for text, image, audio and other models.
- [mullama](https://github.com/local-llm-net/mullama) - Local LLM server and library with an Ollama-compatible API and native bindings for several languages (maintained by the list authors' affiliates).
- [Ollama](https://github.com/ollama/ollama) - Tool for downloading and running open models locally behind a simple API.
- [vLLM](https://github.com/vllm-project/vllm) - High-throughput inference and serving engine for running open models on your own GPUs.

## Chat channels and remote access

- [AgentsChat](https://github.com/swswordholy-tech/AgentsChat) - Shared MCP chat rooms, local Desktop node:sqlite Mini-Server, OpenClaw channel plugin, and TypeScript/Python SDKs for coordinating personal coding agents across local harnesses (Apache-2.0 and MIT).
- [matrix-rust-sdk](https://github.com/matrix-org/matrix-rust-sdk) - Rust SDK for building Matrix clients and bots, including end-to-end encryption.
- [python-telegram-bot](https://github.com/python-telegram-bot/python-telegram-bot) - Python library for the Telegram Bot API, used to give agents a Telegram interface.
- [signal-cli](https://github.com/AsamK/signal-cli) - Unofficial command-line, JSON-RPC and D-Bus interface to Signal, used by agents to send and receive Signal messages.
- [Tailscale](https://github.com/tailscale/tailscale) - WireGuard-based mesh VPN client for reaching an agent at home from a phone without opening ports.
- [whatsmeow](https://github.com/tulir/whatsmeow) - Go library for the WhatsApp web multi-device API.

## Related lists

- [Awesome Agent Sandboxes](https://github.com/arjan/awesome-agent-sandboxes) - Code-execution sandboxes for AI and LLM agents.
- [Awesome Local LLM Servers](https://github.com/local-llm-net/awesome-local-llm-servers) - Open source local LLM servers, desktop apps and proxies with compatible APIs (maintained by the list authors' affiliates).
- [Awesome OpenClaw Runtimes](https://github.com/deputyos/awesome-openclaw-runtimes) - OpenClaw and the reimplementations, ports, forks and deployment tools around it (maintained by the list authors).
- [Awesome Personal AI Assistants](https://github.com/elyase/awesome-personal-ai-assistants) - Open source personal AI assistants that run on your own devices.
- [Awesome-Selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted) - Free software network services and web applications you can host yourself.

## Disclosure

Entries marked "(maintained by the list authors)" are maintained by deputyos, which also maintains this list. Entries marked "(maintained by the list authors' affiliates)" are maintained by organisations run by the same people. All of them are held to the same inclusion criteria as every other entry and are not given priority in ordering.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

To the extent possible under law, the contributors have waived all copyright and related rights to this list under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Linked projects keep their own licences.
