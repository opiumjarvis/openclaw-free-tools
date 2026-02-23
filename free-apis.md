# Free APIs for Automation

## Public APIs (No Auth Required)

### REST Countries
- **URL:** `https://restcountries.com/v3.1/all`
- **Limits:** Unlimited
- **Use:** Country data, flags, currencies, languages

### JokeAPI
- **URL:** `https://v2.jokeapi.dev/joke/Any`
- **Limits:** None
- **Use:** Random jokes

### Cat Facts
- **URL:** `https://catfact.ninja/fact`
- **Limits:** None
- **Use:** Random cat facts

### Agify.io
- **URL:** `https://api.agify.io?name=michael`
- **Limits:** None
- **Use:** Predict age by name

### Genderize.io
- **URL:** `https://api.genderize.io?name=linda`
- **Limits:** None
- **Use:** Predict gender by name

---

## Weather & Geolocation

### Open-Meteo (Free Forever)
- **URL:** `https://api.open-meteo.com/v1/forecast?latitude=52.52&longitude=13.41&current_weather=true`
- **Limits:** Unlimited, no API key
- **How to Use:**
```python
import requests
weather = requests.get("https://api.open-meteo.com/v1/forecast?latitude=40.71&longitude=-74.00&current_weather=true").json()
print(weather["current_weather"]["temperature"])
```

**Alternatives:** OpenWeatherMap (limited free tier), WeatherAPI

### IP Geolocation
- **URL:** `http://ip-api.com/json/`
- **Limits:** 45 requests/minute
- **Use:** Get user location by IP

---

## Finance & Crypto

### CoinGecko (Free)
- **URL:** `https://api.coingecko.com/api/v3/simple/price?ids=bitcoin&vs_currencies=usd`
- **Limits:** 10-30 calls/minute (free)
- **How to Use:**
```python
import requests
btc = requests.get("https://api.coingecko.com/api/v3/simple/price?ids=bitcoin&vs_currencies=usd").json()
print(btc["bitcoin"]["usd"])
```

**Alternatives:** CoinMarketCap, CryptoCompare

### Exchange Rate API
- **URL:** `https://api.exchangerate-api.com/v4/latest/USD`
- **Limits:** Unlimited
- **Use:** Currency conversion

---

## Data & Information

### Wikipedia API
- **URL:** `https://en.wikipedia.org/api/rest_v1/page/summary/TOPIC`
- **Limits:** Reasonable use
- **How to Use:**
```python
import requests
data = requests.get("https://en.wikipedia.org/api/rest_v1/page/summary/Python").json()
print(data["extract"])
```

**Alternatives:** Wikidata, DBpedia

### Numbers API
- **URL:** `http://numbersapi.com/42?json`
- **Limits:** None
- **Use:** Facts about numbers

### Public Holidays API
- **URL:** `https://date.nager.at/api/v3/PublicHolidays/2025/US`
- **Limits:** None
- **Use:** Get public holidays

---

## Automation & Utilities

### Pastebin API
- **URL:** `https://pastebin.com/api/api_post.php`
- **Limits:** 10 pastes/24h (free guest)
- **Use:** Store & share text snippets

### File.io
- **URL:** `https://file.io`
- **Limits:** 5GB file limit, auto-delete
- **Use:** Temporary file sharing

### Transfer.sh
- **URL:** `https://transfer.sh/`
- **Limits:** Up to 10GB per file
- **Use:** Command-line file sharing

```bash
curl --upload-file ./file.txt https://transfer.sh/file.txt
```

### Webhook.site
- **URL:** `https://webhook.site`
- **Limits:** 100 requests/hour (free)
- **Use:** Test webhooks, capture requests

---

## AI & ML (Free Tier)

### HuggingFace Inference (Free)
- **URL:** Use `huggingface.co/api` endpoints
- **Limits:** See [free-ai-models.md](./free-ai-models.md)
- **Use:** Text generation, translation, embeddings

### Clipdrop API (Free Tier)
- **URL:** `https://api.clipdrop.io`
- **Limits:** 100 free requests/day
- **Use:** Image generation, cleanup

---

## Complete Lists

- **[public-apis.dev](https://publicapis.dev)** - 1400+ free APIs
- **[github.com/public-apis/public-apis](https://github.com/public-apis/public-apis)** - Curated list
- **[RapidAPI](https://rapidapi.com)** - Many freemium APIs

---

## Automation Ideas

| Automation | APIs Needed |
|------------|-------------|
| Weather alerts | Open-Meteo + Email |
| Crypto dashboard | CoinGecko + Webhook |
| News summarizer | NewsAPI + LLM |
| Country info bot | REST Countries + Telegram |
