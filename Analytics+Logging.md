# Analytics+Logging

## Report and dashboard links

- **Analytics and Logging report:** `[Add the committed docs/Analytics&Logging.pdf link.]`
- **Looker Studio dashboard:** `[Add the shared dashboard URL.]`
- **Google Cloud Monitoring dashboard:** `[Add the dashboard URL if shareable.]`

Attach the dashboard screenshots requested by the project guide:
`looker-who-came.png`, `looker-flow.png`, `looker-ai.png`, and
`monitoring-dashboard.png`.

The local screenshot set has a GA4 realtime capture:

![GA4 realtime evidence](images/ga4-realtime.png)

## What the application measures

The client and server send allowlisted events to Google Analytics 4 (GA4).
Client events describe application interactions such as page/workspace views,
sign-in, session actions, photo import, recording, study-set builds, card
reviews, and tutor questions. Server events describe backend work such as
Gemini/ADK runs and database operations. Cloud Logging receives structured
server logs for external calls; safe frontend diagnostics are sent to the
backend logging route.

The dashboards are intended to show the testing period's traffic and workflow
completion, plus AI/backend activity. Report actual dates, units, denominators,
and the selected test period from the final dashboards; do not infer usage from
the design of an event or from a local test.

## Privacy and limits

The analytics and diagnostic payloads must not include photos, audio, raw
transcripts, generated notes, tutor questions or answers, email addresses,
access tokens, or API keys. Events use allowlisted metadata and stable
categories rather than raw content.

Metrics describe observed application events, not unique people with certainty,
learning outcomes, or whether the material improved a student's grades.
Friends-and-family data is a small, time-bounded sample; test/debug traffic and
consent or browser restrictions may affect counts. State the actual reporting
window and any collection gaps in the linked PDF.

## Evidence to attach

Add the report PDF, shared Looker Studio link, the three Looker screenshots,
and the Cloud Monitoring screenshot. The local screenshot set contains GA4
realtime evidence but not the requested Looker or Cloud Monitoring dashboard
captures, so this page deliberately makes no numerical claims.
