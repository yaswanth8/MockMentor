# MockMentor

MockMentor is an interview practice app. A candidate saves their resume, target role and a job description, then practises mock interviews at Basic, Intermediate and Hard levels, gets feedback, and learns or teaches topics back.

It runs as a Claude artifact. Each person signs in with their own Claude account, so there are no API keys or model downloads. Their profile is saved privately to their account, and AI features run on their own Claude plan. From the Claude desktop app it can be installed as a desktop app.

## Status

- Step 1 (done): app shell, profile intake (resume and job description upload or paste), resume vs job skill match, Claude readiness brief.
- Step 2 (done): mock interview engine. Questions are generated from the resume and job description for the chosen type and level, asked one at a time with follow-ups, with short notes on each answer and a saved session history. An animated interviewer avatar reads questions aloud, and answers can be spoken or typed.
- Step 3: feedback and scoring.
- Step 4: Learn and Teach modes.

## Source

`app/index.html` is a backup of the published artifact page. It is a single self-contained HTML file. The artifact declares these capabilities: `db`, `user`, `sample`, `desktop`, `ui`, `tts`, `dictation`.

Per-user data lives in each viewer's private area of the artifact database: the profile document, and interview sessions in its `sessions` subcollection.
