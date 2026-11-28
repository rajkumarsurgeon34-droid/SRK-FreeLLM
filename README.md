# SRK FreeLLM

**SRK FreeLLM** — one free AI API key for many AI providers, by **Dr. M. Rajkumar** (ShazVerse Technologies). Part of the SRK family of apps.

It joins the free tiers of many AI providers (Google Gemini, Groq, Cerebras, Mistral, OpenRouter, Cloudflare, Cohere, NVIDIA, Hugging Face and more) behind **one OpenAI-compatible `/v1` endpoint**. It picks a model for each request, switches to another provider when one hits its limit, and tracks usage so you stay inside the free caps. Your provider keys are stored encrypted on your own computer.

## Download (Windows 11)

1. Open the **Actions** tab → **Build SRK FreeLLM (Windows)** → latest green run → download **SRK-FreeLLM-Windows**.
   Or, for tagged versions, download from **Releases**.
2. Unzip and run `SRK-FreeLLM-Setup-x.y.z.exe`.
   Windows may show "Windows protected your PC" (the app is not code-signed) → **More info → Run anyway**.
3. SRK FreeLLM starts in the system tray (bottom-right, "S" icon). Click it → **Open dashboard**.

## First use

1. **Keys** page → paste the free API keys you have (e.g. Google AI Studio, Groq, OpenRouter).
2. Copy your **unified SRK FreeLLM key** from the dashboard.
3. Use it from any OpenAI-compatible app or SDK:

```python
from openai import OpenAI
client = OpenAI(base_url="http://localhost:3001/v1", api_key="YOUR_SRK_FREELLM_KEY")
r = client.chat.completions.create(model="auto", messages=[{"role": "user", "content": "Hello"}])
print(r.choices[0].message.content)
```

Endpoints include `/v1/chat/completions`, `/v1/embeddings`, `/v1/images/generations`, `/v1/audio/*`, `/v1/models`, Anthropic-style `/v1/messages`, and an MCP server at `/mcp`. Interactive docs: `http://localhost:3001/v1/docs`.

## Limits

Free tiers have caps: no top frontier models, variable speed, no guaranteed uptime, and quality can drop late in the day as models hit daily limits. Each provider's own terms of use still apply. Meant for personal use and experiments.

## Run from source (developers)

```bash
npm install
npm run dev            # dashboard on http://localhost:5173, API on :3001
npm run desktop:dist:win   # build the Windows installer (run on Windows)
```

## Credits

Based on [FreeLLMAPI](https://github.com/tashfeenahmed/freellmapi) by Tashfeen Ahmed, MIT License. The original README is kept in `README.upstream.md`.
