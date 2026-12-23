Create `doc/architecture.md` with exactly the content below. Don't add, remove or rephrase anything.

````markdown
# Architecture

## ElevenLabs

Transcription runs on **ElevenLabs Scribe v3** (`scribe_v3`) via the official `@elevenlabs/elevenlabs-js` SDK, in **async webhook mode** only. Long media takes minutes to transcribe — longer than a request can wait — so the job runs in the background and ElevenLabs calls us back when it's done.

### Input

The user provides a URL only — no file uploads: YouTube, TikTok, Vimeo, most other video hosts, or a direct media link. The server only checks that it's a valid URL; whether the media can be fetched is up to ElevenLabs — if not, the job fails. Every source is passed as `source_url`; ElevenLabs fetches the media itself, and we never store it. Language is auto-detected. Timestamps, diarization, audio events, entity detection/redaction, keyterms and multi-channel are disabled — the app doesn't use them, and each adds cost or payload size.

### Transcription flow

1. The user submits a URL and an optional title (a default is generated from the URL) from the home page.
2. The server authenticates the request and creates a transcript record with status `processing`. We create the record first, so we own its ID.
3. The server dispatches the job to ElevenLabs with that ID attached as metadata. ElevenLabs accepts it immediately.
4. The user stays on the home page; the new transcript appears in the recent-5 list as `processing`.
5. When the job finishes, ElevenLabs calls our webhook with the same ID echoed back — with the transcript on success, or an error message on failure.
6. The handler verifies the signature, finds the record by that ID and writes the outcome: on success — text, language, duration, word count and status `ready`; on failure — the error message and status `failed`. It then responds `200`.
7. The user sees the result on the next page load; there are no live updates.

We never store any ElevenLabs-issued ID: our own ID is enough to route every callback to exactly one record.

### Failures

A record becomes `failed` in two ways:

- **Dispatch fails** (step 3) — `error_code = elevenlabs_dispatch_failed` with our own message.
- **ElevenLabs reports an error** via the webhook — its `error_message` is stored as is.

If the webhook can't write to the database, the handler responds `500` and ElevenLabs redelivers it. We never resubmit a job ourselves — to retry, the user submits the URL again. A webhook that never arrives leaves the record in `processing`.

### Security and local development

- The API key is server-only.
- Every webhook is HMAC-verified against a shared secret before its body is parsed; invalid requests are rejected. The ID in the payload is for routing, not trust.
- ElevenLabs can't reach `localhost` — locally, register a public tunnel (ngrok, Cloudflare Tunnel) as the webhook URL.
````
