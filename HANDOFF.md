# Odysseus handoff

Last updated: 2026-12-28 by a Cursor docs pass. Check anything that matters before relying on it. No secrets belong in this file.

This is the coordination file for Kenny's Odysseus work. Replace stale text here. Do not append a log. Other AIs cannot read private notes, so the facts they need are written below.

## Goal

Kenny wants Odysseus to use tools reliably enough to work as a coding agent, and to finish long tasks by turning his intentions into completed work, including task delegation.

Daily model: Bonsai 9B on a local llama.cpp server. Machine: Windows 11, RTX 2070 SUPER 8 GB, shared with Wan2GP. Checkout and the Bonsai file live on `H:` (HDD).

## Current state

Fork: `https://github.com/Krayne2084/odysseus`. Default branch: `dev` at `082ce7eb`. `origin` is Kenny's fork. `upstream` is `odysseus-dev/odysseus`. Push only to `origin`.

Live Windows checkout: `H:\_AI\Odysseus\main\odysseus-fresh`, branch `my-tweaks` at `d76f5b79`. That branch is local only, dirty, and not on the fork. Do not commit or discard that dirty work unless Kenny asks.

Committed on local `my-tweaks`, not pushed:

- `fdc75e3f` manager workflow tools and a 30-minute research budget
- `bf864dcf` / merge `849b64c0`: thinking controls for unrecognized model names (`thinking_unrecognized_models`)
- `0e1a2664` / merge `d76f5b79`: research searches run one at a time; a SearXNG JSON timeout skips the immediate HTML retry; DuckDuckGo fallback can return results; search failure and extract failure use different banners

Unpushed worktrees: `H:\_AI\Odysseus\main\odysseus-thinking-override` and `H:\_AI\Odysseus\main\odysseus-research-extract-fix`. `origin/dev` still fires research searches in parallel and has no thinking override.

Working on the Windows machine, from earlier live checks and this pass:

- Odysseus port 7000 returned 200 on 2026-12-28 about 11:20 PM America/Toronto. Listener PID 66124 started 2026-12-26 10:26 PM America/Toronto, after the research-fix merge.
- `web_fetch` is enabled in local `data/settings.json`. `trigger_research` is still disabled. On 2026-12-25 a Grok test chat ran `web_fetch` with no approval card after search, using the local Grok-only allowlist.
- `thinking_unrecognized_models` is true. Kenny confirmed the Bonsai Thinking switch. This docs pass did not reopen a signed-in chat.
- After the research fix, a 2026-12-27 12:01 AM America/Toronto research job found URLs: 3 searches succeeded and 9 URLs were analyzed.

Not working, or not proven:

- That 2026-12-27 job saved 0 sources and 0 raw findings. Several fetches returned HTTP 403. Browser fallback failed: `The configured producer cannot guarantee stable binding to the captured page in local-launch mode.`
- A 2026-12-27 2:28 PM America/Toronto research start failed because port 8083 was unreachable.
- On 2026-12-28 about 11:20 PM America/Toronto, ports 8083 (Bonsai) and 80 (SearXNG / WSL) were down. Ollama 11434, Chroma 8100, Wan2GP 8000, and Odysseus 7000 were listening.
- Dec 25 Grok checks: edit-before-ask passed; memory-full notice failed; finished-edit wording and real stop reason were not observed.
- Bonsai 9B fake-tool tests: 78% native / 81% JSON. 27B was more accurate and much slower.
- An older 212-file Windows pytest run left 39 failures unsorted. Native Windows is outside the project's actively tested path.

Uncommitted on the Windows machine only: search fixes (tables, keep "news", keep dates); four design fixes and tests; Grok-only allowlist (`src/grok_test_allowlist.py`, owner `grok` only; real accounts still get the card; fetch still uses outbound SSRF checks); untracked `start_odysseus_with_bonsai.bat` and `chroma_data/`. During this docs pass the dirty tree also showed `backend/agent/compact_responses.py`, `src/agent_tools/filesystem_tools.py`, `tests/test_edit_file_windows_line_endings.py`, and `tests/test_long_file_read_hint.py`. Who made those extra edits is unverified.

Stashes on `my-tweaks` were left in place. `origin/dev` does not contain this handoff until this docs PR is merged.

## How to run and test

Do not restart apps unless Kenny asks, and only when nobody is connected to port 7000. Do not stop Wan2GP, llama-server, Chroma, or SearXNG unless he asks. Do not run `start_odysseus.bat` while Odysseus or Chroma is already up: it pip-installs every launch and starts Chroma.

Odysseus usually runs from `venv\Scripts\python.exe` (Python 3.14.5) with uvicorn on port 7000. Chroma uses port 8100 and `chroma_data/`. Bonsai 9B is a separate Prism llama-server on 8083, started from `H:\_AI\Greybox-Control-Video-Generator\lab\llama_prism\start-server_Ternary-Bonsai-2-9B.bat` (`-ngl 99 -c 16384`). Untracked `start_odysseus_with_bonsai.bat` starts that server only if 8083 is down, then calls `start_odysseus.bat`. SearXNG is expected at `http://localhost/searxng` through WSL distro `OpenClawGateway`. Settings `search_url` is that URL.

Open `http://127.0.0.1:7000`. Default and research model: `models\Ternary-Bonsai-2-9B-PTQ1_0.gguf`.

Focused tests on the Windows `my-tweaks` checkout (those three test files are not on `origin/dev`), throwaway data dir, live Chroma unused:

