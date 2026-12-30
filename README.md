<div align="center">

<img src="./assets/trustlens-banner.svg" alt="TrustLens animated dark pattern scanner banner" width="100%" />

<br />

# 🔍 TrustLens
**See Through The Noise.**

[![FastAPI](https://img.shields.io/badge/Backend-FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Selenium](https://img.shields.io/badge/Scraping-Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white)](https://www.selenium.dev/)
[![Python](https://img.shields.io/badge/NLP_%26_Regex-Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![GitHub Pages](https://img.shields.io/badge/Frontend-GitHub_Pages-111315?style=for-the-badge&logo=github&logoColor=white)](https://ju-pyjanvi.github.io/TrustLens/)
[![Render](https://img.shields.io/badge/API-Render-2B7FFF?style=for-the-badge&logo=render&logoColor=white)](https://trustlens-cutx.onrender.com/docs)

<p>
  <strong>Dark Pattern Detection</strong> &nbsp;·&nbsp; <strong>Rule-Based NLP &amp; Regex</strong> &nbsp;·&nbsp; <strong>Live URL Scraping</strong> &nbsp;·&nbsp; <strong>Intent Breakdown Rings</strong>
</p>

*Transparent, Explainable Detection • Zero Black-Box Guessing • FastAPI + Selenium Backend*

<p>
  <a href="https://ju-pyjanvi.github.io/TrustLens/"><strong>Live Frontend</strong></a> &nbsp;·&nbsp;
  <a href="https://trustlens-cutx.onrender.com/docs"><strong>Backend API Docs</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/ju-pyjanvi/TrustLens"><strong>Repository</strong></a>
</p>

</div>

---

## 📌 What Is TrustLens?

> **TrustLens exposes the psychology websites hope you won't notice.** Paste marketing copy or drop in any URL to uncover urgency traps, social proof pressure, fear tactics, and framing biases—with plain-language explanations for every single flag.

Turning 18 and opening my first bank account was an exciting step into independence—until online shopping bombarded me with fake countdown timers, *"only 2 left!"* warnings, and pushy pop-ups designed to rush every decision. That sparked one question: *how many people fall for these tricks without realizing it?*

**TrustLens** was built to answer that—a transparent, rule-based analyzer powered by NLP, regex, and psychology research that turns manipulative web copy into clear, readable evidence.

---

## ✨ Key Features

| Feature | Description |
| :--- | :--- |
| **Live Website & Text Analysis** | Paste raw marketing copy or analyze any live URL—content is scraped, parsed, and returned in structured JSON |
| **Transparent Pattern Detection** | Flags **urgency tricks**, **social proof pressure**, **fear-based persuasion**, **framing bias**, **emotional nudges**, and **conversion tactics** |
| **Highlighted Evidence** | Pinpoints the exact phrase that triggered each rule so users can verify the flag themselves |
| **Plain-Language Explanations** | Breaks down the psychological tactic behind each match in clear, jargon-free English |
| **Intent Breakdown Rings** | Animated visualizations summarizing the overall psychological intent across the analyzed page |
| **Pattern Library** | Built-in reference guide to browse common dark patterns and learn how they operate |
| **Minimal Editorial UI** | Clean obsidian-and-white interface with Playfair Display & Inter typography built for credibility |

---

## 🔎 Dark Patterns Detected

| Tactic | Example Trigger | Psychological Mechanism |
| :--- | :--- | :--- |
| **Urgency & Scarcity** | *"Only 2 rooms left!"* / countdown timers | Artificial time pressure to bypass rational comparison |
| **Social Proof Pressure** | *"42 people are viewing this right now"* | Herd-behavior nudges implying demand or consensus |
| **Fear Tactics (FOMO)** | *"Offer expires in 02:14 — don't miss out"* | Loss-aversion framing to trigger impulsive checkout |
| **Framing Bias** | Highlighting savings while burying conditions | Asymmetric presentation that skews perceived value |
| **Emotional Nudges** | Guilt, shame, or desire-driven prompts | Exploiting affective triggers over product utility |
| **Conversion Tactics** | Pushy pop-ups, limited-time banners | Friction and visual hierarchy designed to force action |

---

## 🛠️ Architecture & Tech Stack

    TrustLens/
    ├── assets/
    │   └── trustlens-banner.svg   # Animated dark pattern scanner banner
    └── app/
        ├── main.py                # FastAPI entry point & route definitions
        └── frontend/
            └── index.html         # Static editorial UI (HTML5, CSS3, Vanilla JS)

| Layer | Technology |
| :--- | :--- |
| **Backend** | FastAPI, Uvicorn (ASGI server) |
| **Web Scraping** | Selenium, `webdriver-manager` (dynamic JS rendering), BeautifulSoup4, Requests |
| **Detection Engine** | Transparent, rule-based NLP + regex patterns grounded in dark-pattern research |
| **Frontend** | HTML5, CSS3 (custom design tokens), Vanilla JavaScript, Playfair Display & Inter |
| **Deployment** | GitHub Pages (frontend) + Render (backend API) |

---

## 🚀 Getting Started

### Prerequisites
- Python 3.8+
- `pip` and `git`

### Installation

    git clone https://github.com/ju-pyjanvi/TrustLens.git
    cd TrustLens

    python -m venv venv
    source venv/bin/activate     # macOS / Linux
    venv\Scripts\activate        # Windows

    pip install -r requirements.txt

### Run the Backend

    uvicorn app.main:app --reload

- API Server: `http://localhost:8000`
- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

### Run the Frontend

Open `app/frontend/index.html` directly in your browser, or serve it locally:

    python -m http.server 8080
    # Visit http://localhost:8080/app/frontend/

---

## 📡 API Endpoints & Examples

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/analyze-text` | Analyze marketing copy or website text |
| `POST` | `/analyze-url` | Scrape and analyze an entire website by URL |

**Analyze Text:**

    curl -X POST "http://localhost:8000/analyze-text" \
      -H "Content-Type: application/json" \
      -d '{"text": "Only 2 rooms left! People are viewing this now"}'

**Analyze URL:**

    curl -X POST "http://localhost:8000/analyze-url" \
      -H "Content-Type: application/json" \
      -d '{"url": "https://www.example.com"}'

---

## 🧩 Challenges & Solutions

| Challenge | How It Was Solved |
| :--- | :--- |
| **Inconsistent dark-pattern phrasing** | Iteratively tuned NLP and regex rules to reduce false positives and handle edge-case copy |
| **Dynamically rendered websites** | Moved beyond plain BeautifulSoup parsing to **Selenium** so JS-loaded content is captured accurately |
| **Credibility & visual tone** | Designed a calm, high-contrast editorial interface instead of loud warning banners |
| **Response speed vs. depth** | Balanced scraping/analysis depth with smooth intent-ring and pattern-card rendering |

---

## 🗺️ Future Roadmap

- [ ] Full-site crawling and behavioral logging
- [ ] Exportable reports (**PDF**, **CSV**, **JSON**)
- [ ] Expanded taxonomy of dark-pattern categories
- [ ] Browser extension for real-time on-page detection
- [ ] Research and watchdog-friendly batch analysis tools

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m "Add amazing feature"`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📬 Contact & Links

- **Email:** janviupreti08@gmail.com
- **Live Frontend:** https://ju-pyjanvi.github.io/TrustLens/
- **Backend API Docs:** https://trustlens-cutx.onrender.com/docs
- **License:** MIT — see `LICENSE` for details

---

<div align="center">
  <strong>Empower yourself to see through manipulation and make informed decisions online with TrustLens.</strong><br />
  <sub><em>Restoring trust, one website at a time.</em></sub>
</div>
