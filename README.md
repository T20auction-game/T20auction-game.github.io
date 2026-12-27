# 🏏 T20 Mega Auction 2027 — Live Multiplayer + AI Broadcast Engine

[![Play Live Now](https://img.shields.io/badge/▶%20PLAY%20LIVE%20NOW-t20auction--game.github.io-f59e0b?style=for-the-badge)](https://t20auction-game.github.io/)
[![Frontend](https://img.shields.io/badge/Frontend-React%20%2B%20TypeScript%20%2B%20Vite-38bdf8?style=flat-square)](#tech-stack)
[![Backend](https://img.shields.io/badge/Backend-FastAPI%20%2B%20Supabase-10b981?style=flat-square)](#tech-stack)

**👉 Play Live in Your Browser (Mobile & Desktop — No Download):** **[https://t20auction-game.github.io/](https://t20auction-game.github.io/)**

Host a live 10-franchise **T20 Mega Auction 2027** war-room with friends or autonomous AI General Managers. Built for real-time bidding wars with a broadcast-style interface, official salary-cap rules (₹120 Cr), Retention & Right-to-Match (RTM), Proxy Auto-Bid, Live Trades, Voice Auctioneer, Pitch XI Posters, Match Thrillers, and **2028 Mini-Auction Dynasty Carryover**.

![T20 Mega Auction 2027 Live War Room](./screenshots/2.jpg)

---

## 🚀 Auction Protocols & Formats

Choose how your room plays before opening the floor:

| Protocol / Format | Description |
| :--- | :--- |
| **Hybrid Online + Autonomous AI** | Play solo or with friends while AI GMs manage open franchises. Friends can join and **claim any AI seat mid-auction**. |
| **Mega Retention + RTM** | Lock in pre-auction retentions and trigger live **Right-to-Match (RTM)** counter-bid steals on former franchise stars. |
| **Classic Open Pool** | Every franchise starts from scratch with a full **₹120 Cr** purse and battles across the entire player pool. |

**Room Lengths & Timers:**
- **Mega (Full Pool):** 250+ players (45–60 min)
- **Mini (80 Stars):** Fast full-squad build (15–20 min)
- **Blitz (50 Marquee):** Rapid marquee showdown (8–10 min)
- **Bid Reset Timers:** Configurable `5s` (Blitz), `8s` (Broadcast), `10s` (Standard), or `15s` (Tactical)
- **Public Lobby & Private Rooms:** Join an open public arena in 1 tap or create a private invite-code room.

---

## 🧠 Dynamic AI Owner Personas

Every AI-controlled franchise bids with a distinct strategic identity rather than random clicks:

- **🦈 Aggressive Shark** — Drives marquee prices sky-high and forces rivals to overspend early.
- **🎯 Value Sniper** — Hunts undervalued all-rounders and bargains when rival purses thin out.
- **🔥 War Spoiler** — Inflates bids on targets other franchises desperately need.
- **⚡ Bowling First** — Prioritizes elite death bowlers, pacers, and wrist-spinners.
- **💥 Batting Heavy** — Stacks top-order power hitters and finishers early.
- **🐋 Late Whale** — Saves purse early to dominate the middle and accelerated sets.

---

## ✨ Key Features

- **Real-Time Authoritative Engine:** Server-managed bid timers, race-condition protection, and live Supabase state sync across all players.
- **Shortlist & Proxy Auto-Bid:** Set your secret max bid on target players and let the engine auto-bid for you up to your cap.
- **Live Trades & War-Room Chat:** Negotiate multi-player and cash trades with room-wide announcements while enforcing 25-player and 8-overseas limits.
- **Voice Auctioneer & Audio Cues:** Live callouts, gavel hits, and countdown sound effects.
- **Pitch XI Posters & Match Thrillers:** Build your Playing XI, generate shareable squad posters, and simulate head-to-head thrillers.
- **2028 Mini-Auction Carryover (Dynasty Mode):** Carry your 2027 squads and remaining purses forward into the 2028 season.
- **SEO & Social Preview Ready:** Configured with Open Graph / X preview cards, PWA manifest, and privacy-friendly Cloudflare Web Analytics.

---

## ⌨️ Desktop Keyboard Shortcuts

Keep your hands on the keyboard during intense bidding wars:

| Key | Action |
| :--- | :--- |
| **`Space`** | Place Bid |
| **`P`** | Pass on current player |
| **`S`** | Open Shortlist / Proxy Auto-Bid |
| **`U`** | View Player Pools |
| **`F`** | Open Franchise Overview |
| **`Esc`** | Close active modal / panel |

---

## 🛠️ Tech Stack

- **Frontend:** React, TypeScript, Vite, Tailwind CSS — hosted on **GitHub Pages** (`t20auction-game.github.io`)
- **Backend Engine:** Python 3, FastAPI, Uvicorn (`backend/main.py` & `backend/auction_engine.py`) — deployed on **Render**
- **Database & Realtime:** **Supabase** (PostgreSQL, Auth, Realtime subscriptions, Row Level Security)
- **Telemetry & Discovery:** Cloudflare Web Analytics, Google Search Console, Bing Webmaster Tools

---

## 💻 Local Development Setup

### 1. Clone the Repository
```bash
git clone [https://github.com/T20auction-game/T20auction-game.github.io.git](https://github.com/T20auction-game/T20auction-game.github.io.git)
cd T20auction-game.github.io
```

### 2. Frontend Setup
```bash
npm install
npm run dev
```
Create a `.env` file in the root directory:
```env
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
VITE_API_URL=[http://127.0.0.1:8000](http://127.0.0.1:8000)
```

### 3. Backend Setup (FastAPI Engine)
```bash
cd backend
pip install -r requirements.txt
python3 -m uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```
Set your backend environment variables (`SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY`) before starting Uvicorn.

---

## 🌐 Live Links

- **Play the Game:** [https://t20auction-game.github.io/](https://t20auction-game.github.io/)
- **Repository:** [https://github.com/T20auction-game/T20auction-game.github.io](https://github.com/T20auction-game/T20auction-game.github.io)

---

Built with 🏏 by **Afsal** ([`@afsalcricket-a11y`](https://github.com/afsalcricket-a11y)).
