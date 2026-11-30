# Demonstration of Application working

StudyBoard's SocialNetwork X source is Google Photos, accessed through the
Google Photos Picker API, an approved source for the course project. Users can
also upload a photo from a phone or computer, which
is the main path for friends and family.

Cloud Vision is not used. Following the instructor's feedback of November 4,
Gemini reads the handwriting directly.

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

## Required assignment evidence still to attach

The local screenshot set supplies many of the requested examples. Add the
remaining evidence requested by the build guide before treating this page as
final:

- Any remaining feedback-test captures.
- The before/after re-record/rebuild pair.
- Any remaining accessibility evidence beyond the representative browser and keyboard checks summarized below.

For readable screenshots, hide tokens, email addresses, unrelated photos,
question text that identifies a tester, and other private material.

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

## Application results from two team members — November 29, 2026

StudyBoard was tested using separate authenticated accounts belonging to **Venkatesh Katta** and **Disha Deshmukh**. Each participant confirmed ownership of their account, provided a spoken explanation, and confirmed understandable microphone playback. The testing assistant operated the application interface with their permission. The captures below show actual saved results, not mockups.

Both participants deliberately used the **same CS101 board photograph**, allowing comparable workflows; this demonstrates two distinct users, **not** different source-image coverage. Each participant's results are presented separately as required for the CS651 Project 2 application demonstration.

### 1. Venkatesh — university-account CS101 session

The board was processed into four entries; the recording produced tagged explanation points. StudyBoard generated **four note rows** and **five flashcards**. A covered if/else question received an answer citing **step 2**. After **Got it** was selected, **1 known / 4 learning** remained displayed after reopening the session.

![Venkatesh university account: four generated CS101 note rows](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/team-member-results/2026-11-29/venkatesh-notes.png)

*Venkatesh's generated notes, captured from his university-account session.*

![Venkatesh: tutor answer to a covered if/else question citing step 2](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/team-member-results/2026-11-29/venkatesh-tutor-covered.png)

*The covered tutor answer refers to step 2 of the saved material.*

Additional evidence: [generated flashcard](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/team-member-results/2026-11-29/venkatesh-flashcard.png) · [saved Got it progress](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/team-member-results/2026-11-29/venkatesh-card-progress.png).

### 2. Disha — independently authenticated CS101 session

Disha's account processed the same CS101 board and a separate **43-second spoken recording**. StudyBoard generated **four note rows** and **five flashcards**. The first card's **Got it** state persisted after reopening. An unrelated geography question was correctly identified as outside the study material.

![Disha: four aligned notes with an unsupported reading-assignment inference visible](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/team-member-results/2026-11-29/disha-notes.png)

*Disha's generated notes. The homework row contains a documented AI accuracy error described below.*

![Disha: covered if/else answer cites step 2 but is incorrectly labeled not covered](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/team-member-results/2026-11-29/disha-tutor-covered-error.png)

*The tutor cites step 2 but simultaneously marks the covered question as not covered.*

Additional evidence: [generated flashcard](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/team-member-results/2026-11-29/disha-flashcard.png) · [correctly uncovered question](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/team-member-results/2026-11-29/disha-tutor-uncovered.png) · [saved Got it progress](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/team-member-results/2026-11-29/disha-card-progress.png).

### Observed results and limitations

| Check | Venkatesh | Disha |
| --- | --- | --- |
| Separate participant-owned account | Participant-confirmed | Participant-confirmed |
| Board/image processing | Four extracted entries | Four extracted entries |
| Notes generated | Four rows | Four rows, **one unsupported inference** |
| Flashcards generated | Five | Five |
| Covered tutor answer | Answer cites step 2 | Answer cites step 2 **but has incorrect coverage label** |
| Unrelated question | Correctly not covered | Correctly not covered |
| Review progress after reopening | 1 known / 4 learning | 1 known / 4 learning |
| Direct database inspection | Not part of these university-account captures | Not performed |

**Known defects:** Disha's notes reinterpret “Chapter 3 homework” as a **reading** assignment, although the source material does not establish that. Her tutor response discusses the if/else topic and cites step 2 but incorrectly displays **“Not covered by your material.”** These are genuine observed failures and have not been silently corrected.

**Evidence scope:** Both demonstrations used device photo upload, not a fresh Google Photos import. One flashcard answer was inspected in depth in each session; the other cards were not independently evaluated. The original recordings are not published. Participant confirmation supports account ownership and audible playback, whereas these screenshots provide application results; they do not establish a direct database audit or prove independent execution of the UI by each participant.
