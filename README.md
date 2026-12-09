# Growth Factory — GitHub-ready prototype

## Publish with GitHub Pages (no build required)
1. Create a GitHub repository, for example `growth-factory`.
2. Upload the **contents** of this project directory to the repository root, including `docs/` and `src/`.
3. Open repository **Settings → Pages**. Under Build and deployment, choose **Deploy from a branch**.
4. Select branch `main` (or your default branch) and folder `/docs`, then Save.
5. Open the Pages URL displayed in Settings and share it. For a normal project site it is `https://YOUR-USERNAME.github.io/growth-factory/`.

The published `docs/index.html` is the self-contained tested offline React prototype. It needs no npm installation, server, API key or external dependency at runtime. It uses fallback controls instead of Astryx. The Astryx-connected source remains in `src/` and is not the version published by this setup. After modifying source, rebuild/regenerate the standalone demo before replacing `docs/index.html`; the Pages copy does not automatically track source edits.

**Demo only:** All AI, outreach and meeting operations are simulated. Do not enter confidential information; workspace data may be kept in local browser storage. No real authentication or production tenant isolation is provided.

---

# Growth Factory V2 — conversational customer journey

## Run
- Open `offline.html` in a modern browser (standalone React 16 with fallback controls, no installation). If local file navigation is blocked, serve the folder using `python3 -m http.server 8000` and open `http://localhost:8000/offline.html`.
- `npm install && npm run dev` starts the React 19 / Astryx source. `astryx-cdn.html` is the connected CDN variant. Astryx dependencies and runtime remain unverified due to restricted network access; offline uses custom CSS and fallback controls.
- `npm test` runs seven domain tests.

## Customer flow
1. Select Ann / EV1 or Ahsan / 6sense HQ. A new workspace opens the guided onboarding, not the dashboard. Answer 14 questions; use fictional example answers to speed up testing. Answers update a visible profile and persist locally when storage is available.
2. Market research simulation starts automatically. Animated milestones run every 2.6 seconds. Pause, resume, or advance manually.
3. Review suggested ICPs, edit target segments through a conversational prompt, and confirm strategy. The proposed ICP uses supplied answers; there is no real market research.
4. Watch synthetic contact counts fall from 12,840 to 8,240 to 6,420 to 5,180 to 5,000. These counts are fixed illustrative aggregates, not 5,000 actual contact records.
5. Launch simulated outreach and enter the dashboard. Individual sample prospects move through research, delivery, reply, qualification and booking. Use AI Business Partner for ongoing requests. Meeting feedback and the operator console are retained from V1.
6. Switch accounts to verify workspace independence. Reset demo data to replay the journey.

## Modules
`src/journey.js`: onboarding questions, phase state machine, research milestone events, profile, strategy review and customer experience. `src/engine.js`: original prospect pipeline and controls. `src/ui.js`: app shell, original customer/operator screens, shared orchestration. `src/style.css`: responsive layout and animation. `src/main.js`: Astryx imports/theme, React 19 rendering. `tests`: engine and onboarding state tests.

## Verification and limits
Seven domain tests pass. Chromium browser smoke test through injected HTML (normal navigation was blocked by environment policy) passed the full onboarding, strategy revision, pause/resume, filtering, launch, account switching and mobile width checks, with no uncaught errors. Browser storage was mocked in this smoke test; actual persistence across reloads not independently verified. No real AI, prospect research, contact verification, email sending, LinkedIn messaging, or calendar booking. All EV1 examples are unverified, fictional assumptions; fixed prompts and deterministic simulation are not an adaptive LLM. Account switching is demonstrative, not authenticated. The bulk research pool and individual pipeline are separate simulations. Do not enter sensitive real data.
