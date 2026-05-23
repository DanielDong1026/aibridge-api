# 🚀 AIBridge API

> **One API key. 14+ AI models. OpenAI-compatible.**

AIBridge is a unified AI API gateway that gives you access to **14+ models** (DeepSeek, Qwen, GLM-4, Kimi...) with a **single API key** and **OpenAI-compatible format**.

---

## ✨ Why AIBridge?

- 🔑 **One Key, Many Models** — DeepSeek V4, Qwen3, GLM-4, Kimi... all in one place
- 🔌 **OpenAI-Compatible** — Drop-in replacement for `openai` SDK
- 💰 **Cost-Effective** — Access flagship models at a fraction of the cost
- 📊 **Real-Time Dashboard** — Monitor usage, tokens, latency
- 🔐 **Secure** — API key management, rate limiting, request logs

---

## 🚀 Quick Start

### Python

```python
from openai import OpenAI

client = OpenAI(
    api_key="your_aibridge_key",
    base_url="https://aibridge-api.com/v1",
)

response = client.chat.completions.create(
    model="deepseek-v4-pro",
    messages=[{"role": "user", "content": "Hello!"}],
)
print(response.choices[0].message.content)

