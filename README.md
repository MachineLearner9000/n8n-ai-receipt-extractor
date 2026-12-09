# 🧾 Automated AI Receipt & Invoice Extractor (n8n + Vision LLM)

A multimodal AI accounting assistant built with **n8n**, **Groq Vision (`qwen/qwen3.8-27b`)**, **Telegram Bot API**, and **Google Sheets**. Users simply snap and send a photo of any paper bill, VAT receipt, or digital invoice on Telegram—the workflow extracts structured financial fields and logs them automatically into an expense ledger.

## ✨ Key Features
- **Snap-to-Sheet Automation:** Automatically downloads incoming receipt images via Telegram and converts them to Base64 payloads.
- **Structured JSON Extraction:** Extracts `Vendor_Name`, `Invoice_Date`, `PAN_or_Tax_ID`, `Category`, `Total_Amount`, `Currency`, and a 1-line `Summary` using strict JSON schema enforcement.
- **Instant Telegram Confirmation:** Replies to the sender within seconds with a clean summary of the logged expense.

## 🏗️ Workflow Architecture
`Telegram Trigger (Download Image)` ➔ `Code (Base64 Encoder)` ➔ `HTTP Request (Groq Vision API)` ➔ `Google Sheets (Append Row)` ➔ `Telegram (Confirmation Reply)`

## 🚀 Quick Setup
1. Create a Google Sheet named **`AI_Expense_Tracker`** with Row 1 headers:
   `Timestamp | Vendor_Name | Invoice_Date | PAN_or_Tax_ID | Category | Total_Amount | Currency | Summary`
2. Import [`AI_Receipt___Invoice_Extractor.json`](./AI_Receipt___Invoice_Extractor.json) into your n8n instance.
3. Connect your **Telegram Bot**, **Groq API**, and **Google Sheets OAuth2** credentials, then toggle the workflow to **Active**.

## 👤 Author
**Ankush Sedhai** — B.Tech in Artificial Intelligence, Kathmandu University ([@MachineLearner9000](https://github.com))