```text
venv\Scripts\python.exe -B -m pytest tests\test_thinking_override.py tests\test_research_extract_fix.py tests\test_grok_test_allowlist.py -q -p no:cacheprovider
```

Set `PYTHONUTF8=1` and `ODYSSEUS_DATA_DIR` to a temp folder. Skip the full suite, smoke, and Playwright unless Kenny asks. `node_modules` was missing in earlier checks.

## Decisions and dead ends

- Do not rename the Bonsai model to unlock thinking. The live id is the GGUF path. A rename can break the endpoint cache, defaults, sessions, and other name checks. The advanced setting is the chosen path.
- Do not push dirty `my-tweaks` to `main`. `main` is the curated release branch and is far behind `dev`. Public PRs target `dev`.
- The old banner `Couldn't extract` also appeared when search returned nothing. After the local fix, search failure and extract failure use different sentences. `origin/dev` still has the old banner.
- Serialize research searches before raising SearXNG timeouts (still 15s JSON / 10s HTML). Leave SearXNG, WSL, nginx, OpenClawGateway, and extraction settings alone unless Kenny asks; propose changes only.
- Provenance-scoped `web_fetch` for the real account was recommended and not built. The Grok allowlist is a test exception. Do not turn it on for Kenny's real account.
- Ask / Plan / Auto / YOLO change approval policy. They do not switch thinking. The Thinking switch is one value for the chat.
- Direct 8083 measure: thinking off is faster for ordinary chat and tool turns; it made a bat-and-ball answer wrong. Server default is thinking on unless `enable_thinking` is sent.
- 27B Bonsai on this card is a dead end for daily use (~1.6 tok/s). NVMe model copy, smaller llama-server context, and fallback-model changes need Kenny's yes. None were done.
- `D:\AI\odysseus-handoff\HANDOFF.md` is stale (HEAD `b0a0f3c2`, older uncommitted-only picture). Later work re-enabled `web_fetch`, added the Grok allowlist locally, merged thinking override and the research search fix into `my-tweaks`, and Kenny confirmed the Thinking switch.

## Kenny's constraints

- New to programming: plain words, copyable PowerShell.
- Ask before installing or downloading. C: has been nearly full; put new files on D: unless he says otherwise. Current free space was not rechecked (unverified).
- Do not close his apps. Stop only processes you started. Restart Odysseus only when nobody is connected on port 7000.
- Keep test chats out of his real Odysseus data. Use the Grok test account for live checks.
- Never print secrets, tokens, passwords, `.env`, SearXNG `secret_key`, or `data/auth.json`.
- Leave dirty `my-tweaks` uncommitted unless he asks. Use a separate worktree and a new branch from the fork default branch for new committed work.
- Push only to `origin` on `Krayne2084/odysseus`. Leave PRs unmerged unless he asks to merge.
- Do not start a long GPU test, a live research rerun, or any next step below without his go-ahead.
- Leave `H:\Unity\Monster Tamer` alone. Wan2GP stays in the picture.

## Open questions waiting on Kenny

- May Bonsai on 8083 and SearXNG on port 80 be started again? Both were down on 2026-12-28 evening.
- After those are up, may one live research job be run to see whether sources save now that search can return URLs?
- Should the unpushed thinking and research commits be pushed to the fork?
- Should any dirty search, design-fix, or Grok-allowlist work be committed later?
- Should the real account get provenance-scoped `web_fetch`?
- Should the memory-full notice be fixed?
- Is the daily default still Bonsai 9B, with Wan2GP left running?

## Next steps, in order

Do not start these until Kenny says go.

1. Start Bonsai 9B on 8083 and SearXNG if he wants chat or research. Confirm `GET http://127.0.0.1:8083/v1/models` and `http://localhost/searxng`.
2. If he wants a research check: one short Deep Research job, then read whether URLs were analyzed and whether sources were saved. Watch 403 fetches and the browser-fallback error.
3. If sources still fail after search works: fix page fetch / extract / save, including 403s and browser fallback.
4. If he wants real-account research chats to read search hits: provenance-scoped `web_fetch`, keeping SSRF and redirect checks.
5. If he wants the design-fix messages proven: signed-in Grok chats for memory-full, finished-edit wording, and stop reason.
6. Only if he asks: push the thinking and research branches to the fork; sort the 39 unexplained Windows test failures; consider smaller llama-server context or an NVMe model copy.

## Key files

- Live checkout: `H:\_AI\Odysseus\main\odysseus-fresh`
- App: `app.py`, `routes/chat_routes.py`, `static/js/chat.js`
- Thinking override (local `my-tweaks` only): `src/thinking_override.py`, `src/llm_core.py`, `src/model_profiles.py`
- Research: `src/deep_research.py`, `src/research_navigator.py`, `static/js/research/panel.js`
- Search: `services/search/providers.py`, `core.py`, `content.py`, `ranking.py`
- Tools: `src/tool_execution.py`, `src/tool_capabilities.py`, `src/outbound_fetch.py`
- Grok allowlist (uncommitted): `src/grok_test_allowlist.py`
- Local settings (gitignored): `data/settings.json`
- Launchers: `launch-windows.ps1`, local `start_odysseus.bat`, untracked `start_odysseus_with_bonsai.bat`
- `CONTRIBUTING.md`, `website/setup.md`

## Last updated

2026-12-28, Cursor docs pass. Verified against git, local settings keys, saved research JSON metadata, research lines in `data/logs/app.log`, and listening ports. Signed-in UI was not reopened. Extra dirty files that appeared during this pass are listed as unverified origin.
