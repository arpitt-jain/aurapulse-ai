# Changelog

## v1.0.0 — 2026-12-24

- Initial public release of **AuraPulse AI** packaged as a clean, sanitized source archive (`aurapulse-ai-source-v1.0.0.zip`).
- Full-stack paper trading terminal (React 18 + Vite + Tailwind CSS, Express.js + WebSockets, MongoDB/Mongoose, FastAPI TF-IDF RAG service).
- Fixed `scipy.sparse` truthiness crash in local RAG query pipeline and added root `/` status route to the AI service.
- Fixed limit `BUY` order execution ordering, order validation, HTTP status propagation, and stripped password hashes from profile updates.
- Fixed React Rules of Hooks crash in `BuySellModal`, watchlist status loading on `StockDetail`, return percentage formatting on `Dashboard`, API error messaging on `Login`/`Register`, and added missing favicon.
- Added production-ready Vercel configuration with SPA fallback routing and serverless demo-store fallback so the live demo signs in immediately without requiring a database URI.
- Sanitized `.env.example` templates and source archive with zero API keys, `.env` files, or secrets included.
