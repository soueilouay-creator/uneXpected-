# Pluggable Video Engines Implementation Plan

> **For agentic workers:** Use the host's available task-by-task implementation workflow. Steps use checkbox ([ ]) syntax for tracking.

**Goal:** Refactor uneXpected v8.1 media production so OpenFilm and MoneyPrinterTurbo are optional adapters behind one stable engine-neutral request, job and artifact contract.

**Architecture:** The existing uneXpected Coordinator, 38-role registry, CapabilityRegistry, MCPToolGateway, PermissionPolicy and StateStore remain authoritative. A small engine protocol describes capabilities and executes one bounded job; the one-job worker resolves the selected verified adapter, applies its isolation profile, and sends the result through common artifact and QA gates. MoneyPrinterTurbo stays outside the main Python dependency set and is not required for startup.

**Tech Stack:** Python 3.12, existing SQLite/PostgreSQL StateStore, Python unittest, existing MCPToolGateway, existing rootless Podman OpenFilm worker, FFmpeg/FFprobe, and a private authenticated MoneyPrinterTurbo FastAPI endpoint on a user-controlled worker host.

## Global Constraints

- Preserve one uneXpected application, Coordinator, 38-role registry, capability registry, PermissionPolicy, MCP boundary and StateStore.
- Do not add a new canonical agent, public API, database, scheduler, Render service, web UI or publishing system.
- Keep all changes on a feature branch stacked on feat/v8.1-native-video-engine. Do not merge, deploy, migrate production databases or alter Render.
- Treat the current OpenFilm implementation as the first adapter, not the definition of the common media system.
- Do not import MoneyPrinterTurbo modules into the uneXpected runtime, vendor its source, or make its Python dependencies part of the main image.
- Do not mark MoneyPrinterTurbo reviewed, installed, connected, tested or enabled until an immutable source revision, license/dependency review, local host preflight, authentication and real output evidence exist.
- Keep one durable uneXpected media job and event store. An engine's own job/task ID is an opaque execution reference, never the authoritative job identity.
- Pin the engine ID, immutable engine version and adapter protocol version into the request hash at job creation. Do not change the engine or silently retry through another engine after a job is accepted.
- Enforce input-mode, feature, profile, data-access, network, rights and budget compatibility before submitting an engine task. Unknown cost and paid sources are denied under a zero-spend policy.
- MCP tools only enqueue, inspect or request cancellation. The worker handles long-running work and processes no more than one job per invocation.
- Keep the existing rootless Podman isolation, no-network policy and resource limits for OpenFilm. MoneyPrinterTurbo has a separate, explicitly allowlisted network profile because its selected stock-media/TTS sources may require outbound access.
- Require a non-empty MoneyPrinterTurbo API key, send it only in the x-api-key header, keep it in host-only secret configuration, and never place it in job JSON, events, manifests, output or logs.
- MoneyPrinterTurbo's current delete endpoint refuses active jobs. Until an actual stop operation is verified, its descriptor declares cancellation unsupported; the runtime must not mark an active upstream render cancelled.
- A common QA pass ends at ready_for_human_review. It never authorizes publishing, uploading, scheduling, public replies, DMs, emails, purchases or account changes.
- Update the checked-in source SHA-256 inventory after implementation and run all existing regression/security/PostgreSQL/container/CLI checks.

---

### Task 1: Define the engine port and capability descriptor

**Files:**
- Create: unexpected_runtime/media/engine.py
- Modify: unexpected_runtime/media/__init__.py
- Test: tests/test_media_engine_contract.py
- Test: tests/test_media_engine_selection.py

**Interfaces:**
- Produce EngineDescriptor, NormalizedMediaRequest, EngineExecutionContext, EngineArtifact, EngineResult and typed engine errors.
- Produce MediaEngineAdapter Protocol with describe(), supports(request), preflight(request, context), render(request, output_dir, context) and cancel(context).
- Produce an in-process MediaEngineRegistry that resolves only adapters whose matching CapabilityRecord is enabled and passes the existing adapter verifier. It must not create a second persisted registry.

- [ ] **Step 1: Add focused failing tests**

Test a fake adapter that supports editable_project but rejects scripted_short; a second fake adapter that supports scripted_short and voice-over; a disabled capability; an unknown engine ID; an unsupported feature; a zero-spend request against an unknown-cost engine; and a descriptor with an invalid cancellation mode. Assert each invalid selection is rejected before preflight/render is called.

- [ ] **Step 2: Verify the relevant failure**

Run: python -m unittest discover -s tests -p "test_media_engine_contract.py" -v

Expected: the tests fail because the shared descriptor, protocol and registry do not exist.

- [ ] **Step 3: Implement the minimum engine contract**

Define descriptors with immutable engine ID/version, adapter protocol version, source/license provenance, input modes, feature flags, output profiles, resource limits, network profile, cost class, secret reference names and cancellation mode. Make the registry a read-only resolver over enabled CapabilityRegistry records and the locally registered adapter map. Require supports() to return a structured compatibility result and reason.

