# Google Database

**On this page:** [Security and ownership](#security-and-ownership) | [Documents and fields](#documents-and-fields) | [Writes and queries](#writes-and-queries) | [Historical screenshots](#screenshots-data-structure-and-beforeafter-captures) | [Verified CRUD evidence](#verified-firestore-crud-evidence--november-29-2026) | [Application demonstration](https://github.com/dishd123/StudyBoard/wiki/Demonstration-of-Application-working)

This page summarizes the implemented
Firestore structure and operations. The database is the `(default)` database
in Firestore Native mode, Standard edition.

The Cloud Run runtime identity is `studyboard-run`, with the
`roles/datastore.user` role for database access.

## Security and ownership

The data tree is:

```text
users/{uid}/sessions/{sessionId}
users/{uid}/sessions/{sessionId}/cards/{cardId}
users/{uid}/sessions/{sessionId}/questions/{questionId}
```

The browser calls authenticated `/api` endpoints. Express verifies the Firebase
ID token and obtains `uid` from that verified request context. The backend
Firebase Admin SDK builds every Firestore path under that UID. Firestore rules
deny direct browser reads and writes; the Admin SDK bypasses those rules, so
backend ownership checks are still required.

There are no separate `courses`, `runs`, `boards`, `recordings`, or
`tutor-history` collections. `course` is a free-text field on a session. The
photo and audio processing results are stored on that session; raw audio and
full-size source images are not persisted.

## Documents and fields

### Session

Path: `users/{uid}/sessions/{sessionId}`.

| Field | Stored value |
| --- | --- |
| `title`, `course` | Session title and free-text course. |
| `status` | `draft`, `ready`, or `failed`. |
| `errorMessage`, `needsRebuild` | Safe build error and whether changed input requires a rebuild. |
| `photo` | `null` or one photo result (below). |
| `audio` | `null` or one processed recording result (below). |
| `summary`, `notes` | Generated summary and aligned notes; initially `null`. |
| `cardCount` | Count of saved cards; initially `0`. |
| `builtAt`, `createdAt`, `updatedAt` | Firestore server timestamps or `null` where not yet applicable. |
| `pickerSessionId` | Temporary Google Photos Picker ID, server-only; never returned to the browser. |

The `photo` map contains bounded `thumbnail` and `icon` Firestore bytes with
their MIME types, a title, ordered `steps` (`number` and `text`), `unreadable`
text, and `importedAt`. The full source image, access token, download URL, and
image archive are not stored.

The `audio` map contains the transcript, tagged `points` (`kind` and `text`),
duration in seconds, and `recordedAt`. The raw recording, browser Blob, base64
audio, and playback URL are not stored.

Each embedded note contains `stepNumber`, original `boardText`, `explanation`,
and `correction`. Agent-only alignment data is not persisted.

### Cards

Path: `users/{uid}/sessions/{sessionId}/cards/{cardId}`.

| Field | Meaning |
| --- | --- |
| `question`, `answer` | Flashcard prompt and answer grounded in the saved material. |
| `stepNumber` | Source photo step. |
| `known` | Whether the student marked the card known. |
| `createdAt` | Server timestamp. |

The API adds the document ID as `id`. A rebuild replaces the generated cards and
resets their `known` values.

### Tutor questions

Path: `users/{uid}/sessions/{sessionId}/questions/{questionId}`.

| Field | Meaning |
| --- | --- |
| `question`, `answer` | Typed question and tutor response. |
| `stepsUsed` | Validated source steps, or an empty array when uncovered. |
| `covered` | Whether the saved material supports the answer. |
| `askedAt` | Server timestamp. |

The application returns the most recent 20 questions. There is no separate
tutor-history collection.

## Writes and queries

| Application action | Firestore operation |
| --- | --- |
| Create a session | Create a session document with draft defaults and server timestamps. |
| Rename/change course | Update only supplied fields and `updatedAt`. |
| Import/replace photo or audio | Update the corresponding session map; preserve the other input and mark existing notes as needing a rebuild. |
| Build/rebuild | Replace generated fields and cards atomically; set ready state and build timestamp. |
| Mark known/learning | Update a card's `known` field. |
| Delete a card | Batch-delete the card and decrement `cardCount`. |
| Ask the tutor | Add a question document to the session's `questions` subcollection. |
| Delete a session | Recursively delete the session and its cards and questions. |

Queries used by the app:

- Sessions: `createdAt` descending.
- Sessions in one course: equality on `course`, then `createdAt` descending.
- Cards: all cards in a session, or `known == false`; sort by `stepNumber`.
- Tutor history: `askedAt` descending, limited to 20.

`firestore.indexes.json` declares the composite sessions index on `course`
ascending and `createdAt` descending. Card sorting happens in application code,
so the unknown-card filter does not require another composite index.

## Screenshots: Data structure and before/after captures

The screenshots contains the data structure and before/after captures:

### Stored documents

![Firestore session document](images/firestore-session.png)

![Firestore cards subcollection](images/firestore-cards.png)

![Firestore questions subcollection](images/firestore-questions.png)

### Adding a session

![Before adding a session](images/db-add-before.png)

![After adding a session](images/db-add-after.png)

### Updating a session

![Before updating a session](images/db-update-before.png)

![After updating a session](images/db-update-after.png)

### Deleting a session

![Before deleting a session](images/db-remove-before.png)

![After deleting a session](images/db-remove-after.png)


## Source

- [`sessionStore.js`](https://github.com/dishd123/StudyBoard/blob/main/backend/services/sessionStore.js)
- [`firestore.rules`](https://github.com/dishd123/StudyBoard/blob/main/firestore.rules)
- [`firestore.indexes.json`](https://github.com/dishd123/StudyBoard/blob/main/firestore.indexes.json)
- [`firebaseAdmin.js`](https://github.com/dishd123/StudyBoard/blob/main/backend/services/firebaseAdmin.js)

## Verified Firestore CRUD evidence — November 29, 2026

The existing setup and schema sections above describe StudyBoard’s Firestore Native database, user-scoped sessions, card and question subcollections, and backend authorization. The following results supplement the existing historical screenshots.

### Create and read/query

A university-account tester created an empty `Firestore CRUD Verification` session through StudyBoard. The matching Firestore document was subsequently inspected, showing the expected `CS651 Test` course, draft status, server creation timestamp, and zero cards. Its long title is truncated in the focused field-list screenshot; the full title was observed in the Console.

![Created disposable draft](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/final-compliance-2026-11-29/google-database/01-created-session.png)

![Course-filtered session](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/final-compliance-2026-11-29/google-database/02-course-filter.png)

![Firestore draft fields before rename](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/final-compliance-2026-11-29/google-database/05-firestore-before.png)

`POST /api/sessions` creates the document with server timestamps. `GET /api/sessions?course=...` uses a Firestore course equality filter followed by `createdAt` descending; `GET /api/sessions/:sid` reads one session and its cards. The course filter and reopening were observed in the app. The source-code mapping is implementation evidence rather than a direct trace of the database query.

### Update

The session was renamed in the app; the same Firestore document displayed the updated title.

![Renamed test session in StudyBoard](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/final-compliance-2026-11-29/google-database/06-app-renamed.png)

![Updated Firestore title field](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/final-compliance-2026-11-29/google-database/07-firestore-title-after.png)

`PATCH /api/sessions/:sid` updates supplied title/course fields and `updatedAt`. Separately, prior Console captures from a **different session** show a card’s `known` field before and after an app action:

![Historical card known false](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/final-compliance-2026-11-29/google-database/03-historical-card-before.png)

![Historical card known true](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/final-compliance-2026-11-29/google-database/04-historical-card-after.png)

### Delete

After the owner approved deletion of the empty test session, StudyBoard reported it deleted. The same Firestore path showed no document, and attempting to reopen the session in the app returned not found.

![Application deletion status](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/final-compliance-2026-11-29/google-database/08-app-deleted.png)

![Firestore document absent](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/final-compliance-2026-11-29/google-database/09-firestore-absent.png)

![Deleted session cannot be reopened](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/final-compliance-2026-11-29/google-database/10-app-not-found.png)

`DELETE /api/sessions/:sid` delegates to the backend’s recursive deletion after ownership checks. This draft had zero cards and no generated materials: **deletion of populated card and question subcollections was not verified**. The implemented unknown-card and tutor-history queries were not exercised in this empty draft. Nine mocked session-route tests passed; those tests do not prove live Firestore behavior.
