# AI Interpreter Workbench

A browser app that runs two live interpretation architectures side by side and records per-stage latency: OpenAI Realtime voice-to-voice, and a streaming STT, translation, and TTS cascade with a per-provider circuit breaker. Seeded eval scores live in `golden-data/baselines.json`.

With no API keys the server still boots. Cascade sessions run on deterministic mock providers, which is what the unit tests and the Playwright suite use. Realtime mode requires `OPENAI_API_KEY`. Until that key is set, the Realtime control in the UI stays disabled.

![Mock cascade session: language pairs, live transcripts, and per-stage latency](./docs/cascade-mock-demo.gif)

38 second Playwright capture of that mock path. Chromium supplies a synthetic microphone and no API keys are set, so Realtime stays disabled. The clip changes the language pair, starts a session, shows the mock transcript and the latency dashboard, switches the pair again, then stops.

**Demo:** The Elastic Beanstalk environment described in [DEPLOY.md](./DEPLOY.md) is offline. On 7 December 2026 its public URL returned HTTP 500. Use the local setup below.

Built for the Boostlingo assignment in [`docs/assignment.pdf`](./docs/assignment.pdf).

---

## The problem

Interpretation products have to choose between an end-to-end realtime voice model (one vendor, less control) and a cascade of speech, translation, and speech-synthesis services (more control and provider choice, more moving parts). The assignment asks for both architectures on one workload, with latency, quality, cost, and failure behavior measured in the same place. See the brief for the product context.

## What it does

- **Realtime mode.** OpenAI Realtime API. The default model is `gpt-realtime` (`OPENAI_REALTIME_MODEL`). The backend opens the provider WebSocket and forwards a normalised event stream to the browser.
- **Cascade mode.** Streaming STT, then `SentenceBoundaryDetector`, then translation, then TTS. STT is OpenAI (`gpt-4o-transcribe`) or Deepgram (`nova-2`). Translation is Claude (`claude-haiku-4-5`) or OpenAI (`gpt-4o-mini`, the class default, not an env var). TTS is OpenAI (`tts-1` by default).
- **Provider selection.** `STT_PROVIDER`, `TRANSLATION_PROVIDER`, and `TTS_PROVIDER` name the preferred provider. `packages/backend/src/config/providers.ts` then adds the other providers that have keys, in a fixed order: STT `openai` then `deepgram`, translation `claude` then `openai`. The mock is always last. A missing key drops that provider from the chain. The server still boots, and a cascade session still starts on the mock. `STT_PROVIDER=mock` or `TRANSLATION_PROVIDER=mock` does not drop a provider that still has a key. `TTS_PROVIDER=mock` does skip OpenAI TTS.
- **Session UI.** Language pair, mode toggle (including a restart when a session is already live), source and target transcripts, a latency dashboard, an audio level meter, and an Export JSON button. `GET /api/sessions/:id` returns the stored session log.

## Architecture

```mermaid
flowchart LR
  MIC["Browser mic"] --> FE["Frontend SPA"]
  FE <-->|"/ws/realtime"| RT["Realtime session proxy"]
  RT <--> OAI["OpenAI Realtime API"]
  FE <-->|"/ws/cascade"| CP["Cascade pipeline"]
  CP --> STT["STT provider"]
  STT --> SBD["Sentence boundary detector"]
  SBD --> TR["Translation provider"]
  TR --> TTS["TTS provider"]
  TTS --> FE
  CP --> LAT["Latency events"]
  CB["Circuit breaker"] -.-> STT
  CB -.-> TR
  CB -.-> TTS
  EVAL["Eval package"] -.-> TR
```

Both WebSocket routes speak the same client and server messages (`packages/types/src/protocol.ts`). Audio on the wire is base64 PCM-16 at 16 kHz, in 100 ms frames, captured by an AudioWorklet (`packages/frontend/src/lib/audioWorklet.ts`, `packages/types/src/audio.ts`).

Cascade latency stages, from `packages/types/src/events.ts`: `stt_first_word`, `stt_final`, `translation_first_token`, `translation_final`, `tts_first_chunk`, and `e2e`. Realtime emits `e2e` only. The dashboard shows rolling P50 and P95 over the last 10 samples per stage (`packages/frontend/src/components/LatencyDashboard.tsx`).

Turns in the cascade are serialised with `p-queue` at concurrency 1 (`packages/backend/src/cascade/CascadePipeline.ts`). Design notes for the provider interfaces, the event bus, normalised realtime frames, the sentence detector, AudioWorklet, and backend circuit breakers are in [ARCHITECTURE.md](./ARCHITECTURE.md).

