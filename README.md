### Toolgram

**One OpenAI-compatible API. Every model. Pay per token with USDT on TON.**

[Toolgram](https://toolgram.app) is an AI API for developers who want one key instead of ten accounts. It speaks the OpenAI format, so your existing SDK works after changing the base URL and the key.

Prepaid, no card on file, from $2. Unused balance is refundable to the wallet you paid from.

- [API docs](https://toolgram.app/docs)
- [Python package](https://pypi.org/project/toolgram/)
- [Models and live prices](https://toolgram.app/models)
- [Status](https://toolgram.app/status)
- [Examples and quick start](https://github.com/tool-gram/toolgram-api)

```bash
curl https://toolgram.app/api/v1/chat/completions \
  -H "Authorization: Bearer $TOOLGRAM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"openai-gpt-oss-20b","messages":[{"role":"user","content":"Hello"}]}'
```