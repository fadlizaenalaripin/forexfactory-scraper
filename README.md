# 🚀 ForexFactory Realtime Trade Scraper
> **Node.js** • Realtime • JSON Output • Auto-detect New Trades

![Status](https://img.shields.io/badge/Status-Live%20%26%20Working-brightgreen)
![Node](https://img.shields.io/badge/Node.js-v18%2B-green)
![License](https://img.shields.io/badge/License-Private-red)

---

## 📌 Overview

A realtime trade feed scraper for **ForexFactory.com** that automatically detects new trades every few seconds and outputs structured JSON data — without relying on naive Selenium scraping.

Built by reverse-engineering ForexFactory's internal polling mechanism for a faster, lighter, and more stable solution.

---

## ✅ Features

| Feature | Description |
|--------|-------------|
| ⚡ Realtime Detection | Detects new trades every ~3 seconds |
| 📊 Structured Output | Clean JSON with all required fields |
| 🔄 Auto-reconnect | Handles disconnections gracefully |
| 🧠 Smart Parsing | Extracts direction: opened, closed, scale in/out |
| 💾 Persistent Storage | Saves all trades to `trades.json` |
| 🛡️ Anti-block Approach | Does NOT use naive Selenium — uses internal endpoint |

---

## 📊 Sample JSON Output

```json
{
  "last_update": "2026-04-28T15:25:23.601Z",
  "total_captured": 598,
  "trades": [
    {
      "pairname": "Gold/USD",
      "action": "BUY",
      "direction": "Opened Long",
      "price": "4,576.04",
      "tradername": "Pierooo"
    },
    {
      "pairname": "EUR/USD",
      "action": "SELL",
      "direction": "Closed Long",
      "price": "1.1712",
      "tradername": "JammyKwan"
    },
    {
      "pairname": "USD/JPY",
      "action": "SELL",
      "direction": "Opened Short",
      "price": "159.60",
      "tradername": "boblizm"
    },
    {
      "pairname": "Gold/USD",
      "action": "SELL",
      "direction": "Scaled Out",
      "price": "4,572.7",
      "tradername": "Pierooo"
    }
  ]
}
```

---

## 📸 Live Demo

### Visual Dashboard
![Dashboard Overview](asset/foto1.png)

### Realtime Monitoring
![Realtime Feed](asset/foto2.png)

### Live Data Update Process
[![Watch Live Demo](https://img.shields.io/badge/YouTube-Watch%20Video%20on%20Drive-red?style=for-the-badge&logo=googledrive)](https://drive.google.com/file/d/1dFjhVZdZHmpa9oZK0yY7AQZCrIlyfsh-/view?usp=sharing)

> ✅ Running live — Captured trades auto-updating every 5 seconds on Visual Dashboard.

---

## 🔧 Tech Stack

- **Runtime**: Node.js v18+
- **Browser Automation**: Puppeteer (headless Chrome)
- **HTML Parsing**: Cheerio
- **HTTP Client**: Axios

---

## 🎯 Data Extracted

| Field | Example | Description |
|-------|---------|-------------|
| `pairname` | `Gold/USD`, `EUR/USD`, `XAU/USD` | Currency/commodity pair |
| `action` | `BUY`, `SELL` | Trade direction |
| `direction` | `Opened Long`, `Opened Short`, `Scaled Out`, `Closed Long` | Trade event type |
| `price` | `4,576.04` | Entry/exit price |
| `tradername` | `Pierooo` | ForexFactory username |

---

## ⚙️ How It Works

```
1. Connect to ForexFactory trade page
2. Poll internal livedata endpoint every 3 seconds
3. Detect change in trade feed checksum
4. Fetch latest trade table HTML
5. Parse & extract trade data
6. Output to JSON + console
7. Repeat
```

> 💡 Uses ForexFactory's own internal polling mechanism — not naive page scraping. This makes it significantly faster and more reliable than Selenium-based approaches.

---

## 📬 Contact

**GitHub**: [github.com/fadlizaenalaripin](https://github.com/fadlizaenalaripin)

> 🔒 Full source code available upon project confirmation.
