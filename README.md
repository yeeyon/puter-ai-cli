# Puter AI CLI

A command-line chat and coding assistant powered by AI models through Puter.js.
Chat once or interactively, choose a model, or ask the coding agent to read,
write, and run code in a project.

## Install and run

Install Node.js and npm, then run from this repository:

```sh
npm install
npm start -- --help
npm start -- chat "Hello!"
```

To use the `puter-ai` bin directly, link the package locally:

```sh
npm link
puter-ai --help
puter-ai chat "Hello!"
```

You need a [Puter account](https://puter.com) and a Puter auth token to use AI
features. Sign in to Puter, open your browser's developer console, and run
`puter.auth.getToken()`. Configure the returned token locally with
`puter-ai auth <token>`. Keep your token private.

## Commands

| Command | Description |
| --- | --- |
| `chat <prompt>` | Send a prompt; supports model selection and streaming. |
| `interactive` (aliases: `i`, `repl`) | Start a multi-turn chat session. |
| `auth [token]` | Save a Puter token or show authentication status. |
| `models` | List popular available AI models. |
| `set-model <model>` | Set the default AI model. |
| `code` (aliases: `agent`, `c`) | Start the interactive coding agent. |
| `do <prompt>` | Execute a one-shot coding task. |

Use `puter-ai <command> --help` for command options, or
`npm start -- <command> --help` without linking. Coding-agent commands can modify
files and run commands, so review their actions.

## License

MIT. See [LICENSE](LICENSE).
