# Analytics and Logging

StudyBoard - CS651 Web Systems, Fall 2026, Group 4

Disha Deshmukh, Huda Joad, Venkatesh Katta, Ndeye Traore

December 1, 2026

The analytics and Cloud Logging data window is Nov 1 to 30, 2026, Pacific Time (Los Angeles); the Data Studio dashboard range is Nov 1 to Dec 15, 2026. At our friends-and-family test on the evening of Nov 29, 2026, 21 people tested: 17 friends and family and 4 team members. All other observed activity is team testing.

Dashboards and report: [Data Studio](https://datastudio.google.com/reporting/55007cf5-1889-48f8-bd3c-ae8a7fca3d56) | [Cloud Monitoring](https://console.cloud.google.com/monitoring/dashboards/builder/d394f014-b2e7-4219-864d-3be057755a2f?project=gen-lang-client-0800605818) (project access required) | [PDF report](https://github.com/dishd123/StudyBoard/blob/main/docs/Analytics%26Logging.pdf)

## Section 1: Google Analytics

We collect analytics in the browser and on the server. In the browser, `trackEvent` in [analytics.js](https://github.com/dishd123/StudyBoard/blob/main/frontend/src/services/analytics.js) sends events through Firebase Analytics. The Home, About, and Contact pages load the GA4 tag from [site.js](https://github.com/dishd123/StudyBoard/blob/main/frontend/js/site.js).

```js
export function trackEvent(name, params) {
  analyticsReady.then((analytics) => {
    if (analytics) {
      logEvent(analytics, name, params);
    }
  });
}
```

On the server, `sendServerEvent` in [ga4Service.js](https://github.com/dishd123/StudyBoard/blob/main/backend/services/ga4Service.js) sends `gemini_call` and `agent_run` events through the GA4 Measurement Protocol.
It sends asynchronously, so the browser request does not wait for GA4.

```js
const body = {
  client_id: ctx.gaClientId || stableIdFromUid(ctx.uid),
  user_id: ctx.uid,
  events: [{ name, params: { ...params, engagement_time_msec: 1 } }],
};
```

Source files: [analytics.js](https://github.com/dishd123/StudyBoard/blob/main/frontend/src/services/analytics.js), [site.js](https://github.com/dishd123/StudyBoard/blob/main/frontend/js/site.js), [ga4Service.js](https://github.com/dishd123/StudyBoard/blob/main/backend/services/ga4Service.js), [clientLogger.js](https://github.com/dishd123/StudyBoard/blob/main/frontend/src/services/clientLogger.js), [clientLogs.js](https://github.com/dishd123/StudyBoard/blob/main/backend/routes/clientLogs.js), [logCall.js](https://github.com/dishd123/StudyBoard/blob/main/backend/services/logCall.js), [sessionStore.js](https://github.com/dishd123/StudyBoard/blob/main/backend/services/sessionStore.js), [geminiClient.js](https://github.com/dishd123/StudyBoard/blob/main/backend/services/geminiClient.js), and [runAgent.js](https://github.com/dishd123/StudyBoard/blob/main/backend/agents/runAgent.js).

| Event | Parameters |
|---|---|
| `login`, `sign_up` | `method` (`google` or `password`) |
| `session_create`, `session_delete`, `session_open`, `session_rename` | None |
| `tab_view` | `tab` |
| `photo_import_start`, `photo_import_success`, `photo_import_fail` | `photo_source: "upload"` for device uploads; omitted for Google Photos imports |
| `recording_start` | None |
| `recording_submit` | `duration_seconds` |
| `audio_process_success`, `audio_process_fail` | None |
| `build_start`, `build_fail` | None |
| `build_success` | `card_count` |
| `card_flip`, `card_delete` | None |
| `card_mark` | `known` (`1` or `0`) |
| `tutor_question` | None |
| `tutor_answer` | `covered` (`1` or `0`) |
| `error_shown` | `operation` |
| `gemini_call` | `operation`, `model`, `success`, `latency_ms`, `total_tokens`, `engagement_time_msec: 1` |
| `agent_run` | `agent`, `success`, `latency_ms`, `engagement_time_msec: 1` |
| `page_view` | Sent by the GA4 tag on the static pages with page context |

The Measurement Protocol body also includes the Firebase user ID and GA client ID.

Events carry event names, operation labels, counts, times, and Firebase/GA client IDs; they never carry photos, audio, transcripts, notes, questions, email addresses, or secret/API tokens (Gemini token metrics are counts only).

![GA4 Realtime showing browser events and the server gemini_call event in the same property](images/ga4-realtime.png)

*GA4 Realtime shows tab_view, page_view, session_open, recording_start, and gemini_call during a test on Nov 29, 2026.*

### 1.1 Audience Activity

#### 1.1.a: Metric 1 - Daily Active Users

Metric 1 is active users per day. The Data Studio view reports 60 active users across the Nov 1 to Dec 15, 2026 dashboard range (n = 60 users).

![Data Studio chart of active users per day with user, session, and source totals](images/al-who-came.png)

*Data Studio page 1 shows active users per day, users, sessions, and session sources; dashboard range Nov 1 to Dec 15, 2026, updated Nov 30, 2026.*

#### 1.1.b: Interpretation - Audience Activity

The dashboard reports 60 active users and 36 new users across Nov 1 to Dec 15, 2026. Daily activity was low and uneven while we built and tested the app, with quiet days and short spikes. The peak was Nov 29, 2026, at 19 active users. The dashboard recorded 86 sessions for 60 active users, or 1.43 sessions per active user, during the same range. Direct traffic was the main source, with 34 active users; this helps us see when students visit and return to a study app.

#### 1.1.c: Limitations - Audience Activity

- The sample is small: the dashboard reports 60 active users for Nov 1 to Dec 15, 2026, and the total includes team testing.
- Team testing is mixed with invited testers because we have not set up a GA4 internal-traffic filter.
- Ad blockers and private browsing can block GA4 events.

### 1.2 Study Flow

#### 1.2.a: Metric 2 - Flow Completion and Errors

Metric 2 is the event count at each flow step and the error-event count across the Nov 1 to Dec 15, 2026 dashboard range.

![Data Studio chart of flow event counts by step and errors by event](images/al-flow.png)

*Data Studio page 2 shows flow completion and errors by step; dashboard range Nov 1 to Dec 15, 2026, updated Nov 30, 2026.*

#### 1.2.b: Interpretation - Study Flow

Across Nov 1 to Dec 15, 2026, the flow recorded 56 login events, 35 session_create events, 52 photo_import_success events, 29 audio_process_success events, 35 build_success events, and 36 tutor_question events. The largest adjacent drop in the listed order is 21 events from login to session_create, consistent with some sign-ins that did not create a session in the same visit. The error chart shows 87 error_shown events, 35 photo_import_fail events, and 14 audio_process_fail events across that range. Client logs for Nov 1 to 30 show importPhoto returned HTTP 409 ten times because the Google Photos selection was not finished before import. We should make the picker completion state clearer and address the invalid Gemini API key and temporary model-capacity errors.

#### 1.2.c: Limitations - Study Flow

- Events are not people, and a retry counts as another event.
- Steps can be skipped or repeated, so these counts are not a strict funnel.
- The Nov 1 to Dec 15, 2026 dashboard range is a short measurement window.

### 1.3 AI Usage and Tutor Coverage

#### 1.3.a: Metric 3 - Gemini Token Use and Tutor Coverage

Metric 3 combines Gemini token use by operation and tutor coverage. The Data Studio scorecard reports 155,514.75 total_tokens for Nov 1 to Dec 15, 2026. For Nov 1 to 30, 2026, backend logs sum to 94,571 tokens for gemini.readBoardPhoto and 44,998 tokens for gemini.readRecording, a total-use ratio of 2.10 to 1.
The same dashboard view shows average latency of 55,908.26 ms for photo reading and 4,005.48 ms for recording reading across Nov 1 to Dec 15, 2026.

![Data Studio AI page with total tokens, Gemini operation comparison, and tutor coverage counts](images/al-ai.png)

*Data Studio page 3 shows total tokens, average latency by Gemini operation, and tutor coverage; dashboard range Nov 1 to Dec 15, 2026, updated Nov 30, 2026.*

#### 1.3.b: Interpretation - AI Usage and Tutor Coverage

Photo reading used 2.10 times as many total tokens as recording reading in the Nov 1 to 30, 2026 backend logs. A photo sends visual input for the model to read, and the logs contain 59 photo-reading calls compared with 30 recording-reading calls in that period. The dashboard counts 14 tutor answers as covered and 23 as not covered across Nov 1 to Dec 15, 2026. Not covered means the tutor refuses to go beyond the student's saved material, which is intended.

![Tutor answer covered by saved material and citing step 2](images/tutor-covered.png)

*The tutor cites step 2 from the saved material in this covered answer, shown Nov 29, 2026.*

![Tutor answer explaining that saved material does not cover the question](images/tutor-not-covered.png)

*The tutor says the saved material does not cover the question, shown Nov 29, 2026.*

#### 1.3.c: Limitations - AI Usage and Tutor Coverage

- Token counts are not dollar costs or measures of answer quality.
- Repeated team tests add tokens to the Nov 1 to 30, 2026 backend total.
- The covered flag is the tutor's own judgment; this Nov 29, 2026 answer used the material but displayed the not-covered label.

![Tutor answer that used saved material but displayed the not-covered label](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/team-member-results/2026-11-29/disha-tutor-covered-error.png)

*This Nov 29, 2026 tutor answer uses the material but displays the not-covered label.*

**Devices and browsers**

![Data Studio chart of active users by browser, device category, and operating system](images/al-devices.png)

*Data Studio page 4 shows browsers, device types, and operating systems; dashboard range Nov 1 to Dec 15, 2026, updated Nov 30, 2026.*

## Section 2: Google Logging

Every call to Google Photos, Gemini, the ADK agents, and Firestore writes one JSON line to Cloud Logging with operation, ok, and latencyMs. The browser sends its own events through the backend, and we do not log user content.

### 2.1 Frontend Implementation

`clientLogger.js` writes frontend events to the browser console and sends them to the backend for signed-in users. `clientLogs.js` validates those event fields and writes them to Cloud Logging with `source: "frontend"`.

```js
console[method]('[StudyBoard]', event, details || {});
if (auth.currentUser) {
  api.sendClientLog({ level, event, details }).catch(() => {});
}
```

```js
writeLog(body.level, body.event, {
  source: 'frontend',
  uid: req.uid,
  clientMessage: body.message,
  details: body.details,
});
```

#### 2.1 Results - Frontend Events

Frontend log events in Cloud Logging, Nov 1 to 30, 2026:

| Name | Count | Failed |
|---|---:|---:|
| `api_error` | 26 events | 26 events |
| `app_loaded` | 203 events | 0 events |
| `microphone_failed` | 10 events | 0 events |
| `photo_open_failed` | 1 event | 0 events |
| `photos_popup_failed` | 13 events | 0 events |

![Cloud Logging app_loaded record showing source frontend](images/al-logs-frontend.png)

*The app_loaded Cloud Logging entry has source frontend, Nov 29, 2026.*

![Cloud Run log stream with browser app_loaded entries between page requests and firestore.listSessions](images/step1-frontend-app-loaded.png)

*The Cloud Run stream shows browser app_loaded entries and firestore.listSessions around 12:56 PM PST on Nov 29, 2026.*

![Cloud Logging api_error record from the browser](images/logs-frontend.png)

*The browser api_error entry shows component studyboard, source frontend, and ERROR severity on Nov 26, 2026.*

![StudyBoard error message with a Try again button](images/error-try-again.png)

*The app shows a plain error message and Try again button for the api_error on Nov 26, 2026.*

The Nov 29 app_loaded records appear among page requests and firestore.listSessions calls. The Nov 26 api_error record is paired with the user-facing retry message shown above.

### 2.2 Backend Implementation

`logCall.js` wraps an operation, writes one structured JSON line for success or failure, and measures its elapsed time. Cloud Run sends the JSON line from stdout to Cloud Logging.

```js
const result = await work(extra);
writeLog('INFO', `${fields.operation} ok`, { ...fields, ...extra, ok: true, latencyMs: Date.now() - startedAt });
return result;
```

#### 2.2.a: Backend Logging Code

#### 2.2.b: Every Logged API Call, November 1 to 30, 2026

| Name | Count | Failed | Median ms | Slowest ms |
|---|---:|---:|---:|---:|
| `adk.agentCheck` | 3 calls | 0 calls | 3,568 ms | 19,893 ms |
| `adk.studySetPipeline` | 42 calls | 2 calls | 3,606 ms | 107,395 ms |
| `adk.tool.getSessionNotes` | 39 calls | 0 calls | 93 ms | 360 ms |
| `adk.tutorAgent` | 39 calls | 1 call | 2,252 ms | 55,486 ms |
| `api_error` | 26 events | 26 events | - | - |
| `app_loaded` | 203 events | 0 events | - | - |
| `firestore.addQuestion` | 38 calls | 0 calls | 141 ms | 287 ms |
| `firestore.createSession` | 35 calls | 0 calls | 162 ms | 371 ms |
| `firestore.deleteSession` | 6 calls | 0 calls | 255 ms | 296 ms |
| `firestore.getPickerSessionId` | 27 calls | 0 calls | 52 ms | 221 ms |
| `firestore.getSession` | 302 calls | 5 calls | 55 ms | 2,353 ms |
| `firestore.getTutorMaterial` | 39 calls | 0 calls | 93 ms | 359 ms |
| `firestore.listCards` | 122 calls | 0 calls | 110 ms | 369 ms |
| `firestore.listQuestions` | 48 calls | 0 calls | 109 ms | 752 ms |
| `firestore.listSessions` | 128 calls | 0 calls | 93 ms | 1,166 ms |
| `firestore.saveAudioResult` | 29 calls | 0 calls | 209 ms | 22,119 ms |
| `firestore.savePhotoResult` | 53 calls | 0 calls | 187 ms | 431 ms |
| `firestore.savePickerSession` | 36 calls | 0 calls | 133 ms | 456 ms |
| `firestore.saveStudySet` | 38 calls | 0 calls | 305 ms | 721 ms |
| `firestore.updateCard` | 144 calls | 1 call | 83 ms | 265 ms |
| `firestore.updateSession` | 3 calls | 0 calls | 186 ms | 229 ms |
| `gemini.readBoardPhoto` | 59 calls | 3 calls | 2,553 ms | 109,874 ms |
| `gemini.readRecording` | 30 calls | 0 calls | 1,843 ms | 70,095 ms |
| `id token rejected` | 1 event | 0 events | - | - |
| `microphone_failed` | 10 events | 0 events | - | - |
| `photo_open_failed` | 1 event | 0 events | - | - |
| `photos.createSession` | 37 calls | 1 call | 215 ms | 383 ms |
| `photos.deleteSession` | 13 calls | 0 calls | 183 ms | 274 ms |
| `photos.download` | 51 calls | 0 calls | 178 ms | 1,381 ms |
| `photos.getSession` | 27 calls | 0 calls | 165 ms | 265 ms |
| `photos.listMedia` | 17 calls | 0 calls | 299 ms | 1,122 ms |
| `photos_popup_failed` | 13 events | 0 events | - | - |
| `server listening` | 75 events | 0 events | - | - |

![Cloud Logging entry for gemini.readBoardPhoto with operation, ok, latencyMs, and totalTokens fields](images/al-logs-backend.png)

*The gemini.readBoardPhoto log entry shows operation, ok, latencyMs, and totalTokens on Nov 30, 2026.*

![Logs Explorer results with Firestore operations between HTTP requests](images/step1-backend-logs-explorer.png)

*Logs Explorer shows firestore.getSession, listCards, listQuestions, and updateCard success lines on Nov 29, 2026.*

The table includes Google Photos, Gemini, ADK, and Firestore operations in the Nov 1 to 30, 2026 window. The slowest operation was adk.studySetPipeline at 107,395 ms because it runs AI study-set generation for notes and flashcards. Firestore medians ranged from 52 ms for getPickerSessionId to 305 ms for saveStudySet; getSession had a 55 ms median and listCards had a 110 ms median.

#### 2.2.c: One Study Session in the Logs, November 29, 2026

| Pacific time | Operation | Result | Latency |
|---|---|---|---:|
| 12:26:37.299 PM PST | `gemini.readBoardPhoto` | ok | 8,582 ms |
| 12:36:48.951 PM PST | `gemini.readRecording` | ok | 1,834 ms |
| 12:37:05.621 PM PST | `adk.studySetPipeline` | ok | 2,551 ms |
| 12:38:27.088 PM PST | `adk.tool.getSessionNotes` | ok | 108 ms |
| 12:38:34.658 PM PST | `adk.tutorAgent` | ok | 39,030 ms |
| 1:06:27.866 PM PST | `firestore.updateCard` | ok | 198 ms |

This sequence follows one student from photo to tutor answer to a card marked known.

#### 2.2.d: One User Action, One Log Line

Marking the flashcard Got it changed its Firestore value from `known: false` to `known: true` on Nov 29, 2026, and Cloud Logging recorded `firestore.updateCard ok`.

![Firestore flashcard before Got it with known false](images/db-update-before.png)

*The Firestore card has known false before Got it, Nov 29, 2026.*

![Firestore flashcard after Got it with known true](images/db-update-after.png)

*The same Firestore card has known true after Got it, Nov 29, 2026.*

#### 2.2.e: Failures and Their Causes

![Cloud Logging failed ADK call with ok false and the errorMessage field](images/al-logs-error.png)

*The failed adk.studySetPipeline entry shows ok false and a notesAgent HTTP 503 error on Nov 29, 2026.*

Failures in the Nov 1 to 30, 2026 Cloud Logging window:

| Operation | Times failed | Why |
|---|---:|---|
| `adk.studySetPipeline` | 2 calls | notesAgent returned HTTP 503 while the model was experiencing high demand. |
| `adk.tutorAgent` | 1 call | tutorAgent returned HTTP 503 while the model was experiencing high demand. |
| `firestore.getSession` | 5 calls | HTTP 404; the session was not found. |
| `firestore.updateCard` | 1 call | HTTP 404; the card was not found. |
| `gemini.readBoardPhoto` | 3 calls | HTTP 401; the API key was not valid. |
| `photos.createSession` | 1 call | HTTP 400; the Google account had no Google Photos library yet. |
| Browser `api_error` | 26 events | The most common client error was importPhoto HTTP 409, 10 events; the picker selection was not finished before import. |

#### 2.2.f: Server Health

![Cloud Monitoring charts for Cloud Run requests, response codes, latency, failures, slow calls, and container instances](images/al-monitoring.png)

*Cloud Monitoring shows Cloud Run request counts, response codes, latency, failures, and instance count from Nov 1 to Dec 1, 2026.*

The dashboard plots request and failure rates, response-code classes, p50 and p95 request latency, slow calls, and Cloud Run instance count. Activity rises late in the displayed period, with brief instance increases from one to two instances.

#### 2.2.g: Improvements

- Use a fixed reporting period and a GA4 internal-traffic filter so team accounts stay separate from external users.
- Add an alert for ERROR log counts.
- Run a longer friends-and-family test and measure return visits.

---
AI use: This project's code and documentation were drafted with help from Claude (Anthropic) and GitHub Copilot, and reviewed, tested, debugged and edited by the StudyBoard team, who can explain every part of it.