- [ ] **Step 4: Verify the focused pass**

Run: python -m unittest discover -s tests -p "test_media_engine_contract.py" -v

Expected: fake engine contract and negative-selection tests pass without network calls or real credentials.

- [ ] **Step 5: Run the adjacent integration check**

Run: python -m unittest discover -s tests -p "test_capabilities.py" -v

Expected: existing capability lifecycle and adapter-verification rules remain unchanged.

- [ ] **Step 6: Commit the independently passing deliverable**

Commit message: feat(media): define replaceable video engine contract

### Task 2: Generalize media requests, MCP tools and artifact manifests

**Files:**
- Create: unexpected_runtime/media/tool_adapter.py
- Modify: unexpected_runtime/media/openfilm_adapter.py
- Modify: unexpected_runtime/media/jobs.py
- Modify: unexpected_runtime/media/manifest.py
- Test: tests/test_media_tool_adapter.py
- Modify: tests/test_media_jobs.py
- Modify: tests/test_media_manifest.py

**Interfaces:**
- Canonical tool IDs: media.job.create, media.job.status and media.job.cancel.
- Normalized request fields include input_mode, content package reference, output profile, required features, rights manifest, budget policy and selected engine ID/version.
- Engine selection and version become part of the request hash and idempotency contract.
- Artifact manifests consume EngineResult and record engine/adapter provenance, not a hard-coded renderer string.

- [ ] **Step 1: Add focused failing tests**

Assert that generic create/status/cancel tools work for two fake engines; old openfilm.job.* IDs (if retained) delegate to the same job service; a replay with a different engine or budget conflicts; the job response contains the stable uneXpected job ID but not an engine secret or host path; and manifests serialize OpenFilm and MoneyPrinterTurbo identically without hard-coded engine names.

- [ ] **Step 2: Verify the relevant failure**

Run: python -m unittest discover -s tests -p "test_media_tool_adapter.py" -v

Expected: tests fail because the current adapter exposes only OpenFilm-specific tool IDs and the manifest hard-codes OpenFilm.

- [ ] **Step 3: Implement generic tool and job behavior**

Move generic request validation and job dispatch into MediaToolAdapter. Resolve the requested/selected engine before job creation; persist engine ID/version and adapter protocol version in request_json so the existing request hash binds them without creating a second database. Keep status results bounded. Keep OpenFilm aliases only as delegates to the generic implementation during migration; new workflow calls use generic IDs.

- [ ] **Step 4: Generalize manifest construction**

Make MediaManifest consume normalized EngineResult metadata. Record engine ID/name/version, adapter version and immutable source revision. Preserve request hash, rights hash, output hashes and QA details. Exclude absolute paths, secret references/values, raw provider responses and unrestricted diagnostics.

- [ ] **Step 5: Verify the focused pass**

Run: python -m unittest discover -s tests -p "test_media_tool_adapter.py" -v
Run: python -m unittest discover -s tests -p "test_media_manifest.py" -v

Expected: both fake-engine outputs satisfy the same public contract and secrets/host paths remain absent.

- [ ] **Step 6: Commit the independently passing deliverable**

Commit message: refactor(media): make jobs and manifests engine neutral

### Task 3: Move OpenFilm-specific work behind its adapter

**Files:**
- Create: unexpected_runtime/media/engines/__init__.py
- Create: unexpected_runtime/media/engines/openfilm.py
- Modify: unexpected_runtime/media/openfilm_adapter.py
- Modify: unexpected_runtime/media/worker.py
- Modify: unexpected_runtime/media/isolation.py
- Modify: unexpected_runtime/media/paths.py
- Modify: unexpected_runtime/media/qa.py
- Test: tests/test_media_openfilm_adapter.py
- Modify: tests/test_media_jobs.py
- Modify: tests/test_media_paths.py
- Modify: tests/test_media_qa.py

**Interfaces:**
- OpenFilmEngineAdapter implements MediaEngineAdapter and owns project inspection, .film cache handling, fixed Node runner arguments and OpenFilm-specific isolation.
- MediaWorker owns only job claim/lease, engine resolution, deadlines/cancellation checks, normalized artifact collection, common QA and manifest finalization.
- Existing one-job worker and rootless Podman guarantees remain intact.

- [ ] **Step 1: Add focused failing tests**

Use the fake adapter interface to verify that MediaWorker does not require film.html, .film cache directories, Node paths or OpenFilm-specific config. Add a regression proving OpenFilm still rejects traversal, symlinked project paths, unsupported assets, unpinned images and missing isolation evidence.

- [ ] **Step 2: Verify the relevant failure**

Run: python -m unittest discover -s tests -p "test_media_openfilm_adapter.py" -v

Expected: tests fail because worker orchestration directly stages OpenFilm projects and reads OpenFilm-specific worker configuration.

- [ ] **Step 3: Move engine-specific behavior**

