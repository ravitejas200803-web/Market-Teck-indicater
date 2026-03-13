import yfinance as yf
import pandas as pd
import pandas_ta as ta

def generate_market_teck_signals(ticker):
    df = yf.download(ticker, period="1y", interval="1d", progress=False)
    
    # 1. Calculate Indicators
    df['RSI'] = ta.rsi(df['Close'], length=14)
    macd = ta.macd(df['Close'], fast=12, slow=26, signal=9)
    df = pd.concat([df, macd], axis=1)
    
    # Rename columns for easier access
    df.columns = [c.replace('MACD_12_26_9', 'MACD').replace('MACDs_12_26_9', 'Signal_Line') for c in df.columns]

    # 2. Define Movement Logic
    # BUY: MACD crosses ABOVE Signal Line AND RSI > 35 (recovering)
    df['Buy_Signal'] = (df['MACD'] > df['Signal_Line']) & (df['MACD'].shift(1) <= df['Signal_Line'].shift(1)) & (df['RSI'] > 35)
    
    # SELL: MACD crosses BELOW Signal Line OR RSI > 70 (overbought)
    df['Sell_Signal'] = (df['MACD'] < df['Signal_Line']) & (df['MACD'].shift(1) >= df['Signal_Line'].shift(1)) | (df['RSI'] > 75)

    # 3. Filter for the most recent signals
    latest_signals = df[df['Buy_Signal'] | df['Sell_Signal']].tail(5)
    return latest_signals[['Close', 'RSI', 'Buy_Signal', 'Sell_Signal']]

# Test it on a popular penny/mid-cap stock
print(f"--- Market-Teck Signal Report ---")
print(generate_market_teck_signals('SUZLON.NS'))
