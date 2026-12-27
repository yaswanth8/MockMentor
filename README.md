# MockMentor

Interview practice that runs inside Claude. Add your resume and target job, take a voiced mock interview, see what to fix, then learn the topic and teach it back.

Each person signs in with their own Claude account, so there are no API keys, model downloads or servers. AI features count toward that person's own Claude plan.

## What it does

| Section | What you get |
| --- | --- |
| **Profile** | Resume and job description by upload or paste, a skill match between them, and a short readiness brief |
| **Mock interview** | 3, 5 or 8 questions at Basic, Intermediate or Hard, with follow-ups, a note on each answer, and weak topics revisited in later sessions |
| **Feedback** | A score for clarity, depth, accuracy and structure, a stronger version of each answer, your trend, and the next thing to work on |
| **Learn** | A three-minute lesson on any topic, with an example, common mistakes and a three-question check |
| **Teach** | Explain a topic to a listener who asks questions back, then get graded |

## Use it

1. Open the shared MockMentor link and sign in to Claude. Allow the app to use Claude when it asks.
2. Fill in **My profile** and save it.
3. Start a **Mock interview**. The interviewer speaks; answer by typing or voice.
4. Open **Feedback** and follow the **Next** step at the top.

To share it, the owner opens the artifact on claude.ai and clicks **Share**. To install it as a desktop app, open it in the Claude desktop app and press **Install desktop app** at the bottom of the left rail.

### Voice

- People in the owner's Claude organization hear a Claude voice and can press **Speak your answer**, where Claude supports it.
- Everyone else hears their browser's voice and answers with their device's dictation: the keyboard mic on a phone, Windows key + H on Windows, or Fn twice on a Mac.
- If a phone stays silent, press **Hear it again** once.

## Run your own copy

Ask Claude on claude.ai to publish `app/index.html` as an artifact with these capabilities: `db`, `user`, `sample`, `desktop`, `ui` (claims: all), `tts`, `dictation`.

## Source and data

`app/index.html` is the whole app in one file, and a backup of the published artifact.

Data is private to each person. Nobody else, including the owner, can read it through the app. It is kept as a profile document, `sessions` (interviews and reports), `study` (one document per topic: lesson, check, teach-back grades) and `progress` (weak topics).
