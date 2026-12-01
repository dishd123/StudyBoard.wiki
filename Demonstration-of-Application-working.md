# Demonstration of Application working

**On this page:** [Core workflow](#sign-in-and-create-a-session) | [Huda's demonstration](#second-team-member-demonstration--huda-joad) | [Two-member results](#application-demonstration--two-team-members) | [Google Photos BST import](#google-photos-import--binary-search-trees) | [Browser results](#accessibility-and-browser-results) | [Google Database](https://github.com/dishd123/StudyBoard/wiki/Google-Database) | [Analytics and Logging](https://github.com/dishd123/StudyBoard/wiki/Analytics-Logging)

StudyBoard's SocialNetwork X source is Google Photos, accessed through the
Google Photos Picker API, an approved source for the course project. Users can
also upload a photo from a phone or computer, which
is the main path for friends and family.

Gemini reads the board photo and processes the spoken recording. The Google
ADK pipeline runs the notes agent followed by the flashcard agent. A separate
tutor agent uses the current session’s saved notes.

## Sign in and create a session

Sign in with email/password or Google. From the dashboard, enter a session
title and course, then create a study session.

![Email account sign-in](images/email-account.png)

The available capture shows the email account sign-in. There are no separate
dashboard or new-session form screenshots in the supplied capture set.

## Add a board photo

Choose **Upload a photo** to select a device image. For Google Photos, start a
Picker session, select one photo in Google Photos, return to StudyBoard, and
import the selected item. The application stores a bounded preview and the
recognized steps; Gemini reads the larger processing copy.

![Upload a photo from a device](images/photo-upload.png)

![Import a photo from Google Photos](images/photo-import.png)

The captured programming-lecture board lists variables and data types,
if/else statements, and loops. The local screenshot set also includes a
before/after pair for adding a new photo:

![Before adding the new photo](images/new-photo-before.png)

![After adding the new photo](images/new-photo-after.png)

## Record an explanation

Start a browser microphone recording, stop it manually or at the three-minute
limit, and play it back. **Re-record** replaces the take. **Use this recording**
submits it for processing; the saved result includes a transcript and
explanation/correction/emphasis points.

![Recording](images/recording.png)

![Saved recording result](images/recording-result.png)

## Build and review notes

Choose **Make notes and flashcards**. The server validates the material, runs
the notes agent and then the cards agent, and saves the result. In the
programming-lecture example, the notes align the three recognized board topics
with the recorded explanations; the screenshot shows no corrections for those
three rows.

![Notes result from the programming-lecture example](images/notes-tab.png)

### Separate correction example

This team-contributed capture shows a separate Gaussian-blur example: its
saved audio points identify a correction from 1.4 to 2. It is a different
session from the programming-lecture board above and shows the Material view,
not the Notes view.

![Separate Gaussian-blur material and saved audio correction](images/sigma-notes.png)

## Study and ask the tutor

In **Study**, flip cards, navigate, mark cards **Got it** or **Still learning**,
and filter to cards not yet known. A typed tutor question is answered from the
current session's saved material. The tutor shows source steps for covered
answers and indicates when the material does not cover a question.

![Covered tutor question](images/tutor-covered.png)

![Tutor question not covered by the saved material](images/tutor-not-covered.png)

The covered example above cites step 2. In a separate earlier Chrome
compatibility test, a covered answer was also labeled “Not covered”; that
observation is retained in the [Chrome report](https://github.com/dishd123/StudyBoard/blob/main/docs/chrome-compatibility.md).
The two screenshots and sessions should not be conflated.

## Replace material, rebuild, and retry

Replacing a photo or recording marks an existing study set as needing a rebuild.
A successful rebuild replaces the cards and resets their known state. Errors
show a plain message and a retry action.

![Audio result after replacing the recording](images/new-audio-after.png)

![Error message with a retry option](images/error-try-again.png)

![Google Photos selection must be finished before import](images/fallback-finish-picking.png)

![Unsupported photo fallback](images/fallback-not-a-photo.png)

## Second Team Member Demonstration — Huda Joad

Disha's programming-lecture walkthrough above and Huda Joad's separate
operating-systems session show results from two team members. Huda's material
view shows her board image and the saved text from her spoken explanation; her
Study view shows the resulting six-card deck. These screenshots have been cropped
to remove browser, session and account identifiers.

![Huda's operating-systems board and saved explanation](images/huda-material-redacted.png)

![Huda's generated operating-systems flashcards](images/huda-flashcards-redacted.png)

See [Issue #86](https://github.com/dishd123/StudyBoard/issues/86) for the
historical account-testing evidence. Huda's two accounts are not presented as
two separate team members.

## Evidence limits

The replacement-audio screenshot shows the result after replacement. A matching
before-and-after capture of the same re-record and rebuild sequence is not
available. The browser reports below cover representative accessibility checks.

## Processing and deployment evidence

Firestore structure, stored session data, cards, questions and historical
database-operation examples are documented in the [Google Database Wiki](https://github.com/dishd123/StudyBoard/wiki/Google-Database).

These are the supplied captures of direct Gemini checks and server logs. The
filtered Gemini, ADK and Photos/Firestore log views show no matching entries;
the frontend diagnostics capture shows an error entry:

![Gemini photo check with clear writing](images/gemini-photo-clear.png)

![Gemini photo check with messy writing](images/gemini-photo-messy.png)

![Gemini photo check with no writing](images/gemini-photo-no-writing.png)

![Gemini audio check](images/gemini-audio.png)

![Gemini server log](images/logs-gemini.png)

![ADK server log](images/logs-adk.png)

![Photos and Firestore server log](images/logs-photos-firestore.png)

![Frontend diagnostics log](images/logs-frontend.png)

Implementation references: [Gemini photo processing](https://github.com/dishd123/StudyBoard/blob/main/backend/services/geminiPhotoService.js), [Gemini audio processing](https://github.com/dishd123/StudyBoard/blob/main/backend/services/geminiAudioService.js), [the ADK sequential pipeline](https://github.com/dishd123/StudyBoard/blob/main/backend/agents/studySetPipeline.js), and [the tutor agent](https://github.com/dishd123/StudyBoard/blob/main/backend/agents/tutorAgent.js).

The supplied ADK and deployment captures are:

![ADK agent test](images/agents-test-1.png)

![ADK agent check](images/agent-check.png)

![Cloud Run service](images/cloudrun-service.png)

![Cloud Run secrets configuration](images/cloudrun-secrets.png)

## Fallback behavior

- Unreadable board parts are listed instead of guessed.
- The Gemini SDK can retry a busy call up to three times.
- A study-set build retries once; after a second failure, the session is marked
  failed and the UI offers a rebuild.
- If Google Photos selection is unfinished, the page says to finish picking
  first and keeps the link to the Picker.
- If the browser cannot read the selected image, the page shows a plain error
  and preserves the earlier photo.
- More than 30 AI calls in an hour is rate-limited with a plain message.
- Errors expose a **Try again** action when retry is available.

## Accessibility and browser results

![Lighthouse evidence](images/lighthouse.png)

Representative keyboard and responsive results are recorded in the Edge and
Safari sections below. The separate [Chrome report](https://github.com/dishd123/StudyBoard/blob/main/docs/chrome-compatibility.md)
records its own environment, outcomes and limitations. F21 keyboard-use
evidence, examples of image alt text, and screen-reader-announced status
messages remain to be added.


### Microsoft Edge compatibility

The [complete Edge report](https://github.com/dishd123/StudyBoard/blob/main/docs/edge-compatibility.md)
records testing on November 26, 2026, with Microsoft Edge 158.0.4370.45
(64-bit) on Windows NT 10.0 build 26200. These tests used separate Canny test
material, not the programming-lecture board shown in the main walkthrough.

The report records passes for Google sign-in, session creation, device photo
upload, a later Google Photos import, recording, audible playback and
re-recording, notes and flashcards, covered and uncovered tutor questions,
replacement and rebuild, microphone-permission recovery, Picker cancellation
and retry, keyboard navigation, and a 390 CSS-pixel responsive viewport.
The Photos import and audible playback included user-confirmed observations.
An earlier Photos authorization attempt showed an unverified-app warning.
The original microphone retry button was not exercised; recording resumed after
permission was restored and the page reloaded. The recording MIME type was not
observed, and the responsive and keyboard checks were not a full accessibility
audit.

### Safari compatibility

The [complete Safari report](https://github.com/dishd123/StudyBoard/blob/main/docs/safari-compatibility.md)
records testing on November 26–27, 2026, in Safari 26.6 (21624.4.5.11.5)
on macOS 26.6 (25G72), using a MacBook Air with Apple M5. The recorded results
are **23 PASS, 0 FAIL, and 1 BLOCKED**. These checks also used separate Canny
test material, not the programming-lecture board above.

The tester reported successful Google authentication and Google Photos Picker
import, recording and processing, audible playback, re-recording, notes and
flashcards, covered and uncovered tutor questions, replacement and rebuild,
microphone denial and recovery, Picker cancellation and reopening, keyboard
navigation, and responsive checks at 390 CSS pixels. Some results were tester
confirmations; sign-in, Picker, and active-recording screenshots were not
captured. The selected recording MIME type was **not observed**, accounting for
the blocked observation. Safari WebDriver opened an isolated window, so the
authenticated workflow was tested in the regular Safari session. These checks
are not a complete accessibility or security audit.

## Application Demonstration — Two Team Members

*November 29, 2026 | CS651 Web Systems — StudyBoard Project 2*

### Overview

To evaluate StudyBoard across separate authenticated accounts, two team members — **Venkatesh Katta** and **Disha Deshmukh** — completed application demonstrations using their own accounts.

Each demonstration followed the StudyBoard learning workflow:

**Sign in → Upload board → Record explanation → Generate notes and flashcards → Ask tutor → Review flashcards**

Both participants used the same CS101 board image, providing a consistent source for comparing the generated results. Each supplied a separate spoken explanation and confirmed that their recording was audible and understandable.

The demonstrations were performed with participant authorization, with the testing assistant operating the interface. The screenshots below capture actual application results rather than simulated examples.

### Results at a Glance

| Evaluation metric | Venkatesh | Disha |
|---|:---:|:---:|
| Authenticated account | Verified by participant | Verified by participant |
| Extracted board entries | 4 | 4 |
| Generated note rows | 4 | 4 |
| Generated flashcards | 5 | 5 |
| Covered tutor response | Correctly cites step 2 | Cites step 2; incorrect coverage label |
| Uncovered tutor response | Correctly identified | Correctly identified |
| Flashcard progress after reopening | 1 known / 4 learning | 1 known / 4 learning |
| Documented issues | No issue in evaluated responses | 2 accuracy/classification issues |

The results demonstrate successful study-material generation and saved review progress across two participant-owned accounts, while also identifying areas requiring improvement.

---

### Demonstration 1 — Venkatesh Katta

**Test scenario:** CS101 study session using the university account.

StudyBoard processed the uploaded board into four entries. After the spoken explanation was saved, the application generated four aligned notes and five flashcards.

#### Generated Study Notes

![Venkatesh's generated CS101 notes](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/team-member-results/2026-11-29/venkatesh-notes.png)

*Figure 1. Four generated notes corresponding to the uploaded board and recorded explanation.*

#### Context-Aware Tutor

The tutor answered a question about the saved if/else material and referenced **step 2**.

![Venkatesh's covered tutor response](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/team-member-results/2026-11-29/venkatesh-tutor-covered.png)

*Figure 2. Tutor response using the saved study material and citing its source step.*

#### Flashcard Review and Persistence

The application generated five flashcards. After a card was marked **Got it**, the review state displayed **1 known / 4 learning**, which remained visible after reopening the session.

**Supporting evidence:** [Generated flashcard](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/team-member-results/2026-11-29/venkatesh-flashcard.png) · [Persisted review progress](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/team-member-results/2026-11-29/venkatesh-card-progress.png)

**Outcome:** The evaluated note generation, tutor response, and saved flashcard progress behaved as expected.

---

### Demonstration 2 — Disha Deshmukh

**Test scenario:** Independently authenticated CS101 study session.

Disha used the same CS101 source photograph with her own 43-second spoken recording. StudyBoard produced four note rows and five flashcards.

The demonstration verified the primary workflow and also revealed two important output-quality issues.

#### Generated Study Notes

![Disha's generated CS101 notes](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/team-member-results/2026-11-29/disha-notes.png)

*Figure 3. Four generated note rows. The homework entry contains an unsupported interpretation, discussed below.*

The notes matched the general subject matter, but the Chapter 3 homework entry was described as a **reading assignment**. Neither the photographed board nor the transcript established that interpretation.

This identifies an opportunity to improve how generated notes preserve source meaning without adding unsupported details.

#### Tutor Response and Coverage Classification

![Disha's covered tutor response showing incorrect classification](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/team-member-results/2026-11-29/disha-tutor-covered-error.png)

*Figure 4. The tutor discusses the relevant if/else material and cites step 2, but incorrectly displays the not-covered indicator.*

The tutor's answer referenced appropriate saved material; however, its **Not covered by your material** classification contradicted the answer.

A separate question about the capital of France was correctly identified as outside the saved CS101 content.

#### Flashcard Review and Persistence

Five flashcards were generated. After selecting **Got it**, the first card's review state persisted when the session was reopened.

**Supporting evidence:** [Generated flashcard](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/team-member-results/2026-11-29/disha-flashcard.png) · [Uncovered tutor question](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/team-member-results/2026-11-29/disha-tutor-uncovered.png) · [Persisted review progress](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/team-member-results/2026-11-29/disha-card-progress.png)

**Outcome:** Core generation and persistence functions succeeded, with two documented accuracy/classification defects.

---

### Evaluation Findings

| Area | Finding | Implication |
|---|---|---|
| Authentication | Both team members accessed separate accounts | Supports multi-account functional testing |
| Image processing | Four entries extracted in each demonstration | The shared CS101 board was processed successfully |
| Audio processing | Each explanation was saved and reviewed | Supports spoken-input functionality |
| Notes and cards | Four note rows and five flashcards per session | Demonstrates study-material generation |
| Tutor grounding | Responses cited saved steps | Shows source referencing, though classification was not consistently correct |
| Review persistence | Known-card state survived reopening | Supports persistent flashcard progress |
| Output accuracy | Two defects identified in Disha's session | Indicates areas for further validation |

### Lessons Learned

The demonstrations show that StudyBoard can transform photographed and spoken class material into study resources across separate user accounts.

They also highlight two important engineering lessons:

**1. Generated content must preserve source meaning.** Even when an AI-generated note is generally relevant, an unsupported detail can change the meaning of a student's assignment.

**2. Tutor answers and coverage labels must remain consistent.** An answer that cites relevant material should not simultaneously be classified as uncovered without a valid reason.

These observations provide concrete directions for improving output validation and tutor coverage classification.

### Evidence Scope and Limitations

The demonstrations establish observed application behavior, not comprehensive accuracy or security certification.

- Both participants used the same CS101 photograph; different-image coverage was not evaluated in this comparison.
- Photo input used device upload rather than a new Google Photos import.
- One flashcard answer was examined in depth for each participant; the remaining cards were not independently evaluated.
- Account ownership and audible playback were participant-confirmed. Raw recordings were not published.
- Reopening the sessions demonstrated saved progress at the application level, but these particular tests did not include direct Firestore inspection.
- Participants authorized the tests, while the testing assistant operated the interface.
- The two documented failures are retained in the evidence rather than corrected or concealed.

### Supporting Documentation

The broader application workflow, including image import, recording, notes, flashcards, tutor behavior, rebuilds, and error handling, is described in the existing **Demonstration of Application working** Wiki page.

The published repository also contains the [full set of nine team-member evidence screenshots](https://github.com/dishd123/StudyBoard/tree/main/docs/images/team-member-results/2026-11-29).

These results support the CS651 Project 2 requirement to present separate application results from at least two team members. Final acceptance remains subject to instructor evaluation.

## Google Photos import — Binary Search Trees

On November 29, 2026, the university-account tester added a **synthetic, AI-generated handwriting-style** Binary Search Trees test image to Google Photos. It is a test asset, not a photograph of actual handwriting. The tester authorized the Google Photos Picker and confirmed selecting the newly added image; StudyBoard then reported a successful import.

![Synthetic BST image open in Google Photos](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/final-compliance-2026-11-29/google-photos/01-google-photos-viewer.png)

*The newly added test image in the Google Photos viewer. The tester confirmed the upload.*

![BST session before photo import](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/final-compliance-2026-11-29/google-photos/02-before-import.png)

*The new BST session before import.*

![Successful Google Photos import](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/final-compliance-2026-11-29/google-photos/03-import-success.png)

![BST image and extracted steps](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/final-compliance-2026-11-29/google-photos/04-bst-extracted.png)

*StudyBoard displayed the imported image and extracted its four BST points accurately.*

![Earlier CS101 session output](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/final-compliance-2026-11-29/google-photos/05-earlier-cs101.png)

*Earlier, separate CS101 session output: variables, if/else, loops, and homework. The BST result above is a different session and shows different source content.*

The Picker selection was confirmed by the tester; a screenshot of the selection itself was not captured before the Picker closed. No recording, notes, or flashcards were generated for this BST session in this test. The original BST session remains available for the presentation.
