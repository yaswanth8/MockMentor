# MockMentor

MockMentor is an interview practice app. A candidate saves their resume, target role and a job description, then practises mock interviews at Basic, Intermediate and Hard levels, gets feedback, and learns or teaches topics back.

It runs as a Claude artifact. Each person signs in with their own Claude account, so there are no API keys or model downloads. Their profile is saved privately to their account, and AI features run on their own Claude plan. From the Claude desktop app it can be installed as a desktop app.

## Setup

MockMentor runs inside Claude, so there is nothing to install on a server and no API keys.

### For the person who owns the app

1. Open the MockMentor artifact on claude.ai (link: `<your MockMentor artifact link>`).
2. Click **Share** and choose who can open it: named people, your organization, or anyone with the link.
3. Send the link to the people who will practise.

### For each person practising

1. Open the shared link and sign in with your own Claude account.
2. Allow the app to use Claude when it asks. Questions, follow-ups and notes run on your own Claude plan and count toward your usage limits.
3. Go to **My profile**: add your target role, upload or paste your resume, paste the job description, pick interview types and a level, then **Save profile**.
4. Go to **Mock interview**, choose type, level and number of questions, and press **Start interview**.
5. To answer by voice, press **Speak your answer** and allow the microphone when asked. Press **Voice on/off** to mute the interviewer.

Your profile and sessions are saved privately to your own account. Nobody else, including the app's owner, can read them.

### Install as a desktop app (optional)

In the Claude desktop app (Mac, Windows or Linux), open MockMentor and press **Install desktop app** at the bottom of the left rail. It then opens in its own window with its own icon.

### Voice support

- Spoken questions and dictated answers use Claude's built-in voice features. They work in Chrome, Edge and the Claude desktop app's main window, not in Safari, Firefox or the Claude mobile apps.
- They are only offered to people in the app owner's Claude organization. Anyone else sees the same interview without voice and types their answers.
- Typing always works.

### Run your own copy

1. Ask Claude on claude.ai to publish `app/index.html` from this repo as an artifact.
2. Ask it to declare these capabilities: `db`, `user`, `sample`, `desktop`, `ui` (claims: all), `tts`, `dictation`.
3. Share it as above.

## Status

- Step 1 (done): app shell, profile intake (resume and job description upload or paste), resume vs job skill match, Claude readiness brief.
- Step 2 (done): mock interview engine. Questions are generated from the resume and job description for the chosen type and level, asked one at a time with follow-ups, with short notes on each answer and a saved session history. An animated interviewer avatar reads questions aloud, and answers can be spoken or typed.
- Step 3: feedback and scoring.
- Step 4: Learn and Teach modes.

## Source

`app/index.html` is a backup of the published artifact page. It is a single self-contained HTML file. The artifact declares these capabilities: `db`, `user`, `sample`, `desktop`, `ui`, `tts`, `dictation`.

Per-user data lives in each viewer's private area of the artifact database: the profile document, and interview sessions in its `sessions` subcollection.