Move the fixed OpenFilm runner and project preparation behind OpenFilmEngineAdapter. Keep only shared job state, fencing, deadline, output containment, common QA and manifest work in MediaWorker. Keep separate per-engine configuration classes so OpenFilm's environment names do not become generic runtime settings. No arbitrary shell or runner path is accepted from a media request.

- [ ] **Step 4: Verify the focused pass**

Run: python -m unittest discover -s tests -p "test_media_openfilm_adapter.py" -v
Run: python -m unittest discover -s tests -p "test_media_paths.py" -v
Run: python -m unittest discover -s tests -p "test_media_qa.py" -v

Expected: generic worker tests and existing OpenFilm path/isolation/QA tests pass.

- [ ] **Step 5: Run the full media regression group**

Run: python -m unittest discover -s tests -p "test_media_*.py" -v

Expected: all media contract, job, adapter, path, manifest and QA tests pass.

- [ ] **Step 6: Commit the independently passing deliverable**

Commit message: refactor(media): isolate OpenFilm behind engine adapter

### Task 4: Add MoneyPrinterTurbo as an optional private adapter

**Files:**
- Create: unexpected_runtime/media/engines/moneyprinterturbo.py
- Create: tests/test_media_moneyprinterturbo.py
- Modify: skills/creative-media/WORKFLOW.md
- Modify: CAPABILITY_MATRIX.md
- Modify: ARCHITECTURE.md
- Modify: README.md
- Modify: CHANGELOG.md
- Modify: FILE_INVENTORY_SHA256.txt

**Interfaces:**
- MoneyPrinterTurboEngineAdapter implements the same MediaEngineAdapter protocol.
- It accepts scripted_short only, maps the normalized V8 script/visual terms to the upstream video API, stores the upstream task ID only as an opaque execution reference, polls status and retrieves completed artifacts through authenticated requests.
- Its network, cost and cancellation capabilities are declared in EngineDescriptor and checked before a task is submitted.

- [ ] **Step 1: Add fake-transport contract tests**

Test API-key-missing denial; correct x-api-key header; request mapping for video_subject/video_script/video_terms; task status mapping; authenticated MP4 and subtitle retrieval; timeout and bounded polling; paid video-source rejection under zero-spend mode; unknown-cost rejection; malformed provider response; response/diagnostic redaction; and active-task delete returning conflict without marking the job cancelled.

- [ ] **Step 2: Verify the relevant failure**

Run: python -m unittest discover -s tests -p "test_media_moneyprinterturbo.py" -v

Expected: tests fail because no MoneyPrinterTurbo adapter or normalized endpoint mapping exists.

- [ ] **Step 3: Implement a minimal private API client**

Use an injected HTTP transport and host-only API-key resolver. Require a configured local/private base URL and non-empty API key. Submit only the fields required by the upstream API; do not ask MPT to create the V8 script or visual terms. Enforce a source allowlist for the selected zero-spend profile, disable text-to-video and paid providers, and deny unknown provider configuration. Poll with a bounded deadline and backoff. Stream artifacts into the per-job output directory after validating response type and size.

- [ ] **Step 4: Implement honest cancellation behavior**

The currently inspected upstream delete route returns conflict while a task is busy. The adapter must declare cancellation unsupported, return that status to the worker and keep the uneXpected job non-terminal until the upstream render stops. Only after the upstream task is terminal may the worker reconcile or discard its outputs and record cancelled. Do not treat deletion of a completed task record as proof of stopping active work.

- [ ] **Step 5: Verify the focused pass**

Run: python -m unittest discover -s tests -p "test_media_moneyprinterturbo.py" -v

Expected: fake HTTP tests prove request mapping, authentication, cost denial, bounded polling, artifact integrity and cancellation semantics without a live MPT service or paid provider.

- [ ] **Step 6: Run the complete repository verification**

Run: python -m compileall -q unexpected_runtime
Run: python -m unittest discover -s tests -v

Expected: the complete Python regression/security suite passes, with optional skips reported separately. Then run the branch CI workflow for PostgreSQL migration, source inventory, Docker build/container smoke and CLI checks.

- [ ] **Step 7: Record the candidate lifecycle**

Register MoneyPrinterTurbo as discovered only after capturing the exact source commit and evidence digest. Do not transition it to reviewed/installed/connected/tested/enabled through this implementation plan.

- [ ] **Step 8: Commit the independently passing deliverable**

Commit message: feat(media): add optional MoneyPrinterTurbo engine adapter

## Unresolved operational decisions

These do not change the provider-neutral architecture, but they must be settled before a live MPT render:

1. Which owner-controlled computer will host the optional worker and its persistent artifact directory?
2. Which exact MoneyPrinterTurbo source commit, dependency lock and license files pass review at installation time?
3. Which specific zero-cost TTS and stock-media sources will be enabled, with current terms, quotas and network destinations verified?
4. Which host-side secret manager will supply the MPT API key and any separately required stock-media keys without putting them in job data or Git?

Until those decisions are verified, MoneyPrinterTurbo remains a discovered candidate and OpenFilm remains an independently optional adapter. Neither engine is activated by the architecture change.