## Guardrails, evals, and operations

| Concern | How it is handled | Where |
| --- | --- | --- |
| Fallback | One breaker per provider id, in process memory. States are `closed`, `open`, and `half_open`. Defaults: 5 failures inside 60 seconds open the breaker for 30 seconds, then one probe. An open breaker is skipped. Translation and TTS try the next provider only when the failed call has not yielded a chunk yet. STT picks the first breaker that allows a request, because the audio stream can only be consumed once. | `packages/backend/src/lib/circuitBreaker.ts`, `packages/backend/src/providers/resilient.ts` |
| Manual breaker control | `POST /api/admin/circuit-breaker/:provider/open` and `.../close` when `ADMIN_ENDPOINTS_ENABLED` is true (the default). | `packages/backend/src/routes/http.ts` |
| HTTP rate limit | `@fastify/rate-limit`, default 60 requests per IP per minute. Paths under `/ws/` are exempt so a long-lived socket is not counted per message. | `packages/backend/src/server.ts` |
| Session cap | New sockets are refused at `MAX_SESSIONS` (default 50) with error code `session_limit`. | `packages/backend/src/routes/ws.ts` |
| Latency colouring | Dashboard P50 is green, amber, or red against the thresholds below. These values are sent to the browser by `GET /api/config`. They are not a CI latency gate. | `LatencyDashboard.tsx`, `packages/backend/src/config/env.ts` |
| Evals | 7 reference translations and 3 transcription fixtures in `golden-data/dataset.json`. The runner scores sentence BLEU and chrF on translations, and WER on the transcription fixtures. A live run exits 1 when BLEU is below 0.60 or WER is above 0.20. chrF is printed and is not a gate. With no key the runner uses an identity translator and skips the gates. | `packages/eval/src/runner.ts` |
| Baselines | `golden-data/baselines.json` is a seeded placeholder: BLEU 0.6, chrF 0.7, WER 0.15, translator `seed`, `updatedAt` 2026-05-21. `pnpm eval:compare` prints deltas against the newest file in `eval-results/`. `pnpm eval:update-baselines` overwrites the baseline file in a normal commit. CI applies the same checks to that edit as to any other change. | `golden-data/baselines.json`, `packages/eval/src/compare.ts` |
| Tests | Backend unit and integration tests construct the mock providers in process. The shared compliance suite in `packages/backend/tests/shared/providerComplianceTests.ts` runs against those mocks. Playwright starts the stack with no keys and Chromium's fake microphone. `nock` is a backend devDependency and no test imports it. | `packages/backend/tests/`, `e2e/`, `playwright.config.ts` |
| Coverage gate | Vitest, on `pnpm test:coverage`: 80% lines, functions, and statements, and 70% branches. The include set is `src/cascade/**`, `src/lib/circuitBreaker.ts`, `src/lib/asyncQueue.ts`, `src/providers/errors.ts`, `src/providers/resilient.ts`, and `src/providers/**/Mock*.ts`. The live SDK adapters are outside the gate. | `packages/backend/vitest.config.ts` |
| CI | Triggers: push and pull request to `main`. Steps: install, lint, `tsc --noEmit`, backend coverage, eval metric tests, `pnpm build`, `pnpm eval:run` (offline, gates skipped), and Playwright. The Playwright job uses `ubuntu-24.04` because lockfile Playwright 1.60.0 has no Chromium build for Ubuntu 26.04. | `.github/workflows/ci.yml` |
| Deploy workflow | `.github/workflows/deploy.yml` runs after CI on `main`, or on manual dispatch. The job skips unless variable `EB_APPLICATION_NAME` and secret `AWS_ACCESS_KEY_ID` are both set. A deploy that gets past that check also needs secret `AWS_SECRET_ACCESS_KEY` and variables `AWS_REGION` and `EB_ENVIRONMENT_NAME`. | `deploy.yml`, [DEPLOY.md](./DEPLOY.md) |
| Secret handling | Provider keys are read on the server. `GET /api/config` returns language pairs, model names, thresholds, and booleans for which keys are present. | `packages/backend/src/server.ts`, `packages/backend/src/routes/http.ts` |

Default latency thresholds (milliseconds):

