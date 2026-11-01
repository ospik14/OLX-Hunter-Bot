# 🛒 OLX Hunter Bot

<p align="center">
  <img src="bot_logo.png" width="200" alt="OLX Hunter Bot Logo">
</p>

<p align="center">
  <strong>High-performance Telegram bot for real-time OLX listing monitoring.</strong><br>
  Built for resellers, deal hunters, and anyone who knows that speed is everything.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/aiogram-3.x-26A5E4?logo=telegram&logoColor=white" alt="aiogram">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Payments-Telegram_Stars-F5C542?logo=telegram&logoColor=white" alt="Telegram Stars">
</p>

> [!NOTE]
> **Showcase Repository:** This is a public project showcase. The original source code remains private to protect the parsing engine, internal architecture, and proprietary implementation details.

---

## 📖 Overview

**In the resale market, every second counts.**

Standard OLX notifications often arrive too late. By the time a promising listing reaches your inbox, someone else may have already secured the deal.

**OLX Hunter Bot solves this problem.**

It continuously monitors OLX search results and delivers Telegram notifications as soon as new listings are detected, helping users discover opportunities before the competition.

The project demonstrates the development of a production-oriented asynchronous system, combining high-frequency data collection, efficient database operations, automated subscription management, and integrated payment processing.

> 🟢 **Live Deployment:** Running 24/7 on a Linux VPS.
>
> 🚀 **[Try OLX Hunter Bot on Telegram](https://t.me/trade_hunter_ua_bot)**

---

## 🚀 Key Features

### 👤 User Features

**🔎 Smart Search Monitoring**
- Create monitoring tasks simply by submitting an OLX search URL.
- Automatically track new listings matching your search criteria.
- Receive Telegram notifications whenever new listings are detected.

**⚙️ Flexible Task Management**
- View and manage all active monitoring tasks.
- Pause, resume, or delete searches instantly.
- Control everything through an intuitive Telegram interface.

**💎 Free & Premium Plans**

| Feature | Free | Premium |
|---|---|---|
| Search monitoring | ✅ | ✅ |
| Maximum searches | 3 | Unlimited |
| Monitoring interval | 15 minutes | 2 minutes |
| Telegram notifications | ✅ | ✅ |
| 24/7 operation | ✅ | ✅ |
| Priority monitoring | — | ✅ |

**🌐 Fully Autonomous Operation**
- Continuous background monitoring without requiring users to keep their devices online.
- Server-side task execution and persistent data storage.
- Deployed on a Linux VPS for uninterrupted operation.

### 💳 Integrated Payment System

**From monitoring listings to monetizing the service — everything happens inside Telegram.**

OLX Hunter Bot features an integrated payment flow powered by **Telegram Stars**, enabling users to purchase Premium access directly through the bot.

**Payment Features:**
- ⭐ **Native Telegram Payments:** Purchase Premium using Telegram Stars without leaving the app.
- 💎 **Premium Activation:** Automatically grant Premium access after successful payment confirmation.
- 🔐 **Transaction Verification:** Validate payment details before activating paid features.
- 🛡️ **Duplicate Payment Protection:** Use unique transaction identifiers to prevent duplicate payment processing.
- 📅 **Subscription Management:** Manage Premium access and expiration dates through the backend.
- ⚡ **Seamless User Experience:** A streamlined purchase flow integrated directly into the Telegram interface.

The payment architecture connects Telegram's payment infrastructure with the application's backend and PostgreSQL database, providing a foundation for automated subscription-based monetization.

### 👑 Administration

**📊 System Monitoring**
- Access statistics on user activity and system usage.
- Monitor overall application workload.

**🔑 Subscription Management**
- Manually grant or revoke Premium access.
- Manage user permissions directly through Telegram.

---

## ⚙️ Under the Hood

The system is built around an **asynchronous, lightweight architecture**, avoiding the overhead of traditional browser automation tools such as Playwright and Selenium.

### ⚡ High-Performance Parsing

**Technology:** `curl_cffi`

- Asynchronous HTTP requests with browser-like TLS fingerprint impersonation.
- Reduced overhead compared to browser-based scraping.
- Efficient handling of frequent monitoring requests.
- Request fingerprinting techniques designed to improve compatibility with modern anti-bot protections.

### 🧩 HTML Processing

**Technology:** `BeautifulSoup4`

- Efficient extraction of structured listing information.
- Parsing and processing OLX search results.
- Identification of newly published listings.

### 🗄️ Data Consistency & Deduplication

**Technology:** `PostgreSQL` + `SQLAlchemy`

- Persistent storage of discovered listings.
- Unique listing identifiers used to detect previously processed advertisements.
- Database-level mechanisms to prevent duplicate records.
- Efficient asynchronous database access.

### 💳 Payment Processing & Subscription Logic

**Technology:** `Telegram Bot Payments API` + `PostgreSQL`

- Payment handling through Telegram Stars.
- Server-side verification of successful transactions.
- Transaction tracking using unique Telegram payment identifiers.
- Premium access management based on subscription status.
- Database-backed payment records and subscription expiration tracking.

---

## 🛠 Technology Stack

| Category | Technologies |
|---|---|
| **Language** | Python 3.10+ |
| **Telegram Framework** | aiogram 3.x |
| **HTTP & Parsing** | curl_cffi, BeautifulSoup4 |
| **Database** | PostgreSQL |
| **ORM** | SQLAlchemy 2.0 (Async) |
| **Database Driver** | asyncpg |
| **Migrations** | Alembic |
| **Payments** | Telegram Stars (XTR), Telegram Bot Payments API |
| **Containerization** | Docker, Docker Compose |
| **Deployment** | Linux VPS |

---

## 📂 Project Architecture

The application follows a modular architecture designed to separate business logic, data access, Telegram handlers, and background processing.

This structure simplifies maintenance, testing, and future feature development.

![Project Structure](struct.png)

---

## 🔮 Roadmap

- [x] Asynchronous OLX listing monitoring
- [x] PostgreSQL integration and listing deduplication
- [x] Free and Premium access tiers
- [x] Telegram-based task management
- [x] Administrative tools
- [x] Docker-based deployment
- [x] Telegram Stars payment integration
- [ ] Support for additional marketplaces
- [ ] Advanced search filters and notification customization
- [ ] Enhanced monitoring analytics
- [ ] Further performance and scalability improvements

---

## 👨‍💻 Author

**Ostap**

Backend Developer | Python | Asynchronous Systems

**GitHub:** [@ospik14](https://github.com/ospik14)

---

<p align="center">
  <strong>Built for speed. Designed for automation.</strong>
</p>
