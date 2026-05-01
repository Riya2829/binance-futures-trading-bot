# Binance Futures Testnet Trading Bot

## Setup

1. Clone repo
2. Install dependencies:
   pip install -r requirements.txt

3. Create .env file:
   API_KEY=your_key
   API_SECRET=your_secret

## Run

### Market Order
python cli.py --symbol BTCUSDT --side BUY --type MARKET --quantity 0.01

### Limit Order
python cli.py --symbol BTCUSDT --side SELL --type LIMIT --quantity 0.01 --price 60000

## Features
- Market & Limit orders
- CLI input
- Logging to file
- Error handling

## Assumptions
- Binance Futures Testnet is active
- API keys are valid