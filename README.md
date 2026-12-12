# BuildPath

**Learn to code by building.**

BuildPath is a learning app with short, interactive courses in Swift, Python, HTML and AI literacy. Practise by completing coding challenges, then finish each course with a practical project or takeaway.

[Try BuildPath Here!](https://learn.perthhomelab.dev) · [MIT License](LICENSE)

<img width="1267" height="500" alt="BuildPath" src="https://github.com/user-attachments/assets/e109a3bb-0faa-4756-945f-46fb4deab738" />

Built with SwiftUI, HTML/CSS/JavaScript, PocketBase and [xtool](https://xtool.sh). PocketBase handles accounts and progress sync; Cloudflare Tunnel provides public access to the hosted app.

* **Logins Powered By:**
  [![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)](https://github.com/cloudflare)
  [![PocketBase](https://img.shields.io/badge/PocketBase-B4005E?style=for-the-badge&logo=pocketbase&logoColor=white)](https://github.com/pocketbase)
* **Developed With:**
  [![Claude](https://img.shields.io/badge/Claude-D97706?style=for-the-badge&logo=claude&logoColor=white)](https://claude.com/product/overview)
  [![GitHub Copilot](https://img.shields.io/badge/GitHub%20Copilot-000000?style=for-the-badge&logo=githubcopilot&logoColor=white)](https://github.com/features/copilot)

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

## Deploy the server

On the server, from the repository root:

```bash
cd server
cp .env.example .env
# Edit .env to configure the AI tutor provider, if desired.
docker compose up -d --build
docker compose exec pocketbase /pb/pocketbase superuser upsert you@example.com 'A-LONG-PASSWORD'
```

Then open `http://<server-ip>:8090`. The admin panel is at `/_/`.

If you expose the admin panel publicly, protect `/_/*` and `/api/collections/_superusers/*` with Cloudflare Access or an equivalent authentication layer. The `progress` collection is created automatically by `server/pb_migrations`.

### Updating the web app

Copy the updated files into `server/pb_public/`. Website file changes do not require rebuilding the Docker container.

Changes to hooks, migrations, `.env`, or `docker-compose.yml` require rebuilding:

```bash
docker compose up -d --build
```

Editing `.env` does not update a running container. Restarting the container is not enough; rebuild or recreate the service after `.env` changes.

## Turn on the AI tutor

The tutor runs on the server, so API keys and private Ollama addresses never reach the apps. Select one backend in `server/.env`:

### Option A: Ollama

```bash
TUTOR_PROVIDER=ollama
OLLAMA_URL=http://<ollama-machine-ip>:11434
OLLAMA_MODEL=qwen2.5-coder:7b
```

Install the model on the machine that hosts Ollama:

```bash
ollama pull qwen2.5-coder:7b
```

If Ollama is on a different machine from the server, set `OLLAMA_HOST=0.0.0.0:11434` and allow port `11434` through that machine's firewall. Keep Ollama off the public internet: only the BuildPath server should be able to reach it. Step-by-step Windows setup is available in [server/OLLAMA-SETUP.md](server/OLLAMA-SETUP.md).

If the Ollama host is asleep or unreachable, the tutor reports that it is resting and the rest of BuildPath continues to work.

### Option B: Claude through the Anthropic API

```bash
ANTHROPIC_API_KEY=...
TUTOR_MODEL=claude-haiku-5-5
```

Get the API key from the Anthropic Console. API usage is billed separately from Claude subscription plans, so set a spend limit in the Console.

After changing `server/.env`, recreate the service:

```bash
docker compose up -d --build
```

Each signed-in user receives `TUTOR_DAILY_LIMIT` tutor questions per day (default 40). The tutor never gives the answer: it asks questions and, after a correct answer, asks the learner to explain the concept back.

Claude can be shown the reference solution to judge understanding. A small local model is not shown it by default; set `TUTOR_SHARE_REFERENCE=true` to change that. The server also replaces replies that contain a known answer, code blocks or no question mark.

## Build the iOS app with xtool

1. Install xtool and its iOS SDK.
2. Create a project:
   ```bash
   xtool new BuildPath
   ```
3. Replace the generated Swift files with `ios/Sources/BuildPath/*.swift`.
4. Set the server address in `Sync.swift` (`SyncManager.baseURL`).
5. Connect an iPhone and run:
   ```bash
   xtool dev
   ```

## Never commit

- `server/.env`
- `server/pb_data/` (the database containing user accounts)
- API keys or passwords
- Private LAN addresses or credentials
