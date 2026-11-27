# Application Demonstration

# Part A — Complete application walkthrough

## 1. Application overview

StudyBoard turns a whiteboard photograph and a spoken explanation into study
material. A student creates a session, adds a board photo, records an
explanation, generates notes and flashcards, and asks a tutor questions grounded
in that session's saved material.

This walkthrough uses a Canny edge-detection board with five steps. The
screenshots show real demonstration and compatibility-test sessions; generated
wording and card counts may vary between builds.

## 2. Authentication and dashboard

1. Open **Sign in** and use an existing email/password account or **Continue
   with Google**. Google sign-in opens a separate authentication window.
2. On the dashboard, enter a **Title** and **Course**, then select **New study
   session**. The new session opens with **Material**, **Notes**, and **Study**
   tabs. The dashboard can be used to reopen a saved session.

![Sign-in page with Google and email options](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/application-demo/01-sign-in.png)

*The sign-in page, with no credentials entered.*

![Session title, course and creation button](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/application-demo/02-session-form.png)

*Creating the demonstration session.*

## 3. Import study material

The board below is the source image used in the demonstration. Its second step
reads **σ = 1.4**; the recording will provide a different value as a spoken
correction.

![Canny edge-detection demonstration board](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/application-demo/00-canny-board-material.png)

*The original five-step board.*

### Upload from a device

1. In **Material**, select **Upload a photo** and choose the board image.
2. Wait for processing. The preview shows the board and the recognized steps.

![Device-uploaded Canny board and five recognized steps](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/application-demo/04-board-preview.png)

*The processed device upload, including the original value in step 2.*

### Import from Google Photos

For a Google sign-in, expand **Or import from Google Photos**, select **Choose a
photo in Google Photos**, and authorize Photos access when prompted. Open the
Picker, choose the image, return to StudyBoard, and select **Import my picked
photo**. Wait for the processed board preview.

The Edge and Safari compatibility reports record successful Google Photos
imports. No screenshot of the Picker is included; the image above documents a
**device upload**. During
the earlier Chrome pass, Google Photos authorization was blocked for the test
account; its cancellation and retry behavior is described below.

## 4. Record a spoken explanation

1. Select **Start recording** and allow microphone access. The recorder shows an
   elapsed timer and is configured to stop after three minutes.
2. Explain the board aloud. For this example, say: “Sigma should be 2, not 1.4
   as written on the board.”
3. Select **Stop recording**. Play the take back if desired, or choose
   **Re-record** to make a replacement. Select **Use this recording** to process
   and save it.
4. The saved material displays a transcript and spoken points such as
   **Explanation** and **Correction**; emphasis can also be tagged when present.

![Recorder while capturing an explanation](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/application-demo/05-recording.png)

*The active recording indicator and timer.*

![Completed recording with playback and re-record controls](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/application-demo/05b-recording-playback.png)

*The completed take before it is submitted. Audible playback was separately
confirmed in the Edge and Safari tests.*

![Saved transcript and tagged spoken points](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/application-demo/06-transcript.png)

*The processed explanation, including a correction point.*

## 5. Generate notes and flashcards

When the board and recording are ready, select **Make notes and flashcards**.
The interface shows build progress and opens the generated **Notes** view when
the build succeeds. The **Study** tab contains the resulting flashcards and tutor.

![The enabled Make notes and flashcards button](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/application-demo/07-build-ready.png)

*Both sources are ready for generation.*

## 6. Demonstrate the spoken correction

The Notes view combines the recognized board text and the explanation by step.
Its table has **On the board**, **What you said**, and **Correction** columns.

In step 2, the board text remains **σ = 1.4**, while the shaded correction says
sigma should be **2**. Keeping both values visible shows the written source and
the later spoken correction together.

![Generated notes retaining sigma 1.4 alongside the correction to 2](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/application-demo/08-notes-correction.png)

*The original board value and separate spoken correction in step 2.*

## 7. Review flashcards

Open **Study**. Select a card to flip between its question and answer; the card
also identifies its source step. Use **Previous** and **Next card** to navigate,
mark a card **Got it** or **Still learning**, and select **Only cards I don't
know yet** to focus on unknown cards.

![Generated flashcard with review controls and unknown-only filter](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/application-demo/09-flashcards.png)

*A question card with navigation, review marks, and the filter.*

## 8. Study tutor

In **Ask your notes**, enter a question and submit it. The following examples
show a question covered by the board and one outside the saved material.

### Covered question

