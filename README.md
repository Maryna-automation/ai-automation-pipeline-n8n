# 🤖 AI-Driven Data Pipeline: Telegram + Gemini + Notion + Google Sheets

[EN] This is a professional automation workflow built on n8n that transforms a Telegram bot into a smart data assistant. It features AI-powered translation, manual categorization via interactive buttons, and dual-database logging.

[RU] Профессиональный сценарий автоматизации на базе n8n, который превращает Telegram-бота в умного ассистента. Система включает перевод с помощью ИИ, ручную категоризацию через кнопки и запись данных сразу в две базы.

---

## 🚀 Key Features / Ключевые функции

### 🌍 Smart Translation & Processing
- AI Translation: Automatically translates incoming Russian messages using Gemini AI.
- Interactive UI: Users select data categories directly in Telegram via custom buttons.
- Интеллектуальный перевод: Автоматический перевод входящих сообщений с помощью Gemini AI.
- Интерактив: Выбор категории данных прямо в Telegram с помощью кнопок.

### 📊 Multichannel Storage
- Notion: Automatically creates formatted entries in a Notion database.
- Google Sheets: Logs data for financial reporting and analysis.
- Мультиканальность: Автоматическое создание записей в Notion и логирование в Google Sheets для отчетности.

### 🛡️ Reliability & Error Handling
- Self-Healing: Built-in Retry logic for AI nodes to handle server overloads.
- Error Trigger: A dedicated monitoring system that sends instant Telegram alerts if any node fails.
- Надежность: Внедрена логика Retry (повторов) и система Error Trigger, которая мгновенно сообщает об ошибках в Telegram.

---

## 🛠️ Tech Stack / Стек технологий
* Platform: n8n (Self-hosted on VPS)
* AI: Google Gemini AI
* APIs: Google Cloud (Sheets & Drive API), Notion API, Telegram Bot API
* Skills: API Integration, ETL processes, JSON data handling, Error Management.

---

## 📸 Project in Action / Проект в действии
### Workflow in n8n / Схема в n8n
![n8n Workflow](Снимок%20экрана%202026-03-07%20123630.png)

### Data in Notion / Данные в Notion
![Notion Database](Снимок%20экрана%202026-03-07%20123722.png)

### Google Sheets Logs / Записи в Google Таблицах
![Google Sheets](Снимок%20экрана%202026-03-07%20125333.png)
