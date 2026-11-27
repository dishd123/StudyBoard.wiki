# Description

## Architecture

```mermaid
flowchart LR
  U[Student] --> F[React app in browser]
  F -->|Firebase ID token| E[Express API on Cloud Run]
  F -->|Sign-in| A[Firebase Authentication]
  E -->|Photo and audio understanding| G[Gemini API]
  E -->|notesAgent then cardsAgent| P[ADK study-set pipeline]
  E -->|Tutor agent and getSessionNotes tool| T[Grounded tutor]
  E -->|Admin SDK, user-scoped reads and writes| D[(Cloud Firestore)]
  E --> L[Cloud Logging]
  F --> GA[Google Analytics 4]
  E --> GA
```

The browser authenticates the student with Firebase and sends the resulting ID
token with API requests. Express verifies the identity and owns all application
data access. For source material, the server makes two direct Gemini calls:
Gemini reads the board photo into ordered steps, and transcribes the recording
into tagged spoken points. For a study-set build, the ADK pipeline runs
`notesAgent` followed by `cardsAgent`. The tutor is a separate agent: its
`getSessionNotes` tool loads only the signed-in student's material for the
current session. Firestore is accessed through the Admin SDK in Express; the
browser does not access Firestore directly.

The primary photo path is upload from a phone or computer. The browser resizes
the image before upload; Gemini reads the larger copy while Firestore stores
bounded preview images. Google Photos import remains available to eligible
Google sign-ins. A session holds one photo and one processed recording at a
time.

## Project history

The available board captures show the project board at four points in the
build. The fifth capture and commit-history screenshot still need to be added.

| Evidence | Date | Image |
| --- | --- | --- |
| Board screenshot 1 | November 17, 2026 | ![Board screenshot 1](images/board-1-11-17.png) |
| Board screenshot 2 | November 17, 2026 | ![Board screenshot 2](images/board-2-11-17.png) |
| Board screenshot 3 | November 20, 2026 | ![Board screenshot 3](images/board-3-11-20.png) |
| Board screenshot 4 | November 22, 2026 | ![Board screenshot 4](images/board-4-11-22.png) |
| Commit history | `[capture date]` | `images/commits-2026-11-29.png` |

The local screenshot set also includes `thumbnail-code.png`, an implementation
detail capture. The commit-history image is not in the local screenshot set.

## Major code areas

| Area / major files | Related issues | Responsibility |
| --- | --- | --- |
| `frontend/src/app/App.jsx`, `frontend/src/pages/Dashboard.jsx`, `SessionWorkspace.jsx` | #160, #36, #143 | Sign-in gate, session dashboard, and Material/Notes/Study workspace. |
| `frontend/src/components/PhotoUploadPanel.jsx`, `PhotoImportPanel.jsx`, `MaterialTab.jsx` | #171, #42, #54 | Device upload, Google Photos import, and source-material workflow. |
| `frontend/src/components/AudioRecorder.jsx`, `NotesTab.jsx`, `StudyTab.jsx`, `FlashcardDeck.jsx`, `TutorPanel.jsx` | #43, #55, #9, #56, #57 | Recording, aligned notes, flashcards, and typed tutor UI. |
| `frontend/src/services/apiClient.js`, `analytics.js`, `clientLogger.js` | #4, #59, #62 | Authenticated API calls, GA4 client events, and safe browser diagnostics. |
| `backend/server.js`, `backend/middleware/authMiddleware.js`, `errorHandler.js`, `rateLimit.js` | #16, #30, #148, #149 | Express app, verified user context, safe errors, and per-user limits. |
| `backend/routes/sessions.js`, `backend/services/sessionStore.js` | #35, #34 | Session/card endpoints and user-scoped Firestore persistence. |
| `backend/routes/photos.js`, `backend/services/photosService.js`, `geminiPhotoService.js` | #41, #38, #40 | Device/Google Photos import and direct Gemini board reading. |
| `backend/routes/audio.js`, `backend/services/geminiAudioService.js` | #45, #44 | Runtime recording validation and direct Gemini audio processing. |
| `backend/agents/notesAgent.js`, `cardsAgent.js`, `studySetPipeline.js`, `tutorAgent.js` | #46, #47, #48, #51 | Sequential notes/cards generation and grounded tutor agent. |
| `backend/services/buildService.js`, `tutorService.js`, `backend/routes/agents.js` | #49, #52, #53 | Build/rebuild, tutor persistence, and agent API routes. |
| `firestore.rules`, `firestore.indexes.json`, `backend/services/ga4Service.js`, `logCall.js` | #32, #33, #60, #61 | Firestore access policy/index and server analytics/logging. |
| Root `package.json`, `README.md` | #13, #95 | Build/development scripts, project overview, setup, and deployment. |

See the [[Code]] page for the repository tree and the README for local setup and
deployment commands.

## Team contributions

The GitHub issue and commit history is the source of truth for individual
contributions. These examples are not a complete authorship accounting:

- **Disha Deshmukh:** integrated the core application and backend; commits
  include photo upload (#171), email/password sign-in (#170), and the ADK
  pipeline/tutor integration.
- **Venkatesh Katta:** contributed the ADK agent check (PR #140) and the Code
  Styling and Comments wiki content (PR #142).
- **Huda Joad:** owned Firestore schema and analytics planning/documentation
  issues, including #31, #58, #92, and #94.
- **Ndeye Traore:** coordinated friends-and-family testing and tester feedback.

Add the requested commit-history screenshot and update this summary from the
final issue/PR log before publishing. The code table is a guide to major
components, not an exhaustive list of every source file or contributor.

## Changes from the proposal and known limits

- Cloud Vision is not used. Gemini reads the handwriting, following instructor
  feedback to try Gemini alone first.
- The Project 1 pages moved from AWS to the same Cloud Run service as the app.
- Email/password accounts were added alongside Google sign-in.
- Device photo upload is the main path; Google Photos import remains available.
- Each session holds one photo and one processed recording. Replacing either
  input makes an existing study set need a rebuild.
- Unreadable handwriting is marked rather than guessed. Messy handwriting can
  reduce note quality.
- A rebuild replaces the generated cards; previous “known” marks do not carry
  over.
- Safari audio behavior must be described from the final browser test table;
  include the observed browser/version and outcome rather than generalizing.

## Friends-and-family test week

`[Add the final number of testers, number of complete runs, test dates, and a
short summary of the feedback form. Do not estimate these values.]`
