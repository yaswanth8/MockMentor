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
5. Answer by voice or typing (see [Voice support](#voice-support)). Press **Voice on/off** to mute the interviewer.
6. Go to **Learn**, pick a weak topic (or type one), choose a level and press **Build lesson**. Answer the quick check at the end.
7. Go to **Teach**, pick a topic and who you are explaining it to, then explain it by voice or typing. The listener asks follow-up questions, then Claude grades your explanation.

Your profile and sessions are saved privately to your own account. Nobody else, including the app's owner, can read them.

### Install as a desktop app (optional)

In the Claude desktop app (Mac, Windows or Linux), open MockMentor and press **Install desktop app** at the bottom of the left rail. It then opens in its own window with its own icon.

### Voice support

- People in the app owner's Claude organization hear questions in a Claude voice and can dictate answers with **Speak your answer**, where Claude supports it.
- Everyone else hears questions in their browser's own voice, and answers out loud with their device's dictation: the keyboard mic on a phone, Windows key + H on Windows, or Fn twice on a Mac.
- If a phone stays silent, press **Hear it again** once. Some browsers only start speech after a tap.
- Typing always works.

### Run your own copy

1. Ask Claude on claude.ai to publish `app/index.html` from this repo as an artifact.
2. Ask it to declare these capabilities: `db`, `user`, `sample`, `desktop`, `ui` (claims: all), `tts`, `dictation`.
3. Share it as above.

## What it does

- **Profile**: resume and job description by upload or paste, a skill match between the two, and a readiness brief from Claude.
- **Mock interview**: questions built from the resume and job, asked one at a time by a large on-screen interviewer, with follow-ups, short notes on each answer and a saved history.
- **Feedback**: each finished session is scored on clarity, depth, accuracy and structure, with a stronger answer for every question. A dashboard tracks scores over time and recurring weak topics.
- **Learn**: a short lesson on any topic at the chosen level, with a worked example, common mistakes and a three-question check. Lessons can be read aloud.
- **Teach**: explain a topic to a listener who asks questions back, then get graded on accuracy, clarity, coverage and examples.

## Source

`app/index.html` is a backup of the published artifact page. It is a single self-contained HTML file. The artifact declares these capabilities: `db`, `user`, `sample`, `desktop`, `ui`, `tts`, `dictation`.

Per-user data lives in each viewer's private area of the artifact database: the profile document, interview sessions (with their score reports) in its `sessions` subcollection, a `progress` document holding the recurring weak topics, and a `study` subcollection with one document per topic holding its lesson, quick-check result and teach-back sessions with grades.
