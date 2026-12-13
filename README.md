# AI Document Bot

**Prototype.** This repository contains a Telegram document handler, prompt templates and an Excel workbook builder. Several local modules are missing, so the checkout cannot run as a complete bot yet.

The intended workflow lets an operator send a batch of scanned documents to Telegram and request one spreadsheet with `/finish`. Each row contains the document type, an identifier, the date, the amount and the processing status.

## What you can inspect

| File | What it contains |
| --- | --- |
| [bot.py](bot.py) | Bot initialization, handler registration and polling |
| [handlers/multi_doc_handler.py](handlers/multi_doc_handler.py) | Document download, an in-memory batch for each user, the `/finish` command and workbook construction |
| [document_types.py](document_types.py) | A registry of six document types and their expected prompt files |
| [prompts](prompts/) | Templates for a contract, a work acceptance certificate and a utility bill |

A parser error is intended to produce a row marked `error`. The current batch lives in memory, so restarting the process clears unfinished batches.

## Check the source files offline

With Python 3.11 or later, run this from the repository root.

```sh
python -m py_compile bot.py document_types.py handlers/multi_doc_handler.py
```

This checks Python syntax only. It does not start polling, contact an OCR or model provider, or validate the missing imports.

## What a runnable version still needs

1. Restore the `config`, `tg_api`, `utils.ocr_utils`, `gpt_parser` and `utils.excel_export` modules or remove unused imports. The batch workbook writer already lives in the handler.
2. Choose one compatible aiogram release. Align polling, handler registration and file uploads with it. Add a pinned dependency list and a configuration template with empty credentials.
3. Add the missing invoice, waybill and receipt prompts, or restrict the registry to the three templates in this checkout.
4. Test a synthetic batch containing one valid document and one parser error. Verify the exported rows, isolation between users, temporary file cleanup and the behavior of an empty batch.

Use synthetic documents for development. Keep provider credentials, source documents and exported workbooks out of Git.

## Author

Maksim Anisimov
