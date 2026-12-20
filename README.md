# Zenzora WhatsApp Ordering Bot

Customer ordering runs through WhatsApp. The bot connects to the shared Supabase project, matches requested foods against vendor menus, creates orders, starts Paystack checkout, verifies payment callbacks, and sends order-status updates to customers. Rider and Vendor operations are handled by their separate apps.

## Required Render environment variables

- `SUPABASE_URL` — Zenzora Supabase project URL.
- `SUPABASE_SERVICE_KEY` — Supabase service-role key. Keep this only in Render secrets; never put it in browser code or commit it.
- `WHATSAPP_TOKEN` — WhatsApp Cloud API access token.
- `OPENAI_API_KEY` — OpenAI API key used server-side to transcribe customer WhatsApp voice notes. Keep it only in Render secrets; API usage is billed separately from ChatGPT.
- `PHONE_NUMBER_ID` — WhatsApp sender phone-number ID. The server also accepts the legacy `WHATSAPP_PHONE_ID` name.
- `WHATSAPP_GRAPH_API_VERSION` — Graph API version; default is `v26.0`.
- `META_APP_SECRET` — required Meta app secret used to verify `X-Hub-Signature-256` on every incoming WhatsApp webhook. The server rejects webhook requests with HTTP 503 until this secret is configured; it never accepts unsigned requests.
- `VERIFY_TOKEN` — private string configured to match the Meta webhook verification setting.
- `PAYSTACK_SECRET_KEY` — Paystack secret key for checkout and webhook verification.
- `PUBLIC_BASE_URL` — public Render URL used for payment callbacks.
- `RIDER_APP_ORIGIN` — allowed Rider app origin for the authenticated delivery-code resend endpoint.
- `FLOW_ID` — optional WhatsApp Flow ID.
- `FLOW_MODE` — optional WhatsApp Flow mode; defaults to `published`.
- `PORT` — supplied by Render automatically.

Copy `.env.example` for local development, then fill in real values locally. Never commit `.env` or share service-role keys and access tokens.

## Local development

```bash
npm install
npm start
```

## Render deployment

Use the existing Render Web Service connected to this repository. Keep the existing start command and configure the environment variables above in the Render service settings. Apply the matching Supabase migrations from the canonical `Akinrombi/Akinrombi-zenzora-customer-app` repository before deploying this branch. They are recorded in the customer repository's `supabase/migrations/` directory. Deploy from the `main` branch only after CI passes and the Meta secret is configured.

## Meta webhook

Configure the WhatsApp webhook callback as:

```
https://YOUR_RENDER_SERVICE.onrender.com/webhook
```

Use the same `VERIFY_TOKEN` value in Meta and Render, and subscribe to the `messages` field.

## Database migration prerequisites

Before deploying the webhook reliability and atomic checkout changes, confirm these canonical Supabase migrations are applied in `Akinrombi/Akinrombi-zenzora-customer-app`:

- `20261220095821_whatsapp_webhook_reliability.sql`
- `20261220095829_atomic_whatsapp_order_creation.sql`

These migrations have already been applied to the connected Supabase project; the source-control record is in the customer repository's production-hardening PR.

The bot uses the service-role-only RPCs created by these migrations. Do not deploy the bot branch before the migrations are applied.

## Important launch checks

- Verify that the WhatsApp number is a production business number and that the access token is a long-lived system-user token.
- Use a live Paystack key only when the business is ready to accept real payments; keep test credentials for controlled testing.
- Configure `META_APP_SECRET` and `VERIFY_TOKEN` in Render before deployment; the webhook fails closed until both are present.
- Conversational state is restored from and persisted to `public.whatsapp_sessions`; requests for the same phone number are serialized within the current single Render instance. Do not scale this service to multiple instances until distributed session locking is added.
- The connected Render service currently uses the Free plan. Free services can spin down while idle, so background polling/status notifications are not guaranteed to run continuously. Use an always-on worker or database-triggered notification delivery for production-grade background processing.
- Test a complete WhatsApp order, Paystack verification, vendor acceptance, rider assignment, delivery PIN verification, and customer status notifications using controlled test accounts.

## Current implementation notes
- Customer voice notes are downloaded from WhatsApp Cloud API, transcribed with OpenAI's `gpt-transcribe` model, and passed into the existing restaurant/menu matching flow. The bot echoes the transcript before searching. Voice ordering requires `OPENAI_API_KEY` in the Render service environment.

The server contains menu matching for saved vendor items, custom-item quote handling, customer checkout breakdowns, Paystack payment verification, rider assignment integration, and customer status notifications. The README should be kept aligned with the deployed code whenever those flows change.
