# Free AI Models & LLM APIs

## Google's Gemini API

**Free Tier Limits:**
- 15 RPM (requests per minute)
- 1M tokens/day
- Requires Google Cloud account (free $300 credit)

**How to Set Up:**
1. Go to [Google AI Studio](https://aistudio.google.com/app/apikey)
2. Create an API key
3. Start making requests:
```python
import google.generativeai as genai
genai.configure(api_key="YOUR_API_KEY")
model = genai.GenerativeModel("gemini-1.5-flash")
response = model.generate_content("Hello!")
```

**Alternatives:** OpenAI (limited), Anthropic (waitlist), xAI Grok

---

## HuggingFace Inference API

**Free Tier Limits:**
- 1 request/second
- 500K tokens/minute
- 1B tokens/month
- Models <10GB

**How to Set Up:**
1. Get free token from [HuggingFace](https://huggingface.co/settings/tokens)
2. Use inference endpoint:
```python
from huggingface_hub import InferenceClient
client = InferenceClient("meta-llama/Llama-3.2-1B-Instruct", token="YOUR_TOKEN")
response = client.chat_completion(messages=[{"role": "user", "content": "Hello"}])
```

**Alternatives:** Replicate (pay-as-you-go), Together.ai

---

## AI/ML API

**Free Tier Limits:**
- 50,000 free credits on signup
- Full model catalog access
- No credit card required

**How to Set Up:**
1. Sign up at [aimlapi.com](https://www.aimlapi.com)
2. Get API key from dashboard
3. Use their unified API:
```python
import requests
response = requests.post(
    "https://api.aimlapi.com/v1/chat/completions",
    headers={"Authorization": "Bearer YOUR_API_KEY"},
    json={"model": "gpt-4o", "messages": [{"role": "user", "content": "Hello"}]}
)
```

**Alternatives:** OpenRouter, LiteLLM

---

## OpenRouter (Aggregated)

**Free Tier Limits:**
- Varies by model (many free models available)
- Free tier on select models: ~1000 req/day

**How to Set Up:**
1. Sign up at [openrouter.ai](https://openrouter.ai)
2. Get API key
3. Call any model:
```python
import requests
response = requests.post(
    "https://openrouter.ai/api/v1/chat/completions",
    headers={"Authorization": "Bearer YOUR_KEY", "HTTP-Referer": "https://yoursite.com"},
    json={"model": "microsoft/phi-3-mini-128k-instruct", "messages": [{"role": "user", "content": "Hi"}]}
)
```

**Alternatives:** Azure OpenAI, AWS Bedrock

---

## Groq (Fast Inference)

**Free Tier Limits:**
- Very generous free tier
- ~200 RPM for most models
- No credit card required

**How to Set Up:**
1. Sign up at [groq.com](https://groq.com)
2. Get API key
3. Enjoy fast inference:
```python
import requests
response = requests.post(
    "https://api.groq.com/openai/v1/chat/completions",
    headers={"Authorization": "Bearer YOUR_KEY"},
    json={"model": "llama-3.1-70b-versatile", "messages": [{"role": "user", "content": "Hello"}]}
)
```

**Alternatives:** Fireworks AI, Anyscale
