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

The local screenshot set also includes a before/after pair for adding a new
photo:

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
the notes agent and then the cards agent, and saves the result. In this example,
the board says `σ = 1.4`; the spoken explanation corrects it to `2`. Notes keep
the written value and show the spoken correction separately.

![Notes result from the live application](images/notes-tab.png)

![Sigma correction example](images/sigma-notes.png)

## Study and ask the tutor

In **Study**, flip cards, navigate, mark cards **Got it** or **Still learning**,
and filter to cards not yet known. A typed tutor question is answered from the
current session's saved material. The tutor shows source steps for covered
answers and indicates when the material does not cover a question.

![Covered tutor question](images/tutor-covered.png)

![Tutor question not covered by the saved material](images/tutor-not-covered.png)

> **Verification note:** The observed covered-question screenshot showed the
> answer text citing step 2 while the interface also showed “Not covered by your
> material.” Capture the final, consistent result after this discrepancy is
> resolved; do not present the old screenshot as proof of correct coverage.

## Replace material, rebuild, and retry

Replacing a photo or recording marks an existing study set as needing a rebuild.
A successful rebuild replaces the cards and resets their known state. Errors
show a plain message and a retry action.

![Audio result after replacing the recording](images/new-audio-after.png)

![Error message with a retry option](images/error-try-again.png)

![Google Photos selection must be finished before import](images/fallback-finish-picking.png)

![Unsupported photo fallback](images/fallback-not-a-photo.png)

## Required assignment evidence still to attach

The local screenshot set supplies many of the requested examples. Add the
remaining evidence requested by the build guide before treating this page as
final:

- A second team member's result and any remaining feedback-test captures.
- The before/after re-record/rebuild pair.
- Final Chrome/Safari/Edge browser table and keyboard-accessibility results.

For readable screenshots, hide tokens, email addresses, unrelated photos,
question text that identifies a tester, and other private material.

## Processing and deployment evidence

These are the supplied captures of direct Gemini checks and server logs:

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

Add the keyboard-use result from F21, examples of image alt text and
screen-reader-announced status messages, and the final browser table. Record
browser/version, date, pass/fail, and notes for Chrome, Safari, and Edge. Do not
claim cross-browser success until those tests have actually been run.
