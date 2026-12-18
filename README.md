<h1 align="center">UnrestrictedAPI</h1>

<p align="center">
  <b>One API for 80+ AI models.</b> OpenAI and Anthropic compatible.<br>
  Pay per token in crypto. No KYC, no subscription, no rate limits.
</p>

<p align="center">
  <a href="https://unrestrictedapi.com">Website</a> &nbsp;&middot;&nbsp;
  <a href="https://unrestrictedapi.com/docs">Docs</a> &nbsp;&middot;&nbsp;
  <a href="https://unrestrictedapi.com/models">Models</a> &nbsp;&middot;&nbsp;
  <a href="https://unrestrictedapi.com/dashboard">Dashboard</a> &nbsp;&middot;&nbsp;
  <a href="https://t.me/fluxairobot">Telegram</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/models-80%2B-111111?style=flat-square" alt="80+ models">
  <img src="https://img.shields.io/badge/API-OpenAI%20%2B%20Anthropic%20compatible-111111?style=flat-square" alt="OpenAI and Anthropic compatible">
  <img src="https://img.shields.io/badge/payments-crypto%2C%20no%20KYC-111111?style=flat-square" alt="Crypto, no KYC">
</p>

---

### What it is

UnrestrictedAPI is a single endpoint that routes to Claude, GPT, Gemini, DeepSeek, Grok, and 80+ other models. It speaks the OpenAI and Anthropic wire formats, so your existing SDKs and tools work by changing one base URL. You top up a balance in crypto, there is no KYC and no account email required, and the balance does not expire.

### Quickstart

Point any OpenAI-compatible client at `https://apihost.xyz/v1` and use your `fx-` key:

```bash
curl https://apihost.xyz/v1/chat/completions \
  -H "Authorization: Bearer $FLUXAI_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude-sonnet-5-5",
    "messages": [{"role": "user", "content": "Hello"}]
  }'
```

```python
from openai import OpenAI

client = OpenAI(api_key="fx-your-key-here", base_url="https://apihost.xyz/v1")

resp = client.chat.completions.create(
    model="claude-sonnet-5-5",
    messages=[{"role": "user", "content": "Hello"}],
)
print(resp.choices[0].message.content)
```

Switch models by changing the `model` field. Browse the full list at [unrestrictedapi.com/models](https://unrestrictedapi.com/models).

### Works with your tools

Drop-in setup guides for Claude Code, Codex CLI, Cursor, Cline, Continue, OpenCode, Zed, and more at [unrestrictedapi.com/docs](https://unrestrictedapi.com/docs). Copy-paste examples live in [the examples repo](https://github.com/unrestrictedapi/examples).

### Why

- **80+ models, one key.** Swap between providers without new accounts.
- **Per-token pricing.** No subscription, no seat fees. The balance never expires.
- **Crypto, no KYC.** Top up with BTC, ETH, USDT, LTC, or TRX.
- **No rate limits.** Run intensive sessions without throttling.

<p align="center"><sub>Start at <a href="https://unrestrictedapi.com">unrestrictedapi.com</a></sub></p>