| Variable | Default | Dashboard stage |
| --- | --- | --- |
| `LATENCY_THRESHOLD_REALTIME_MS` | 1500 | Realtime end to end |
| `LATENCY_THRESHOLD_CASCADE_MS` | 3000 | Cascade end to end |
| `LATENCY_THRESHOLD_STT_FIRST_WORD_MS` | 400 | STT first word |
| `LATENCY_THRESHOLD_TRANSLATION_FIRST_TOKEN_MS` | 300 | Translation first token |
| `LATENCY_THRESHOLD_TTS_FIRST_CHUNK_MS` | 300 | TTS first chunk |

The assignment's stated bars are realtime under 1.5 s, and cascade under 3 s with a streaming target under 2 s (`docs/assignment.pdf`). The 2 s cascade target is not a separate environment variable.

## Results documented in this repo

### Latency figures in `docs/comparison.md`

[`docs/comparison.md`](./docs/comparison.md) reports the P50 / P95 figures below and calls them representative of 20-turn sessions. It also says the exact values depend on network, provider model versions, and the utterances. The raw session logs and the audio for those sessions are not in this repository. `golden-data/dataset.json` is text only.

| Metric | Realtime | Cascade |
| --- | --- | --- |
| E2E (speech end to first audio out) | 750 ms / 1,100 ms | 1,350 ms / 2,100 ms |
| STT first word | n/a | 280 ms / 460 ms |
| Translation first token | n/a | 185 ms / 310 ms |
| TTS first chunk | n/a | 240 ms / 390 ms |

The same write-up says both modes meet the 1.5 s and 3.0 s bars on a 100 Mbps connection with no VPN.

### Cost estimates in `docs/comparison.md`

The write-up estimates published pricing as of May 2026, at 150 words per minute: realtime about $0.06 per minute, cascade about $0.022 per minute. In that breakdown, OpenAI TTS-1 is about $0.015 per minute of the cascade total. These are pricing estimates, not invoices stored in the repo.

### Committed eval baselines

`golden-data/baselines.json` stores seeded scores (BLEU 0.6, chrF 0.7, WER 0.15). Its note says to re-measure against live providers before treating them as a regression bar. The quality discussion in `docs/comparison.md` is a separate write-up from that file.

## Quickstart

Requirements from the root `package.json`: Node.js `>=20.0.0` and pnpm `>=9.0.0`. The pinned package manager is `pnpm@9.15.9`.

```bash
corepack enable
corepack prepare pnpm@9.15.9 --activate

git clone https://github.com/pavankomateedi/ai-interpreter-workbench.git
cd ai-interpreter-workbench
pnpm install
cp .env.example .env
pnpm build
pnpm dev
```

`pnpm dev` builds `@workbench/types`, then starts the backend on port 3001 and the frontend on port 5173. Open <http://localhost:5173>. Vite proxies `/api` and `/ws` to the backend (`packages/frontend/vite.config.ts`).

Blank the key lines in `.env` for mock cascade. Any non-empty value counts as configured: the `sk-...` placeholders in `.env.example` turn Realtime on, and the session then fails when OpenAI rejects the placeholder.

Run one side only:

```bash
pnpm --filter @workbench/backend dev
pnpm --filter @workbench/frontend dev
```

In the browser: pick a language pair (default `en-es`), pick Cascade or Realtime, click **Start session**, and allow the microphone. **Export JSON** downloads the turns and latency events.

Production shape: one Node process (`node packages/backend/dist/server.js`, port 3001) serves the API, the WebSockets, and the built SPA when `packages/frontend/dist/index.html` exists. `FRONTEND_DIST` overrides that directory. The Docker image builds the SPA before start. Container and Elastic Beanstalk steps are in [DEPLOY.md](./DEPLOY.md).

### Tests

```bash
pnpm test
pnpm test:coverage
pnpm test:watch
pnpm --filter @workbench/eval test
pnpm lint
pnpm typecheck
pnpm test:e2e
pnpm exec playwright test --headed
```

`pnpm test` and `pnpm test:coverage` are the backend suite only. Eval metric tests and Playwright are separate commands. `pnpm test:e2e` starts the backend and the frontend (`playwright.config.ts`).

### Evals

`pnpm eval:run` calls live providers when a key is present and spends provider quota. Prefer the eval-specific keys in `.env.example`.

```bash
pnpm eval:run
EVAL_STORE_ENABLED=true pnpm eval:run
pnpm eval:compare
pnpm eval:update-baselines
```

