![clinic_template — VIIVERSION engineering portfolio](https://raw.githubusercontent.com/mirozdanie6v/viiversion/refs/heads/main/docs/assets/clinic-framework-cover.svg)

# clinic_template

**Reusable application framework** — Configuration-driven client application generation with a shared runtime model and optional external booking/data providers.

[![GitHub Actions CI](https://github.com/mirozdanie6v/clinic_template/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/mirozdanie6v/clinic_template/actions/workflows/ci.yml) · [Engineering portfolio](https://github.com/mirozdanie6v/viiversion) · [Engineering standards](https://github.com/mirozdanie6v/viiversion/blob/main/docs/engineering-handbook.md)

## System overview

```mermaid
flowchart LR
  A[Client passport] --> B[Build and validation]
  C[External provider adapters] --> B
  B --> D[Generated clinic model]
  B --> E[Shared client data]
  E --> F[Mini App / landing / AI / admin]
```

**Local verification:** `npm run validate:strategy -- clients/_template/passport.json` · `npm run build:client -- tests/fixtures/manual/passport.json`

[Workflow history](https://github.com/mirozdanie6v/clinic_template/actions) · [Security contact](https://github.com/mirozdanie6v/viiversion/blob/main/SECURITY.md)

---

Universal Mini App and client-data template based on the AVE Clinic architecture.

## Client passport

Each client has one editable source of truth:

`clients/<slug>/passport.json`

The passport contains brand, contacts, locations, manual content, specialists, integrations and `dataSources` routing. External systems such as Altegio are optional providers.

## Create a client prototype

1. Copy `clients/_template/passport.json` to `clients/<client-slug>/passport.json`.
2. Fill the brand passport manually or through an intake automation.
3. If an external source exists, configure it in `passport.dataSources` and `catalog.imports`.
4. Run any required source adapter, for example Altegio sync.
5. Build the client:

```bash
npm run build:client -- clients/<client-slug>/passport.json
```

The build produces:

- `clients/<slug>/clinic.generated.json` for the existing Mini App generator;
- `public/client-data.json` as the shared product-neutral runtime for Mini App, Landing, AI, CRM/admin and analytics adapters.

Manual catalog and specialist data remain available inside the same passport, so a client does not need Altegio or another CRM.

Secrets belong only in environment variables. Never commit Telegram bot tokens, OpenAI keys, Cloudflare API tokens or other credentials.

See `docs/CLIENT_PIPELINE.md` and `docs/DATA_SOURCES.md`.
