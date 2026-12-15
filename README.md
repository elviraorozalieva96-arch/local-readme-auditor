# Local AI README Auditor

A fully local, zero-cost AI assistant for auditing `README.md` documentation using Ollama (`qwen2.5-coder:7b`), OpenCode custom skills, and a Git `pre-commit` hook.

## Installation

1. Install [Ollama](https://ollama.com) and pull the model:
   ```bash
   ollama pull qwen2.5-coder:7b
   ```
2. Copy `hooks/pre-commit` to `.git/hooks/pre-commit` and make it executable.

## Usage

Run an audit manually via OpenCode or Ollama:

```bash
opencode run "audit README.md" -m local-ollama/qwen2.5-coder:7b
```

## License

MIT

## Contributing

Pull requests are welcome. Please ensure your README passes the local AI audit before committing.
