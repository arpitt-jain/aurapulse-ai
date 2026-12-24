<p align="center">
  <img src="./assets/logo.svg" alt="AuraPulse AI Logo" width="88" height="88" />
</p>

<h1 align="center">AURAPULSE AI</h1>

<p align="center">
  <strong>Trade without risk. Analyze with intelligence. Master the markets.</strong>
</p>

<p align="center">
  AuraPulse AI is a full-stack paper trading and financial intelligence platform featuring simulated order execution, real-time portfolio analytics, automated AI trade coaching, and a local RAG financial education assistant.
</p>

<p align="center">
  <a href="https://aipapertrading.vercel.app"><strong>Official Website</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/PratyushRaj03/aurapulse-ai/releases/download/v1.0.0/aurapulse-ai-source-v1.0.0.zip"><strong>Download Source Code (v1.0.0)</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/PratyushRaj03/aurapulse-ai/releases/tag/v1.0.0"><strong>Release Notes</strong></a>
</p>

---

## About the Project

**AuraPulse AI** helps learners and developers practice market execution and quantitative risk analysis with **₹10,00,000 in virtual paper capital** — zero real money, zero financial risk.

- **Virtual Order Execution**: Market and limit orders (buy/sell) with cash checks, holding cost averaging, and realized/unrealized P&L tracking.
- **Portfolio & Watchlist**: Live simulated stock quotes, custom watchlists, asset allocation charts, and historical timeframe views (`1D`, `1W`, `1M`, `3M`, `1Y`).
- **Performance & Risk Analytics**: Win/loss rate, profit factor, Sharpe ratio, volatility, maximum drawdown, position sizing, and buy/sell ratios.
- **AI Trade Coach**: Scores portfolio concentration, drawdown control, and strategy consistency with actionable behavioral feedback.
- **Single-Trade AI Review**: Educational breakdown of individual executed trades highlighting execution quality, risk exposure, and improvements.
- **RAG Financial Assistant**: Chat assistant backed by a local TF-IDF knowledge base covering core investing and risk-management concepts.
- **Zero-Config Demo Mode**: Runs out of the box without external API keys using simulated ticks and deterministic fallback intelligence.

---

## Technology Stack

- **Frontend**: React 18, Vite, Tailwind CSS, Framer Motion, Recharts, Lucide React
- **Backend**: Node.js, Express.js, WebSockets (`ws`), JWT, bcrypt
- **Database**: MongoDB with Mongoose *(plus built-in serverless demo-store fallback when `MONGODB_URI` is not set)*
- **AI Service**: Python, FastAPI, Uvicorn, scikit-learn (TF-IDF + cosine similarity RAG), NumPy
- **Deployment**: Vercel (static frontend + Node.js serverless API)

---

## Download Source Code

Source files are distributed cleanly as a sanitized release archive with **no API keys, credentials, `.env` files, `node_modules`, or virtual environments** included.

| Property | Value |
| --- | --- |
| **Archive** | `aurapulse-ai-source-v1.0.0.zip` |
| **Version** | `v1.0.0` |
| **Size** | `159.17 KB` (`162,989` bytes) |
| **Direct Download** | [Download aurapulse-ai-source-v1.0.0.zip](https://github.com/PratyushRaj03/aurapulse-ai/releases/download/v1.0.0/aurapulse-ai-source-v1.0.0.zip) |
| **SHA256** | `dc95c13d3d0dc8af221b3b299a5d219815199e4837743e8eb02c909e19f8323a` |

### Verify Checksum (Windows PowerShell)

```powershell
Get-FileHash .\aurapulse-ai-source-v1.0.0.zip -Algorithm SHA256
```

See [CHECKSUMS.txt](./CHECKSUMS.txt) and [CHANGELOG.md](./CHANGELOG.md) for verification details and release history.

---

## Quick Local Setup (After Extracting)

```bash
# 1. Install Node dependencies
npm run install:all

# 2. Configure environment files from the included .env.example templates
#    Set your own JWT_SECRET and (optionally) MONGODB_URI, MARKET_API_KEY, AI_API_KEY

# 3. Set up Python AI service
cd ai-service
python -m venv venv
# Windows PowerShell: .\venv\Scripts\activate
# macOS / Linux:      source venv/bin/activate
pip install -r requirements.txt
cd ..

# 4. Seed local MongoDB (optional, creates demo@example.com / Demo@123)
npm run seed

# 5. Run all services
npm run dev
```

Local ports:
- **Frontend**: `http://localhost:5173/`
- **Backend API**: `http://localhost:5000/api`
- **AI Service**: `http://127.0.0.1:8000/`

---

## Live Demo

Visit the official web app: **https://aipapertrading.vercel.app**

- **Demo Account**: `demo@example.com` / `Demo@123` *(virtual paper capital only; live preview uses an in-memory demo store when no database is attached)*

---

## Security & Disclaimer

- No API keys, private tokens, database URIs, or `.env` secrets are published in this repository or release archive. Users supply their own credentials via local `.env` files copied from `.env.example`.
- This is an **educational paper-trading platform**. It does not execute real financial transactions and does not constitute financial advice.

---

## Developer

**Pratyush Raj Srivastava**  
GitHub: [https://github.com/PratyushRaj03](https://github.com/PratyushRaj03)
