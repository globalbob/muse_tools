# Muse_Tools

Prompts for Muse, Meta's AI agent. Each prompt is a copy-and-paste
recipe for a task, such as adding a connector Muse does not ship with or
changing how Muse behaves in a chat.

## Prompts

| Prompt | What it does | Access |
|---|---|---|
| [Plaud connector](prompts/connectors/plaud.md) | Connects Plaud recordings, transcripts, and summaries | Read-only |
| [Terminal mode](prompts/modes/terminal-mode.md) | Turns a chat into a shell on Muse's sandbox VM | Muse's VM only |

## Folders

- `prompts/connectors/` adds outside services to Muse.
- `prompts/modes/` changes how Muse acts in a chat.

## How to use

1. Open the prompt file.
2. Read the "Before you start" section.
3. Copy the text inside the `Prompt` block into Muse.
4. Use a new side chat for mode prompts.

## Safety

- No prompt in this repo contains passwords, tokens, API keys, or client secrets.
- Connectors are set to the smallest set of tools that does the job.
  Read-only is the default.
- Endpoints point only to the vendor's official, documented servers.
  Check the linked vendor docs before you run a prompt.
- Review what a prompt asks Muse to do before you run it.
- Never paste secrets into a terminal-mode chat.

## Disclaimer

Independent project. Not affiliated with or endorsed by Meta, Plaud, or any
other vendor named here. Product names belong to their owners. Use at your
own risk.

## Contributing

Use [prompts/TEMPLATE.md](prompts/TEMPLATE.md) for new prompts.
Open an issue for bugs or broken endpoints.

## License

MIT. See [LICENSE](LICENSE).
