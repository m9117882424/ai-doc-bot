# AI Document Processing Telegram Bot

Telegram bot for automated processing of scanned documents, photos and PDF files. The system extracts text with OCR, classifies documents with an AI model, parses key fields and returns a structured Excel report.

## Business Problem

Operational teams often receive documents as scans, photos or PDF files. Manual extraction of document numbers, dates, totals and other fields is slow, error-prone and difficult to scale.

This project demonstrates an automation pipeline that converts unstructured documents into structured data through Telegram.

## Key Features

- Batch upload of PDF files and images through Telegram
- OCR extraction from scanned files and photos
- AI-based document classification
- Field extraction: document ID, date, totals and other configurable fields
- Excel export using Pandas / OpenPyXL
- Support for multilingual OCR workflows
- Telegram command flow for session-based processing
- Server-ready architecture for VPS deployment

## Tech Stack

- Python 3.11+
- aiogram
- Tesseract OCR
- OpenAI API / DeepSeek-compatible AI parser
- Pandas
- OpenPyXL
- FastAPI-ready architecture
- Linux VPS deployment

## Architecture

```text
Telegram User
    ↓
Telegram Bot / aiogram
    ↓
File Receiver
    ↓
OCR Processing Layer
    ↓
AI Classification & Field Extraction
    ↓
Validation / Normalization
    ↓
Excel Report Generator
    ↓
Telegram Response
```

## Example Use Cases

- Logistics waybills and shipping documents
- Fuel, vehicle and service reports
- Utility bills and receipts
- Field reports from mobile teams
- Back-office document digitization

## Repository Structure

```text
ai_doc_bot/
├── bot.py                  # Application entry point
├── handlers/               # Telegram handlers and command flow
├── services/               # OCR, parsing and report services
├── prompts/                # AI prompt templates
├── utils/                  # Shared helper functions
├── exports/                # Generated Excel reports, ignored in git
├── requirements.txt        # Python dependencies
├── .env.example            # Environment variable template
└── README.md
```

## Environment Variables

Create `.env` from `.env.example`:

```env
TELEGRAM_BOT_TOKEN=your_telegram_bot_token
OPENAI_API_KEY=your_openai_api_key
DEEPSEEK_API_KEY=your_deepseek_api_key
OCR_LANGUAGE=eng+rus+tur
```

Never commit real API keys, tokens, customer files or production data.

## Local Run

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python bot.py
```

## Production Notes

The project is designed to be deployed on a Linux VPS with:

- systemd service
- isolated `.env` file
- log rotation
- private upload/export directories
- optional webhook mode behind Nginx

## Security and Privacy

- No real customer documents should be stored in the public repository
- Generated reports should be excluded from git
- API credentials must be stored only in environment variables
- Sample files should be anonymized before publishing

## Roadmap

- Add Dockerfile and docker-compose example
- Add FastAPI webhook mode
- Add structured validation layer for extracted fields
- Add demo screenshots and sample anonymized Excel output
- Add CI pipeline for linting and basic tests

## Author

Maksim Anisimov — Python automation, AI document processing and business workflow integration.
