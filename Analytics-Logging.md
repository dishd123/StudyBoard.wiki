# Analytics & Logging

**On this page:** [Analytics implementation](#1-analytics-implementation) | [Google Data Studio](#google-data-studio-dashboard) | [Cloud Logging](#2-google-cloud-logging) | [Limitations](#evidence-limitations) | [Report and resources](#4-report-and-supporting-resources) | [Application demonstration](https://github.com/dishd123/StudyBoard/wiki/Demonstration-of-Application-working)

StudyBoard integrates **Google Analytics 4 (GA4), Google Data Studio, Google Cloud Logging, and Cloud Monitoring** to understand application usage, monitor backend operations, and diagnose issues.

These services help us answer three questions:

- **Usage:** How are people interacting with StudyBoard?
- **AI activity:** How is the application using Gemini and Google ADK?
- **Reliability:** What happens when application operations succeed or fail?

**Project report:** [Analytics&Logging.pdf](https://github.com/dishd123/StudyBoard/blob/main/docs/Analytics%26Logging.pdf)

**Interactive dashboard:** [View StudyBoard in Google Data Studio](https://datastudio.google.com/reporting/55007cf5-1889-48f8-bd3c-ae8a7fca3d56)

**Cloud Monitoring Dashboard:** [Link to the dashboard](https://console.cloud.google.com/monitoring/dashboards/builder/d394f014-b2e7-4219-864d-3be057755a2f;duration=P14D?project=gen-lang-client-0800605818&pageState=(%22eventTypes%22:(%22selected%22:%5B%22CLOUD_RUN_DEPLOYMENT%22,%22CLOUD_ALERTING_ALERT%22%5D)))

---

## 1. Analytics Implementation

### Architecture

StudyBoard collects selected analytics events from both its React frontend and Express backend.

| Component | Implementation | Purpose |
|---|---|---|
| React frontend | Firebase Analytics / GA4 | Tracks selected user interactions and application events |
| Express backend | GA4 Measurement Protocol | Sends selected server-side events, including AI operations |
| Google Data Studio | Analytics reports | Visualizes usage, engagement, AI activity, and device information |
| Cloud Monitoring | Cloud Run metrics | Monitors operational metrics such as requests, latency, and instances |

**Implementation references:**

- [Frontend analytics](https://github.com/dishd123/StudyBoard/blob/main/frontend/src/services/analytics.js)
- [Backend GA4 service](https://github.com/dishd123/StudyBoard/blob/main/backend/services/ga4Service.js)

### Google Data Studio Dashboard

Our reporting dashboard is organized into four pages:

| Dashboard page | Focus |
|---|---|
| **Who came** | Visitor activity and engagement |
| **The flow** | Application usage and interaction patterns |
| **AI** | AI-related events and reported token usage |
| **Devices** | Device and platform information |

[Open the interactive dashboard](https://datastudio.google.com/reporting/55007cf5-1889-48f8-bd3c-ae8a7fca3d56)


#### Dashboard evidence

| Who came | The flow |
| --- | --- |
| ![Who came dashboard](images/looker-who-came.png) | ![Application flow dashboard](images/looker-flow.png) |
| Visitor activity and engagement. | Reported interaction events. |
| AI | Devices |
| ![AI dashboard](images/looker-ai.png) | ![Devices dashboard](images/looker-devices.png) |
| AI activity and reported token usage. | Device and platform information. |

![GA4 realtime view](images/ga4-realtime.png)

*Historical GA4 realtime view; it does not independently establish delivery of every event.*
### Analytics Snapshot — November 29, 2026

The dashboard screenshots captured on November 29 displayed the following values:

| Metric | Reported value |
|---|---:|
| Active users | **44** |
| Sessions | **69** |
| Reported total AI tokens | **87,812** |

These metrics provide an overview of reported application activity and AI usage.

The numbers represent a historical dashboard snapshot, not independently verified semester totals. They may include development and testing activity. The dashboard's automatic reporting-window boundaries and timezone could not be established.

Detailed visualizations, metric interpretations, and limitations are available in the [Analytics&Logging report](https://github.com/dishd123/StudyBoard/blob/main/docs/Analytics%26Logging.pdf).

---

## 2. Google Cloud Logging

StudyBoard implements structured logging to help investigate application behavior and backend operations.

### Frontend Logging

The React application records selected informational and error events through `clientLogger.js`.

For authenticated users, log entries can be forwarded through the Express `/api/client-logs` endpoint and written to Google Cloud Logging.

**Observed evidence:** The captured logs include an `app_loaded` event, consistent with the application's frontend logging implementation.

**Source code:**

- [React client logger](https://github.com/dishd123/StudyBoard/blob/main/frontend/src/services/clientLogger.js)
- [Express client-logs endpoint](https://github.com/dishd123/StudyBoard/blob/main/backend/routes/clientLogs.js)


![Redacted Cloud Run log entries including app_loaded](images/step1-frontend-app-loaded.png)

*Redacted historical Cloud Run logs show the `app_loaded` event. The expanded source field is not visible in this capture.*

### Backend Logging

The Express backend uses structured logging for selected database operations, Gemini requests, and Google ADK execution.

Log entries can contain operation names, success or failure status, and latency information, helping developers identify where failures occur.

**Verified Firestore example:**

A flashcard was marked **Got it** in StudyBoard, changing its Firestore field from `known: false` to `known: true`.

The Cloud Logging evidence includes:

`firestore.updateCard ok`

This log shows a successful card-update operation. The before-and-after Firestore images separately show the demonstrated card state change; the screenshot alone does not link the log entry to that specific action.

Additional metadata-only log observations identified Gemini and ADK operations, including successful operations and one ADK error. The error's underlying cause was not independently established.

**Source code:**

- [Backend structured logging](https://github.com/dishd123/StudyBoard/blob/main/backend/services/logCall.js)
- [Firestore persistence](https://github.com/dishd123/StudyBoard/blob/main/backend/services/sessionStore.js)
- [Gemini integration](https://github.com/dishd123/StudyBoard/blob/main/backend/services/geminiClient.js)
- [ADK execution](https://github.com/dishd123/StudyBoard/blob/main/backend/agents/runAgent.js)


![Redacted Logs Explorer results](images/step1-backend-logs-explorer.png)

*Redacted historical Logs Explorer results include a successful Firestore card-update event.*

![StudyBoard Cloud Monitoring dashboard](images/monitoring-dashboard.png)

*Historical Cloud Monitoring dashboard. Custom call-count and latency charts show no data in the selected range; this does not establish zero calls.* [Open the Cloud Monitoring dashboard](https://console.cloud.google.com/monitoring/dashboards/builder/d394f014-b2e7-4219-864d-3be057755a2f;duration=P14D?project=gen-lang-client-0800605818) (project access required).

---

## 3. Key Findings and Limitations

### Key Findings

- Both frontend and backend analytics instrumentation are implemented.
- Google Data Studio provides four pages for examining reported application activity.
- Cloud Logging provides observable evidence of application operations, including a successful Firestore card update.
- Combining analytics and operational logs helps the team examine usage patterns and investigate technical issues.


### Privacy

Analytics and diagnostic payloads are designed to exclude photos, audio, raw transcripts, generated notes, tutor questions or answers, email addresses, access tokens, and API keys. Published evidence should be reviewed within that boundary.
### Evidence Limitations

- Exact reporting dates and timezone for the automatic dashboard range remain unverified.
- Individual GA4 event delivery was not independently confirmed through direct GA4 property access.
- Reported activity may include development and testing traffic. Friends-and-family recruitment was not independently verified.
- The available Gemini and ADK log observations do not independently establish the quality of generated AI responses.
- Two charts in the PDF are partially cropped; fuller visualizations are available through the interactive Data Studio dashboard.

These limitations are documented to distinguish verified observations from interpretations.

---

## 4. Report and Supporting Resources

**Final Report:** [Analytics&Logging.pdf](https://github.com/dishd123/StudyBoard/blob/main/docs/Analytics%26Logging.pdf)

**Live Dashboard:** [Google Data Studio](https://datastudio.google.com/reporting/55007cf5-1889-48f8-bd3c-ae8a7fca3d56)

**Project Repository:** [StudyBoard on GitHub](https://github.com/dishd123/StudyBoard)

**Live Application:** [StudyBoard](https://studyboard-389363739519.us-central1.run.app)

The PDF contains the detailed analytics comparisons, three quantitative metric analyses, frontend/backend logging code, collected evidence, and discussion required for CS651 Project 2.