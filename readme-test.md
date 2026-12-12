# BuildPath

**Learn to code by building.**

BuildPath is a learning app with short, interactive courses in Swift, Python, HTML and AI literacy. Practise by completing coding challenges, then finish each course with a practical project or takeaway.

[Try BuildPath Here!](https://learn.perthhomelab.dev) · [MIT License](LICENSE)

<img width="1267" height="500" alt="BuildPath" src="https://github.com/user-attachments/assets/e109a3bb-0faa-4756-945f-46fb4deab738" />

Built with SwiftUI, HTML/CSS/JavaScript, PocketBase and [xtool](https://xtool.sh). PocketBase handles accounts and progress sync; Cloudflare Tunnel provides public access to the hosted app.

## Learn by building

BuildPath includes **7 courses and 70 lessons**:

- **Swift Foundations** — build a tip calculator.
- **Swift Project: Habit Counter** — create a tappable SwiftUI screen.
- **Python Foundations** — build a tip calculator.
- **Python Project: Quiz Game** — make a terminal quiz you can run with Python.
- **HTML Foundations** — create a personal web page.
- **HTML Project: Link-in-bio Page** — build a Linktree-style page.
- **Understanding AI** — learn about machine learning, generative AI, training data, hallucinations, bias, privacy and responsible use; finish with a responsible-AI plan.

Lessons use gap-fills, code ordering, bug fixes and short writing exercises. The AI tutor asks questions to help learners reason through a problem; it does not give the answer. Study, available on the website, lets signed-in learners discuss a topic or be quizzed on their own text or code file. Uploaded files are sent with questions but are not stored; PDF and Word files are not supported.

BuildPath includes an iOS app and a web app that can be added to the home screen as a PWA on iOS or Android. There is no native Android app.

## Repository layout

| Path | Contents |
|---|---|
| `ios/` | SwiftUI app sources. Course data is embedded in Swift files. |
| `server/pb_public/` | Web app, PWA assets and `courses.json`. |
| `server/pb_hooks/` | PocketBase routes for the lesson tutor and Study. |
| `server/pb_migrations/` | PocketBase collection migrations. |
| `tests/` | Regression tests and Swift syntax check. |

Course and step IDs must match between `courses.json` and the iOS course data so progress syncs correctly.

## Run the server

From the repository root:

```bash
cd server
cp .env.example .env
# Edit .env to configure an AI tutor provider, if desired.
docker compose up -d --build
