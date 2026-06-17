# RAG Q&A Studio

An elegant local RAG app for asking questions over uploaded PDFs or SQLite databases.

## Features

- Upload one or more PDF files and ask grounded questions over their text.
- Upload a SQLite database (`.db`, `.sqlite`, `.sqlite3`) and query table rows conversationally.
- Ask questions in English or Persian/Farsi, with Unicode-aware Persian normalization.
- Register, log in, and log out with persistent local user accounts.
- Create isolated chats, each with its own separate RAG index and upload library.
- Preserve chat history and assistant answers per chat.
- Free users can create up to 3 chats.
- Free users can ask up to 3 questions total.
- Premium users can create unlimited chats.
- Premium users can ask unlimited questions.
- Built-in local premium upgrade flow priced at `$10/month` or `$30/year`.
- Local retrieval using a small TF-IDF engine, so it works without cloud credentials.
- Source citations with snippets for every answer.
- Installable app shell with a responsive dark command-center UI.

## Run

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Open `http://127.0.0.1:8000`.

## Notes

Uploaded files and the generated index are stored under `data/`, which is ignored by Git.

The premium purchase flow is a local demo activation flow. For production billing,
replace `/api/billing/checkout` and `/api/billing/activate` with a real payment
provider such as Stripe Checkout and activate premium from a verified webhook.
