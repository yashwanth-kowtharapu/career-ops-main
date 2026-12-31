# career-ops (Personal Job Search Setup)

This repository is my local Windows working copy of [career-ops](https://github.com/career-ops-hq/career-ops) — an open-source, local-first AI job search tool originally created by [@santifer](https://github.com/santifer) and contributors (MIT License).

It runs on your own machine to help manage the job search workflow without sending your resume to a third-party platform or auto-submitting applications.

## About the App & Local Web UI

Everything works directly against plain files on your computer (`cv.md`, `config/profile.yml`, `data/applications.md`, `data/pipeline.md`, and `reports/`). The tool is designed as **human-in-the-loop**: it evaluates postings, drafts tailored materials, and helps fill forms, while you review and click Submit yourself.

### What it does
- **Job Discovery:** Scans public ATS boards (Greenhouse, Ashby, Lever, Workday, and more) with zero AI tokens and logs open postings in `data/pipeline.md`.
- **Posting Evaluation:** Checks whether a job link is still live, scores fit against your CV (A–H evaluation), flags legitimacy/repost signals and work-auth blockers, and saves a Markdown report in `reports/`.
- **Resume & Cover Letter Generation:** Builds ATS-friendly tailored CVs and cover letters using HTML templates rendered to PDF via Playwright, with fact-checking against your real CV.
- **Application Assistant & Tracker:** Drafts answers for application forms (`apply` mode stops before Submit), tracks statuses in `data/applications.md`, and reminds you about follow-ups.
- **Optional Local Web UI (`web/`):** A local-first browser dashboard served at `http://127.0.0.1:3000` (loopback only, no external account or cloud database). It lets you view your pipeline, explore roles, check role changes, inspect analytics, and manage your CV over the exact same files the CLI uses.
- **Optional Terminal Dashboard (`dashboard/`):** A Go TUI viewer for browsing your pipeline in the terminal.

## Technology Stack

| Layer | Technologies |
| --- | --- |
| **Core Runtime & Scripts** | Node.js (22.19+ / 23.4+, ES Modules `.mjs`), `dotenv`, `js-yaml`, `parse5`, `pdfjs-dist`, `undici` |
| **Browser & PDF Rendering** | Playwright / `playwright-core` (HTML → PDF using Chrome/Chromium), optional Poppler (`pdfinfo`, `pdffonts`, `pdftotext`) for PDF verification |
| **Local Web UI (`web/`)** | Next.js 16, React 19, TypeScript, Tailwind CSS v4, `react-markdown`, `remark-gfm`, `lucide-react`, `pdfjs-dist` |
| **Terminal Dashboard (`dashboard/`)** | Go 1.26, Bubble Tea, Lip Gloss |
| **Storage & Data** | Local Markdown & YAML files (source of truth) + derived SQLite index (`node:sqlite`) |
| **AI Integrations (Bring Your Own)** | Compatible with AI CLIs (Antigravity CLI, Claude Code, Codex, OpenCode, Qwen, Grok, Gemini CLI) and standalone API scripts (`@google/generative-ai`, OpenRouter, any OpenAI-compatible endpoint, or local Ollama) |
| **Containers (Optional)** | Docker & Docker Compose (`Dockerfile`, `docker-compose.yml`) |

## My Windows Setup

```powershell
# 1. Install dependencies (reuses installed Google Chrome instead of downloading Chromium)
$env:PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD = "1"
npm install

# 2. Create local .env from the example file
Copy-Item .env.example .env
# Add CAREER_OPS_BROWSER_AUTODETECT=true (and an API key if using standalone eval scripts)

# 3. Initialize personal template files and check setup
node doctor.mjs --json --init-templates
node doctor.mjs
```

On Windows, extracting a zip can leave symlink stubs under `.claude/`, `.opencode/`, `.qwen/`, `.antigravitycli/`, `.grok/`, and `.kimi/`. Running the `materializeSkillEntrypoints` command shown by `node doctor.mjs` converts them to real files.

## Quick Commands

- `node doctor.mjs` — check environment health
- `npm run verify` — check tracker and pipeline integrity
- `npm run scan` — scan configured job portals (zero AI tokens)
- `npm run ui` — launch the local Web UI at `http://127.0.0.1:3000` (run `npm --prefix web ci` once first)

## Privacy

Personal files stay strictly local and are excluded by `.gitignore`:
`cv.md`, `config/profile.yml`, `portals.yml`, `.env`, `modes/_profile.md`, `modes/_custom.md`, `modes/_brief.md`, `voice-dna.md`, `data/*`, `reports/*`, `output/*`, and `documents/*`.

## Credits & License

All credit for the `career-ops` codebase, prompts, templates, and documentation goes to [@santifer](https://github.com/santifer) and the contributors at [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops). Released under the [MIT License](LICENSE).
