# Hi, I build with local AI

I like putting open models to work on a single consumer GPU, and I work with **Grok Bot** as an agentic dev partner: it reads, patches and tests code with me while the models run on my own machine (RTX 5080, 16 GB).

## What I'm building

- **[ace-step-ui-extras](https://github.com/fichcedr2510/ace-step-ui-extras)**: a tested patch series and 66-preset pack for the ACE-Step UI (multi-reference style mixing, license-aware catalog search, preset picker, A/B rating)
- **[sillytavern-voicecast](https://github.com/fichcedr2510/sillytavern-voicecast)**: per-speaker voices for SillyTavern plus a zero-dependency proxy for the xAI (Grok) TTS API
- **[comfyui-agent-bridge](https://github.com/fichcedr2510/comfyui-agent-bridge)**: a stdlib-only MCP server that lets a local LLM agent drive ComfyUI and swaps VRAM between the LLM and the renderer

## Stack

Python, TypeScript/React, Node.js, ComfyUI, LM Studio, MCP, xAI Grok API, SillyTavern, ACE-Step.

## How I work

Small, tested changes; patches instead of forks where possible; credit to upstream projects; no secrets in repos.
