# Analytics+Logging

## Report and dashboard links

- **Analytics and Logging report:** [Read Analytics&Logging.pdf](https://github.com/dishd123/StudyBoard/blob/main/docs/Analytics%26Logging.pdf)
- **Google Data Studio report (four pages: Who came, The flow, AI, and Devices):** https://datastudio.google.com/reporting/55007cf5-1889-48f8-bd3c-ae8a7fca3d56
- **Google Cloud Monitoring dashboard (StudyBoard operations):** https://console.cloud.google.com/monitoring/dashboards/builder/d394f014-b2e7-4219-864d-3be057755a2f;duration=P14D?project=gen-lang-client-0800605818

Google Data Studio was renamed Looker Studio; the four-page report above is the
Data Studio/Looker Studio deliverable, not a separate dashboard from it. Cloud
Monitoring is a separate Google Cloud dashboard for application operations and
logs. Opening it requires access to the Google Cloud project.

## Dashboard screenshots

### Google Data Studio report

| Who came | The flow |
| --- | --- |
| ![Who came page](images/looker-who-came.png) | ![The flow page](images/looker-flow.png) |
| AI | Devices |
| ![AI page](images/looker-ai.png) | ![Devices page](images/looker-devices.png) |

### Google Cloud Monitoring dashboard

![StudyBoard operations dashboard](images/monitoring-dashboard.png)

The Cloud Monitoring screenshot shows no data for the custom call-count and
call-latency charts in its selected time range. The Cloud Run charts are shown
separately; do not treat the empty custom charts as evidence of zero calls.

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

The dashboard links, screenshots, and linked PDF document the available evidence. Friends-and-family recruitment and results have not been independently verified.

## Analytics&Logging report (Project 2)

The [Analytics&Logging report (PDF)](https://github.com/dishd123/StudyBoard/blob/main/docs/Analytics%26Logging.pdf) follows the instructor's Analytics and Logging headings. It covers client and server analytics, three metrics with visualizations and limitations, and frontend and backend logging code and results.

The November 29, 2026 Data Studio captures show 44 active users, 69 sessions, and 87,812 reported total tokens. These are snapshot values, not verified semester totals. The automatic reporting boundaries and timezone are unverified, and the traffic may include development and tests. The report's active-user and AI chart images are partially cropped; the original dashboard provides fuller views.

The React frontend and Express backend are instrumented for selected GA4 events, but individual event delivery was not independently confirmed. The evidence includes an `app_loaded` log entry and a backend `firestore.updateCard ok` event. Metadata-only observations also include Gemini and ADK operations and one ADK error whose cause was not inspected; log entries alone do not establish the correctness of generated answers.
