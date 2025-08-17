# MDXX Pro — Trading Classroom Simulator (Live + Admin Override)

Features:
- Students: register → email code → login → wallets → trade
- Live Binance data for charts (1m BTCUSDT/ETHUSDT/LTCUSDT/BNBUSDT)
- Admin: monitor actions, edit balances, resend codes, **override** candles

Local run:
```
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python app.py
```

Deploy:
- Build: `pip install -r requirements.txt`
- Start: `python app.py`
- Set env vars from `.env.example`
