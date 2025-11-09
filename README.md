# 🚀 PumpDetector Telegram Bot | ربات تلگرام هشدار پامپ و دامپ

A smart Telegram bot that monitors top cryptocurrencies in real time using the CoinGecko API.  
If any coin experiences a sudden pump (price rise) or dump (price fall) within a few minutes,  
the bot instantly sends an alert to your Telegram — including coin name, percent change, and volume.

ربات تلگرامی هوشمند که با استفاده از API سایت CoinGecko،  
تغییرات لحظه‌ای ارزهای دیجیتال را بررسی می‌کند.  
اگر ارزی رشد یا ریزش شارپی (پامپ یا دامپ) داشته باشد،  
ربات بلافاصله هشدار مربوط به آن را همراه با درصد تغییر و حجم معاملات در تلگرام ارسال می‌کند.

---

## 🧠 Technologies Used | تکنولوژی‌های استفاده‌شده

- Python 3.10+  
- Telebot (کتابخانه رسمی تلگرام پایتون)  
- CoinGecko API (دریافت داده‌های بازار کریپتو)  
- dotenv (مدیریت کلیدها و توکن‌ها)  
- threading (اجرای همزمان چک‌کردن بازار و ربات تلگرام)

---

## ⚙️ How It Works | نحوه عملکرد

1. The bot fetches live crypto market data every few minutes (default: 2 min).  
2. It compares new prices with the previous ones.  
3. If a coin rises or drops more than your defined threshold (e.g., 0.5%), it sends a Telegram alert.  
4. You’ll see the name, symbol, percent change, and trade volume.

نحوه عملکرد:  
1. هر ۲ دقیقه اطلاعات قیمت ۲۵۰ ارز برتر از CoinGecko گرفته می‌شود.  
2. قیمت فعلی با قیمت قبلی مقایسه می‌شود.  
3. در صورت رشد یا ریزش بیش از مقدار تعیین‌شده، هشدار در تلگرام ارسال می‌گردد.  
4. هشدار شامل نام ارز، نماد، درصد تغییر و حجم معاملات است.

---

## 🧩 Key Code Structure | ساختار اصلی کد

```python
def check_for_pumps():
    global previous_prices
    data = get_market_data()

    for coin in data:
        coin_id = coin["id"]
        price = coin["current_price"]
        if coin_id in previous_prices:
            change = ((price - previous_prices[coin_id]) / previous_prices[coin_id]) * 100
            if change >= PUMP_THRESHOLD:
                bot.send_message(chat_id=os.getenv("CHAT_ID"), text=f"🚀 Pump detected: {coin['name']} +{change:.2f}%")
            elif change <= -PUMP_THRESHOLD:
                bot.send_message(chat_id=os.getenv("CHAT_ID"), text=f"📉 Dump detected: {coin['name']} {change:.2f}%")
        previous_prices[coin_id] = price