Ricardo Payán

Operations executive who builds. COO of a multi-site publishing and bookselling group; formerly Citi (Senior Vice President, strategic programmes and audit), Pfizer, PwC and Deloitte. Industrial engineer with a master's in creative writing. Barcelona.

What I build

Glosa — a semantic book-recommendation club, live in production since 2026. A curated, editorially annotated corpus is embedded and queried through four geometric modes (nearest neighbours, centroid, bridge, antipode); an LLM writes the recommendation in a consistent editorial voice.

curated sheet ─┐
publisher catalogues ─┤  n8n pipeline  →  human approval (Streamlit)  →  Postgres + pgvector
media scrapers ─┘        (4 ingestion paths)                              (Supabase)
                                                                                │
                                   Next.js on Vercel  ←  FastAPI  ←  Voyage AI embeddings
                                                            │
                                                  Claude (prompt + cache layer)

Things I learned the hard way and now enforce: human-in-the-loop before anything enters the catalogue; a nearest-neighbour test battery on every corpus release; batch idempotency (validated decision schema, UNIQUE constraints, commit barrier) after a real state-corruption bug; cost per generated output measured, with cached outputs at zero marginal cost.

The engine is a private repository supporting a live product with paying members. Happy to walk through the code in a call.

Stack

Python · FastAPI · PostgreSQL / pgvector · Supabase · Voyage AI · Anthropic Claude API & Claude Code · n8n · Streamlit · Next.js / Vercel · openpyxl for financial models

Elsewhere
LinkedIn
glosa.club