- With no Anthropic or OpenAI key, the translator id is `identity:mock` and the BLEU and WER gates are skipped.
- A live translator prefers `EVAL_API_KEY_ANTHROPIC` (else `ANTHROPIC_API_KEY`, model `CLAUDE_MODEL`), then `EVAL_API_KEY_OPENAI` (else `OPENAI_API_KEY`, model `gpt-4o-mini`).
- `EVAL_STORE_ENABLED=true` writes `eval-results/<timestamp>.json`. The filename is the ISO timestamp with `:` and `.` replaced by `-`.
- `pnpm eval:compare` only prints. With no file in `eval-results/` it prints a one-line hint and exits 0.
- `pnpm eval:update-baselines` rewrites `golden-data/baselines.json` and returns before the gates run.
- The runner scores every case in `dataset.json`.

## Environment variables

Copy `.env.example` to `.env`. Keys are optional. The server validates the variables below with zod at startup (`packages/backend/src/config/env.ts`). Eval variables are read by `packages/eval` from the environment, not by that schema.

| Variable | Default | Role |
| --- | --- | --- |
| `OPENAI_API_KEY` | unset | Realtime, default cascade STT, OpenAI translation fallback, OpenAI TTS. |
| `ANTHROPIC_API_KEY` | unset | Default cascade translation (Claude). |
| `DEEPGRAM_API_KEY` | unset | Deepgram STT when it is selected or used as a fallback. |
| `STT_PROVIDER` | `openai` | `openai`, `deepgram`, or `mock`. |
| `TRANSLATION_PROVIDER` | `claude` | `claude`, `openai`, or `mock`. |
| `TTS_PROVIDER` | `openai` | `openai` or `mock`. |
| `OPENAI_REALTIME_MODEL` | `gpt-realtime` | Realtime session model. |
| `OPENAI_TRANSCRIBE_MODEL` | `gpt-4o-transcribe` | Cascade OpenAI STT model. |
| `OPENAI_TTS_MODEL` | `tts-1` | Cascade TTS model. `.env.example` also lists `tts-1-hd`. |
| `CLAUDE_MODEL` | `claude-haiku-4-5` | Cascade Claude model and the eval Claude model. |
| `DEEPGRAM_MODEL` | `nova-2` | Deepgram model for every language pair. |
| `PORT` | `3001` | Backend listen port. |
| `HOST` | `0.0.0.0` | Backend listen host. |
| `CORS_ORIGINS` | `http://localhost:5173,http://localhost:4173` | Allowed browser origins. |
| `LOG_LEVEL` | `info` | `trace`, `debug`, `info`, `warn`, `error`, or `fatal`. |
| `NODE_ENV` | `development` | `development` uses pino-pretty. `test` and `production` emit JSON logs. |
| `RATE_LIMIT_PER_MINUTE` | `60` | HTTP requests per IP per minute. |
| `CIRCUIT_BREAKER_ENABLED` | `true` | Set `false` to pass every call through. |
| `CIRCUIT_BREAKER_ERROR_THRESHOLD` | `5` | Failures inside the window that open a breaker. |
| `CIRCUIT_BREAKER_WINDOW_SECONDS` | `60` | Rolling window. |
| `CIRCUIT_BREAKER_OPEN_DURATION_SECONDS` | `30` | Cool-down before the half-open probe. |
| `MAX_SESSIONS` | `50` | Concurrent WebSocket sessions per process. |
| `AUDIO_CHUNK_MS` | `100` | Reported to the client via `/api/config`. Capture frame size is fixed at 100 ms in the worklet. |
| `AUDIO_SAMPLE_RATE` | `16000` | Passed to STT and TTS. Capture always targets 16 kHz in `audioCapture.ts`. |
| `ADMIN_ENDPOINTS_ENABLED` | `true` | Enables the breaker admin routes. |
| `EVAL_API_KEY_ANTHROPIC` | unset | Eval Claude key. Falls back to `ANTHROPIC_API_KEY`. |
| `EVAL_API_KEY_OPENAI` | unset | Eval OpenAI key. Falls back to `OPENAI_API_KEY`. |
| `EVAL_STORE_ENABLED` | `false` | `true` writes a result file. |
| `EVAL_RESULTS_DIR` | `eval-results` | Directory for those files. Gitignored. |
| `EVAL_BLEU_FAIL_THRESHOLD` | `0.60` | Live-eval fail bar. |
| `EVAL_WER_FAIL_THRESHOLD` | `0.20` | Live-eval fail bar. WER above this fails the run. |

These names appear in `.env.example` and have no effect today:

