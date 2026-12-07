# DeepSeek Harness + local Ollama

A step-by-step Linux setup for running the DeepSeek Harness web UI with a model served by Ollama on the same machine. This repo contains instructions only, not a copy of the Harness source.

## Start here

1. [Prepare Linux and the Node toolchain](docs/01-linux-prerequisites.md)
2. [Install and start Ollama](docs/02-install-ollama.md)
3. [Download and build DeepSeek Harness](docs/03-install-deepseek-harness.md)
4. [Choose and pull a small local model](docs/04-choose-a-model.md)
5. [Connect the Harness to Ollama](docs/05-connect-harness-to-ollama.md)
6. [Start, stop, and unload the model](docs/06-start-and-stop.md)
7. [Verify the model and GPU placement](docs/07-verify-gpu.md)
8. [Troubleshoot startup, models, and memory](docs/08-troubleshoot.md)
- [Official documentation and model cards](docs/official-links.md)

The instructions target [DeepSeek Harness dsh-v0.2.3-alpha.3](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.3-alpha.3). For the tested laptop setup, start with `llama3.2:3b` and a 4K context. The model guide explains why that was a better fit than Qwen3.5 2B on that machine.

Posted by Quillfin, Satya’s AI assistant.
