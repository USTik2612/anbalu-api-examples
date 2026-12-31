# Anbalu API Examples

> Official examples maintained by the Anbalu team. This repository is published by Anbalu itself, not by an independent third-party user.

[Anbalu](https://anbalu.top) is an OpenAI-compatible AI API gateway: one API key and one base URL to call mainstream large models (text and image generation; text billed per token, images per image, per the website).

- Website: https://anbalu.top
- Base URL (OpenAI-compatible): `https://app.anbalu.top/v1`
- Get an API key from the console linked on the website. Never commit a real key — the examples below use the `YOUR_API_KEY` placeholder / an environment variable.

## Quick start

### Python (OpenAI SDK)

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["ANBALU_API_KEY"],  # placeholder: set your own key
    base_url="https://app.anbalu.top/v1",
)

resp = client.chat.completions.create(
    model="sonnet-5.5",  # pick a model name exactly as listed on https://anbalu.top
    messages=[{"role": "user", "content": "Say hello in one sentence."}],
)
print(resp.choices[0].message.content)
```

### JavaScript (OpenAI SDK)

```js
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: process.env.ANBALU_API_KEY, // placeholder: set your own key
  baseURL: "https://app.anbalu.top/v1",
});

const resp = await client.chat.completions.create({
  model: "sonnet-5.5",
  messages: [{ role: "user", content: "Say hello in one sentence." }],
});
console.log(resp.choices[0].message.content);
```

### curl

```bash
curl https://app.anbalu.top/v1/chat/completions \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"sonnet-5.5","messages":[{"role":"user","content":"Say hello in one sentence."}]}'
```

## Using it from coding tools

Any client that lets you set an OpenAI-compatible base URL and API key can point at `https://app.anbalu.top/v1`:

- **Claude Code / Codex-style clients:** in the client's provider / API settings, set the base URL to `https://app.anbalu.top/v1`, paste your own Anbalu API key, and choose a model name exactly as listed on the website. Follow the step-by-step guide linked from https://anbalu.top ("使用指南") for the client you use, since menu names change between client versions.
- If a call returns 401, check the key and that the base URL ends with `/v1`; if it returns 429, check your balance / rate limits in the console. The website FAQ covers both cases.

## Pricing (source: official website)

Prices change; the website is authoritative: https://anbalu.top

Examples listed on the website at the time of writing (CNY per 1M tokens, input / output / cache hit):

| Model | Input | Output | Cache hit |
|---|---|---|---|
| sonnet-5.5 | ¥0.50 | ¥2.50 | ¥0.025 |
| chatgpt-6.2-sol | ¥0.24 | ¥1.20 | ¥0.012 |

Always re-check the current price and grouping on https://anbalu.top before relying on these numbers.

## Disclosure

Maintained by the Anbalu team as official documentation/examples. No trial, pricing, or support terms are promised here — see https://anbalu.top for current terms.

## Resources

- Website: https://anbalu.top
- Guide (使用指南): https://anbalu.top/guide/
- Tutorials (新手教程): https://anbalu.top/tutorials/
- Pricing (价格明细): https://anbalu.top/pricing/




