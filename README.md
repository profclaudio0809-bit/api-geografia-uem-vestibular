# 🗺️ API Geografia UEM Vestibular

> Geography API for Brazilian university entrance exams (UEM/Paraná)  
> Available on [x402 Bazaar](https://x402bazaar.org) — Pay per call with USDC

## 📌 What is this?

A structured Geography API with 125 summaries designed for AI agents, 
tutors and educational platforms focused on Brazilian vestibular exams.

## 📚 5 Modules — 125 Summaries

| Module | Topics | Summaries |
|--------|--------|-----------|
| 🌍 Physical Geography | Climate, Hydrology, Relief, Soils, Biomes | 25 |
| 👥 Human Geography | Population, Urbanization, Migration, Economy | 25 |
| 🌲 Geography of Paraná | Cities, Economy, Colonization, Environment | 25 |
| 🌐 Geopolitics | World Order, Conflicts, Energy, China | 25 |
| 🔴 Current Events | Wars, Climate Crisis, Geopolitics 2022-2026 | 25 |

## 🚀 How to Use
```bash
GET https://hook.us2.make.com/3qq4v57x1l3h6a12jw0f67dwxxvc?tema=climatologia
```

### Parameters
| Parameter | Type | Description |
|-----------|------|-------------|
| `tema` | string | Topic to search (e.g. "climatologia", "guerra russia") |

### Example Response
```json
{
  "tema": "Climatologia",
  "resumo": "O clima brasileiro é fortemente influenciado por massas de ar...",
  "palavras_chave": "massas de ar, El Niño, frente fria",
  "nivel": "Alta"
}
```

## 💰 Pricing

- **$0.05 per call** — paid in USDC
- **No subscription** — pay only what you use
- **95% revenue** goes directly to provider

## 🔗 Links

- 📦 [x402 Bazaar Listing](https://x402bazaar.org/services?q=geografia)
- 🌐 [x402 Bazaar](https://x402bazaar.org)

## 🇧🇷 About

Built by a Brazilian educator to democratize 
access to structured educational content for AI agents.

Perfect for:
- AI tutors for vestibular preparation
- Study apps (Duolingo-style for Geography)
- Educational platforms targeting Brazilian students
- Developers building EdTech with AI
