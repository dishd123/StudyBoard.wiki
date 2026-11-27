# Code Styling and Comments

StudyBoard uses consistent conventions to make a multi-person codebase
testable and traceable to focused GitHub issues. These are the conventions used
in this repository, not a separate JavaScript standard.

## Naming

- React components and component files use PascalCase, such as
  `FlashcardDeck.jsx`.
- Functions, variables, and JavaScript module files use camelCase, such as
  `readBoardPhoto` and `sessionStore.js`.
- Boolean names describe state or capability (`known`, `pending`, `canBuild`).
- Fixed error codes use uppercase snake case, such as `INVALID_NOTES_INPUT`.

## Structure and boundaries

- `frontend/` and `backend/` are separate Node packages.
- React components own presentation and UI state; frontend services own API
  requests and integrations.
- Express routes validate request context and inputs, then call backend
  services. Services own Firestore and external Google API calls.
- ADK agents and contracts live under `backend/agents/`; the build service owns
  orchestration and persistence.
- Tests use deterministic fixtures, mocks, and injected dependencies rather
  than live Gemini or Firestore calls.

## Comments and errors

Comments explain why a boundary or non-obvious decision exists; they should not
repeat the next line of code. JSDoc describes meaningful parameters, returned
values, and error conditions. Errors are validated and mapped at the layer
where they can be handled safely. User-facing messages must not expose provider
payloads, credentials, or raw exception text.

Example file header and JSDoc from `backend/services/sessionStore.js`:

```js
// Every Firestore read and write for StudyBoard (issue #34), always under users/{uid} for the verified user.
// Returns plain objects: Timestamps become ISO strings, image Bytes become data URLs, pickerSessionId stays here.

/**
 * One session document. Each store function builds its references first, so a bad id fails before any Firestore call.
 * @param {string} uid Verified Firebase user id.
 * @param {string} sessionId Session id from the URL.
 * @returns {import('firebase-admin/firestore').DocumentReference} users/{uid}/sessions/{sessionId}
 * @throws {HttpError} 400 for an invalid id.
 */
function sessionRef(uid, sessionId) {
  checkId(sessionId);
  return sessionsCollection(uid).doc(sessionId);
}
```

Example of a commented, accessible component from
`frontend/src/components/StatusMessage.jsx`:

```jsx
// Errors interrupt the screen reader; progress and success wait their turn.
let role = 'status';
let ariaLive = 'polite';
if (isError) {
  role = 'alert';
  ariaLive = 'assertive';
}
```

## Issue and file tracking

Work is assigned through focused GitHub issues, generally one issue per major
feature/component change, and completed through pull requests. A shared file
may appear in more than one issue when integrations require it. For example,
#43 covers browser recording, #44 the Gemini audio service, #45 the audio route,
and #46–#49 the notes agent, cards agent, pipeline, and build service.

## Representative source

- [`StatusMessage.jsx`](https://github.com/dishd123/StudyBoard/blob/main/frontend/src/components/StatusMessage.jsx)
- [`photos.js`](https://github.com/dishd123/StudyBoard/blob/main/backend/routes/photos.js)
- [`sessionStore.js`](https://github.com/dishd123/StudyBoard/blob/main/backend/services/sessionStore.js)
- [`buildService.js`](https://github.com/dishd123/StudyBoard/blob/main/backend/services/buildService.js)
- [`studySetPipeline.js`](https://github.com/dishd123/StudyBoard/blob/main/backend/agents/studySetPipeline.js)
- [`AudioRecorder.jsx`](https://github.com/dishd123/StudyBoard/blob/main/frontend/src/components/AudioRecorder.jsx)
