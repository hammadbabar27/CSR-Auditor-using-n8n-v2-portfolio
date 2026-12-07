# Portfolio description

**Project:** CSR Auditor using n8n / WhatsApp Chat Explorer V2.0

**Problem:** Counselor chat audits and follow-ups are difficult to review consistently, especially when many employees submit reports in the same period.

**Solution:** A Chrome extension captures eligible WhatsApp Web conversation data and submits asynchronous jobs to a centralized n8n queue. A scheduled workflow batches Gemini-based analysis and prepares counselor-specific PDFs for management email and browser download.

**Key boundary:** The project uses n8n Data Tables rather than a custom SQL database or backend. Unread chats are excluded, while unavailable text/voice/call material is marked for manual review instead of being hallucinated.

**Source availability:** Full extension source and n8n workflow JSON are private; this public repo is a portfolio demonstration only.
