# relay-tools

Two single-file browser tools for OpenAI-compatible APIs. No build step, no server, no tracking: open the HTML file, or use the hosted copy. Your API key is sent only to the base URL you type.

| Tool | File | Hosted |
|---|---|---|
| Relay checker: does a relay add a hidden, billed system prompt? Does it keep a persona and respect `max_tokens`? | `check.html` | https://tokenworks.dev/check/ |
| Subtitle translator: batch-translate an `.srt` or `.vtt` file, optional bilingual output | `subtitles.html` | https://tokenworks.dev/subtitles/ |

中文版：`check.zh.html`（https://tokenworks.dev/zh/check/ ）、`subtitles.zh.html`（https://tokenworks.dev/zh/subtitles/ ）。

## How the checker works

It sends 9 short chat completions: 5 one-line messages, 3 with a persona in the system prompt, 1 with `max_tokens: 20`. It then compares the billed `prompt_tokens` with what was sent. A one-line message billed at thousands of input tokens means something was added upstream.

It cannot prove which model answered or whether prompts are stored, and a relay can misreport token counts, so compare with what your balance was actually charged.

## How the subtitle translator works

The subtitle file is parsed in the page. Only the text lines are sent, 80 per request, as a JSON object; timestamps stay local. Missing lines are retried once, then left in the original language.

## Disclosure

These are maintained by the operator of tokenworks.dev, a paid API relay, and the forms default to that endpoint. Both tools work with any OpenAI-compatible provider. The TokenWorks standard route itself fails the hidden-prompt check; results are published at https://tokenworks.dev/guides/hidden-prompts/.

## License

MIT
