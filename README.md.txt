# Clinic Booking Bot (n8n Workflow)

This project is a fully automated booking management system for Dr. Anwar Yousry's clinic, built using **n8n** and **Google Gemini AI**. It manages patient appointments via **Telegram** and automatically saves them to **Google Sheets**.

## 🚀 Features
*   **Smart Assistant**: An AI-powered assistant (Gemini) that understands patient inquiries and manages booking requests.
*   **Availability Check**: Automatically checks the Google Sheet for existing appointments to ensure no double bookings occur.
*   **Automated Booking**: Saves patient details (Name, Phone, Day) directly into Google Sheets.
*   **Instant Confirmation**: Confirms the booking to the patient immediately after success.

## 🛠 Prerequisites
*   An **n8n** instance (Cloud or Self-hosted).
*   A **Telegram Bot** token (created via BotFather).
*   A **Google Cloud** account with the Gemini API enabled.
*   A **Google Sheets** file with columns set up for `Patient Name`, `Phone`, and `Day`.

## ⚙️ Setup Instructions
1.  Download the `workflow.json` file from this repository.
2.  Open your **n8n** instance and **Import** the file.
3.  Configure the nodes with your credentials:
    *   **Telegram Trigger**: Insert your Telegram Bot API Token.
    *   **Google Gemini**: Insert your Google Gemini API Key.
    *   **Google Sheets**: Select your document and sheet name, then map the columns accordingly.
4.  Click **Publish** to activate the bot for production use.

## 🔒 Security Note
Please ensure you **remove or redact your actual API keys** (Telegram Token, Gemini API Key) from the `workflow.json` file before pushing it to a public GitHub repository. Use environment variables or place holders instead.

## 📝 Notes
*   The bot uses the `gemini-1.5-flash` model for optimal speed and performance.
*   Memory is configured to ensure conversational context is maintained until the booking process is finalized.