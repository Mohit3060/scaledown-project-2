📈 Simple Trading Agent:-
This project is a basic automated trading agent built using Python.
It fetches real cryptocurrency market data using an API key, analyzes recent price movement, and generates a simple BUY / SELL / HOLD decision.

The main goal of this project is to learn how automated trading works without using complex machine learning models or advanced strategies.

🚀 Features
Fetches real market data using Alpha Vantage API

Secure API key handling using environment variables

Uses data compression by analyzing only recent prices

Simple and clear trend-based logic


🛠️ Tech Stack
Python

Alpha Vantage API

Pandas

Requests

python-dotenv

⚙️ How It Works
The program connects to the Alpha Vantage API using an API key

It fetches daily cryptocurrency price data

Only the most recent price values are used for analysis

The system checks if the price trend is going up or down

A trading decision is displayed

