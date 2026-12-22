# Telegram Order Bot

A Telegram bot that collects customer orders and saves them automatically to Excel, so small businesses stop losing orders in chat.

## Problem
Businesses taking orders on chat manually copy names and items into notebooks or spreadsheets. Orders get missed, duplicated, or typed wrong.

## Solution
Customer chats with the bot, bot collects name and order step by step, then saves it to Excel with date and time automatically.

## Features
- Guided order conversation
- Collects customer name and order details
- Saves orders to Excel automatically
- Timestamp for every order
- No manual data entry

## Tech Stack
- Python
- python-telegram-bot
- openpyxl

## How It Works
1. Customer starts the bot
2. Bot asks for name
3. Bot asks for order
4. Order is saved to orders.xlsx
5. Business owner checks Excel for new orders

## Setup
1. Clone this repo
2. Install dependencies: pip install python-telegram-bot openpyxl
3. Add your Telegram bot token in a .env file
4. Run: python bot.py

## Future Improvements
- Order confirmation message
- Daily sales summary
- Google Sheets sync
- Admin notification for new orders
