# Odysseus handoff

Last updated: 2026-12-30 by a Cursor docs pass. Check anything that matters before relying on it. No secrets belong in this file.

This is the coordination file for the owner's Odysseus work. Replace stale text here. Do not append a log. A private local handoff file holds the machine-specific details.

## Goal

The owner wants Odysseus to use tools reliably enough to work as a coding agent, and to finish long tasks by turning intentions into completed work, including task delegation.

## Current state

Default branch: `dev`. `origin` is the owner's fork. `upstream` is `odysseus-dev/odysseus`. Push only to `origin`. Public PRs target `dev`.

Some work exists only on a local branch and is not pushed. That local checkout is dirty. Do not commit or discard that dirty work unless the owner asks.

Local-only, not pushed:

- Thinking controls for unrecognized model names (`thinking_unrecognized_models`)
- Research searches run one at a time; a SearXNG JSON timeout skips the immediate HTML retry; DuckDuckGo fallback can return results; search failure and extract failure use different banners
- Manager workflow tools and a longer research budget

`origin/dev` still fires research searches in parallel and has no thinking override.

What works:

- `web_fetch` can be enabled in local settings. `trigger_research` can stay disabled separately.
- With the thinking override on, the owner confirmed the Thinking switch for a model name the built-in checks do not recognize.
- After the local research-search fix, a research job found URLs.

What does not work, or is not proven:

- That later research job saved 0 sources. Several page fetches returned HTTP 403. Browser fallback failed with a local-launch binding error.
- A later research start failed because the local model server was unreachable.
- Earlier signed-in checks: edit-before-ask passed; the memory-full notice failed; finished-edit wording and real stop reason were not observed.
- Fake-tool tests for the daily local model were weaker than a larger sibling model, which was much slower.
- An older related pytest run left some failures unsorted. Native Windows is outside the project's actively tested path.

Uncommitted local work includes search extraction fixes, design-fix messages, and other dirty files. Exact machine paths, process state, and local test-account setup are in the private local handoff.

This public handoff is on `dev`.

## How to run and test

Do not restart apps unless the owner asks, and only when nobody is connected to the app port. Do not stop other local services unless asked.

From the repo root, use the project venv and the documented launchers:

```text
python -m venv venv
venv\Scripts\python.exe -m uvicorn app:app --host 127.0.0.1 --port 7000
```

On Windows, `launch-windows.ps1` is the documented native launcher. Open `http://127.0.0.1:7000`. Search uses the URL in local settings. The model server is a separate local process.

Focused tests, throwaway data dir, live vector store unused:

```text
venv\Scripts\python.exe -B -m pytest tests\test_thinking_override.py tests\test_research_extract_fix.py -q -p no:cacheprovider
```

Those test files exist on the local unpushed branch, not on `origin/dev`. Set `PYTHONUTF8=1` and `ODYSSEUS_DATA_DIR` to a temp folder. Skip the full suite, smoke, and Playwright unless the owner asks.

## Decisions and dead ends

- Do not rename the local model to unlock thinking. The live id is the served file name. A rename can break the endpoint cache, defaults, sessions, and other name checks. The advanced setting is the chosen path.
- Do not push dirty local work to `main`. `main` is the curated release branch and is far behind `dev`.
- The old banner `Couldn't extract` also appeared when search returned nothing. After the local fix, search failure and extract failure use different sentences. `origin/dev` still has the old banner.
- Serialize research searches before raising SearXNG timeouts. Leave search-service, WSL, and extraction settings alone unless the owner asks; propose changes only.
- Provenance-scoped `web_fetch` for the real account was recommended and not built. A local test-account exception is not that general fix.
- Ask / Plan / Auto / YOLO change approval policy. They do not switch thinking. The Thinking switch is one value for the chat.
- Direct model-server measure: thinking off is faster for ordinary chat and tool turns; it made a short puzzle answer wrong. Server default is thinking on unless `enable_thinking` is sent.
- The larger local model is a dead end for daily use on this setup. Model-file moves, smaller server context, and fallback-model changes need the owner's yes. None were done.

## Constraints

- Use plain words and copyable commands.
- Ask before installing or downloading.
- Do not close the owner's apps. Stop only processes you started. Restart Odysseus only when nobody is connected.
- Keep test chats out of real Odysseus data.
- Never print secrets, tokens, passwords, `.env`, search-service keys, or `data/auth.json`.
- Leave dirty local work uncommitted unless asked. Use a separate worktree and a new branch from the fork default branch for new committed work.
- Push only to `origin`. Docs-only changes to this file may land on `dev`. Code changes stay on a branch for the owner's review.
- Do not start a long GPU test, a live research rerun, or any next step below without the owner's go-ahead.

## Open questions waiting on the owner

- May the local model server and search service be started if they are down?
- After those are up, may one live research job be run to see whether sources save now that search can return URLs?
- Should the unpushed thinking and research commits be pushed to the fork?
- Should any dirty search or design-fix work be committed later?
- Should the real account get provenance-scoped `web_fetch`?
- Should the memory-full notice be fixed?
- Is the daily default still the current local model?

## Next steps, in order

Do not start these until the owner says go.

1. Start the local model server and search service if the owner wants chat or research. Confirm both answer.
2. If the owner wants a research check: one short Deep Research job, then read whether URLs were analyzed and whether sources were saved. Watch 403 fetches and the browser-fallback error.
3. If sources still fail after search works: fix page fetch / extract / save, including 403s and browser fallback.
4. If the owner wants real-account research chats to read search hits: provenance-scoped `web_fetch`, keeping SSRF and redirect checks.
5. If the owner wants the design-fix messages proven: signed-in test chats for memory-full, finished-edit wording, and stop reason.
6. Only if the owner asks: push the thinking and research branches to the fork; sort the unexplained Windows test failures; consider smaller model-server context or a faster disk for the model file.

## Key files

- App: `app.py`, `routes/chat_routes.py`, `static/js/chat.js`
- Thinking override (local unpushed branch): `src/thinking_override.py`, `src/llm_core.py`, `src/model_profiles.py`
- Research: `src/deep_research.py`, `src/research_navigator.py`, `static/js/research/panel.js`
- Search: `services/search/providers.py`, `services/search/core.py`, `services/search/content.py`, `services/search/ranking.py`
- Tools: `src/tool_execution.py`, `src/tool_capabilities.py`, `src/outbound_fetch.py`
- Local settings (gitignored): `data/settings.json`
- Launchers: `launch-windows.ps1`
- `CONTRIBUTING.md`, `website/setup.md`

## Last updated

2026-12-30, Cursor docs pass. This public handoff is on `dev`. Machine-specific details live in the private local handoff. Signed-in UI was not reopened in this pass.