Ask **“What correction was made to sigma?”** In the later Edge test, the tutor
answered that sigma was corrected from **1.4 to 2** and displayed **Steps
used: 2**.

![Edge tutor answer identifying the sigma correction and citing step 2](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/edge-compatibility/07-tutor-covered.png)

*The covered question and its source step, observed in Edge.*

### Uncovered question

Ask **“What is the capital of France?”** The tutor identifies that the saved
Canny material does not cover the question.

![Tutor response marking the France question as not covered](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/application-demo/11-tutor-uncovered.png)

*The unrelated question is marked as not covered by the material.*

An earlier Chrome observation produced a correct sigma answer but also displayed
the **Not covered by your material** label. Later Edge and Safari tests showed
the covered question with step 2 and without that inconsistent label. Those
later results do not establish a Chrome retest; the earlier observation remains
in the Chrome report.

## 9. Replace material, re-record and rebuild

1. From **Notes**, select **Replace photo** and upload or import a board in the
   same session. Alternatively, choose **Re-record**, capture a new explanation,
   and select **Use this recording**.
2. After changed material is saved, StudyBoard indicates that existing notes and
   cards need a rebuild. Select **Rebuild** on Notes.
3. Review the regenerated notes and cards. The Chrome and Edge tests observed
   that rebuilt cards started with no cards marked known.

![Rebuild-required notice after a replacement recording was saved](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/application-demo/12-rebuild-needed.png)

*The notice appears after the replacement recording is saved.*

![Rebuilt flashcards with zero cards marked known](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/application-demo/12b-rebuilt-cards.png)

*The rebuilt deck's review state. The device-photo replacement test re-uploaded
the same board; it did not compare different board content.*

## 10. Error and retry

In the Edge test, blocking microphone permission produced a clear message and a
**Try again** control. After permission was restored and the page reloaded, a
fresh recording started. The test did not exercise that original retry button
after the reload.

![Microphone access blocked message and retry control in Edge](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/edge-compatibility/12-microphone-blocked.png)

*The microphone permission error, with instructions to allow access.*

A separate Google Photos cancellation check displayed a window-closed message.
In Edge, **Try again** reopened authorization, and a later user-performed retry
successfully imported the photo. The Chrome attempt remained blocked for its
test account.

