# 🚀 AI Automation Pipeline (n8n)

## 📌 Project Overview

This project is an AI-powered automation workflow built with n8n.
It processes Telegram text and voice messages, analyzes them using AI, and automatically stores structured data in Notion and Google Sheets.

This is a real automation scenario demonstrating multi-service API integration and AI-powered data processing.

---

## 🎯 Goal

To build an end-to-end AI automation system that:

- Receives Telegram messages
- Converts voice messages to text (Whisper / OpenAI)
- Sends content to Gemini for analysis and translation
- Applies custom routing logic
- Stores structured data in Notion
- Logs entries in Google Sheets
- Sends automated replies back to Telegram

---

## ⚙️ Workflow Logic

Telegram Trigger  
↓  
Voice-to-Text (if audio)  
↓  
AI Processing (Gemini 2.0 Flash)  
↓  
Custom Filtering & Routing  
↓  
Notion Database Entry  
↓  
Google Sheets Logging  
↓  
Telegram Response

---

## 🧠 Tech Stack

- n8n (Workflow Automation)
- Telegram Bot API
- Google Gemini API
- OpenAI API (Whisper)
- Notion API
- Google Sheets API
- JSON Data Processing

---

## 📦 Setup Instructions

To run this workflow:

1. Install and run n8n
2. Import the provided workflow.json
3. Add credentials:
   - Telegram Bot Token
   - Gemini API Key
   - OpenAI API Key
   - Notion Integration Token
   - Google Sheets Credentials
4. Activate the workflow

---

## 📊 Example Use Case

User sends:
"Spent 45$ on groceries"

System:
- Detects expense
- Extracts amount
- Creates entry in Notion
- Logs row in Google Sheets
- Confirms action in Telegram

---

## 💡 Skills Demonstrated

- AI Integration in Automation
- API Authentication & Configuration
- Multi-Service Data Synchronization
- Conditional Logic & Routing
- Business Process Automation Design

---

## 👩‍💻 Author

Maryna  
AI & Automation Workflow Developer  
2026