- `RECORD_FIXTURES` is not in the server schema and is not read by the eval runner.
- `EVAL_API_KEY_DEEPGRAM` is not read. The eval runner does not call Deepgram.
- `TTS_JITTER_BUFFER_CHUNKS` and `TTS_MAX_QUEUE_SIZE` are parsed at startup and are not referenced by the pipeline or the player.

## Language pairs

Defined in `packages/types/src/language.ts` and mapped to STT locale and TTS voice in `packages/backend/src/config/languagePairs.ts`.

| Code | Source | Target | TTS voice |
| --- | --- | --- | --- |
| `en-es` | English (`en-US`) | Spanish (`es-ES`) | `alloy` |
| `es-en` | Spanish (`es-ES`) | English (`en-US`) | `alloy` |
| `en-fr` | English (`en-US`) | French (`fr-FR`) | `nova` |
| `en-de` | English (`en-US`) | German (`de-DE`) | `onyx` |
| `en-pt` | English (`en-US`) | Portuguese (`pt-BR`) | `shimmer` |

A new pair is those two files: add the code to `LANGUAGE_PAIRS`, then add the same code to `languagePairConfigs`. Golden cases in `dataset.json` are optional and are what the eval runner scores. The checked-in set has five `en-es` cases (medical, legal, and general), one `en-fr` case, and one `en-de` case. There is no `en-pt` or `es-en` reference yet.

## Layout

```
ai-interpreter-workbench/
├── packages/types/                 # @workbench/types  wire types, language pairs, audio constants
├── packages/backend/               # @workbench/backend
│   └── src/
│       ├── server.ts
│       ├── routes/                 # http.ts, ws.ts, static.ts
│       ├── cascade/                # CascadePipeline, SentenceBoundaryDetector, LatencyTracker
│       ├── realtime/RealtimeSession.ts
│       ├── config/                 # env.ts, providers.ts, languagePairs.ts
│       ├── lib/circuitBreaker.ts
│       ├── providers/              # stt, translation, tts, resilient.ts, errors.ts
│       └── runtime/sessionStore.ts
├── packages/frontend/              # @workbench/frontend
│   └── src/
│       ├── App.tsx
│       ├── hooks/useInterpreterSession.ts
│       ├── components/             # ModeToggle, LanguageSelector, TranscriptPanel,
│       │                           # LatencyDashboard, AudioVisualizer, StatusBar
│       └── lib/                    # audioWorklet, audioCapture, audioPlayback, wsClient
├── packages/eval/                  # BLEU, chrF, WER, runner, compare
├── e2e/                            # Playwright
├── golden-data/dataset.json
├── golden-data/baselines.json
├── docs/assignment.pdf
├── docs/comparison.md
├── docs/cascade-mock-demo.gif   # 38s mock-session capture, no API keys
├── .github/workflows/ci.yml
├── .github/workflows/deploy.yml
├── Dockerfile
├── DEPLOY.md
├── ARCHITECTURE.md
├── CLAUDE.md
├── CONTRIBUTING.md
└── ONBOARDING.md
```

Package names for `pnpm --filter` are `@workbench/types`, `@workbench/backend`, `@workbench/frontend`, and `@workbench/eval`.

## Tech stack

TypeScript monorepo (pnpm workspaces, TypeScript 5.7). Backend: Node 20, Fastify 5, `@fastify/websocket`, zod, pino, `p-queue`. Frontend: React 18, Vite 6, Tailwind 4. Providers: `openai` 4.x, `@deepgram/sdk` 3.x, `@anthropic-ai/sdk`. Tests: Vitest 2 and Playwright 1.49. The container target documented for AWS is Elastic Beanstalk's Docker platform.

The brief prefers a .NET backend and accepts another stack when the choice is explained. This repo uses TypeScript on both sides so `packages/types` is the WebSocket contract. The tradeoff is [ADR-001](./ARCHITECTURE.md).

## Further reading

- [ARCHITECTURE.md](./ARCHITECTURE.md): the seven decision records.
- [docs/comparison.md](./docs/comparison.md): latency, quality notes, cost, controllability, and the recommendation.
- [CLAUDE.md](./CLAUDE.md): how the coding agent was directed.
- [CONTRIBUTING.md](./CONTRIBUTING.md): branch and commit conventions used during the build.
- [ONBOARDING.md](./ONBOARDING.md): continuation notes, including the recorded AWS target.
- [DEPLOY.md](./DEPLOY.md): container run and Elastic Beanstalk setup. The recorded public URL is offline.