![Google Photos window-closed message and Try again control](https://raw.githubusercontent.com/dishd123/StudyBoard/main/docs/images/application-demo/13-error-retry.png)

*The window-closed message observed during the Chrome pass.*

## 11. Demonstration results and evidence

The recorded workflow shows a student moving from a photographed board and
spoken explanation to generated notes, flashcards, and grounded tutor responses.
It also demonstrates a separate spoken correction, replacement and rebuild, and
representative error and recovery behavior.

Browser observations are documented in the
[Chrome compatibility report](https://github.com/dishd123/StudyBoard/blob/main/docs/chrome-compatibility.md),
[Edge compatibility report](https://github.com/dishd123/StudyBoard/blob/main/docs/edge-compatibility.md),
and [Safari compatibility report](https://github.com/dishd123/StudyBoard/blob/main/docs/safari-compatibility.md).
The Chrome report retains the covered-tutor inconsistency and its blocked
Photos import; the later Edge and Safari reports record their own successful
checks. The Safari report also notes that its exact recording MIME type was not
observed. The reports distinguish screenshots from tester-confirmed actions,
including Google Photos import and audible playback.

# Part B — Processing and deployment evidence

The original project evidence identifies Google Photos, accessed through the
Google Photos Picker API, as the project's approved SocialNetwork X source.
Device upload is also available and was described in the original evidence as
the main path for friends and family. Following instructor feedback on November 4,
Gemini reads handwriting directly; Cloud Vision is not used. The application
stores a bounded preview and recognized steps, while Gemini reads the larger
processing copy. The build validates the material, runs the notes agent and
then the cards agent, and saves the result.

The following original captures document processing checks, logs, agent checks
and deployment. They are retained as project evidence; they are not screenshots
of every step in the Canny walkthrough above.

## Original processing and deployment captures

These are the supplied captures of direct Gemini checks and server logs:

![Gemini photo check with clear writing](https://raw.githubusercontent.com/wiki/dishd123/StudyBoard/images/gemini-photo-clear.png)

![Gemini photo check with messy writing](https://raw.githubusercontent.com/wiki/dishd123/StudyBoard/images/gemini-photo-messy.png)

![Gemini photo check with no writing](https://raw.githubusercontent.com/wiki/dishd123/StudyBoard/images/gemini-photo-no-writing.png)

![Gemini audio check](https://raw.githubusercontent.com/wiki/dishd123/StudyBoard/images/gemini-audio.png)

![Gemini server log](https://raw.githubusercontent.com/wiki/dishd123/StudyBoard/images/logs-gemini.png)

![ADK server log](https://raw.githubusercontent.com/wiki/dishd123/StudyBoard/images/logs-adk.png)

![Photos and Firestore server log](https://raw.githubusercontent.com/wiki/dishd123/StudyBoard/images/logs-photos-firestore.png)

![Frontend diagnostics log](https://raw.githubusercontent.com/wiki/dishd123/StudyBoard/images/logs-frontend.png)

The supplied ADK and deployment captures are:

![ADK agent test](https://raw.githubusercontent.com/wiki/dishd123/StudyBoard/images/agents-test-1.png)

![ADK agent check](https://raw.githubusercontent.com/wiki/dishd123/StudyBoard/images/agent-check.png)

![Cloud Run service](https://raw.githubusercontent.com/wiki/dishd123/StudyBoard/images/cloudrun-service.png)

![Cloud Run secrets configuration](https://raw.githubusercontent.com/wiki/dishd123/StudyBoard/images/cloudrun-secrets.png)


# Part C — Additional behavior and observations

## Original demonstration captures

These distinct captures from the original team-contributed page provide
additional examples of the application and its error paths. They are separate
from the Canny walkthrough above. In the original Chrome observation described
above, a covered sigma answer was also labeled not covered; the later Edge and
Safari observations did not reproduce that label. The older observation should
not be treated as proof of a successful covered response.

<details>
<summary>View original demonstration captures</summary>

![Account creation with a dummy email account](https://raw.githubusercontent.com/wiki/dishd123/StudyBoard/images/email-account.png)

![Upload a photo from a device](https://raw.githubusercontent.com/wiki/dishd123/StudyBoard/images/photo-upload.png)

![Import a photo from Google Photos](https://raw.githubusercontent.com/wiki/dishd123/StudyBoard/images/photo-import.png)

![Before adding the new photo](https://raw.githubusercontent.com/wiki/dishd123/StudyBoard/images/new-photo-before.png)

![After adding the new photo](https://raw.githubusercontent.com/wiki/dishd123/StudyBoard/images/new-photo-after.png)

![Recording](https://raw.githubusercontent.com/wiki/dishd123/StudyBoard/images/recording.png)

![Saved recording result](https://raw.githubusercontent.com/wiki/dishd123/StudyBoard/images/recording-result.png)

![Notes result from the live application](https://raw.githubusercontent.com/wiki/dishd123/StudyBoard/images/notes-tab.png)

![Sigma correction example](https://raw.githubusercontent.com/wiki/dishd123/StudyBoard/images/sigma-notes.png)

![Original covered tutor example from another session](https://raw.githubusercontent.com/wiki/dishd123/StudyBoard/images/tutor-covered.png)

![Tutor question not covered by the saved material](https://raw.githubusercontent.com/wiki/dishd123/StudyBoard/images/tutor-not-covered.png)

![Audio result after replacing the recording](https://raw.githubusercontent.com/wiki/dishd123/StudyBoard/images/new-audio-after.png)

![Error message with a retry option](https://raw.githubusercontent.com/wiki/dishd123/StudyBoard/images/error-try-again.png)

![Google Photos selection must be finished before import](https://raw.githubusercontent.com/wiki/dishd123/StudyBoard/images/fallback-finish-picking.png)

![Unsupported photo fallback](https://raw.githubusercontent.com/wiki/dishd123/StudyBoard/images/fallback-not-a-photo.png)

</details>

### Original evidence checklist

The original page called for a second team member's result and any remaining
feedback-test captures, a before/after re-record/rebuild pair, and a final
Chrome/Safari/Edge browser table with keyboard-accessibility results. The
browser-specific reports linked above now record their respective observations;
they should not be read as a full accessibility or security audit. The original
guidance also called for hiding tokens, email addresses, unrelated photos, and
tester-identifying question text in readable screenshots.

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

## Original accessibility and browser evidence

![Lighthouse evidence](https://raw.githubusercontent.com/wiki/dishd123/StudyBoard/images/lighthouse.png)

The original page called for the F21 keyboard-use result, examples of image alt
text and screen-reader-announced status messages, and a browser results table.
The linked compatibility reports above record the later browser versions,
dates, results, and limitations; they do not imply every earlier issue was
retested in every browser.
