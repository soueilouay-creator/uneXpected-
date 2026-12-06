# Pluggable Video Engines — uneXpected v8.1 Architecture Decision

**Status:** Owner-directed architecture decision; design amendment only  
**Date:** 2026-12-06  
**Repository:** soueilouay-creator/uneXpected-  
**Base:** feat/v8.1-native-video-engine  
**Follow-on branch:** feat/v8.1-pluggable-video-engines  
**Scope:** Make video production an engine-neutral uneXpected capability. Keep OpenFilm as the first optional adapter and add MoneyPrinterTurbo as a second, independently gated adapter candidate. This document does not authorize a merge, installation, service activation, deployment, paid generation, upload or publication.

## 1. Decision

**Video production belongs to uneXpected; video engines are replaceable implementations.**

The canonical runtime owns the workflow, job identity, policy, capability lifecycle, durable state, provenance, approval gates and final quality gate. It must not depend on MoneyPrinterTurbo, OpenFilm, or any other renderer to exist.

OpenFilm and MoneyPrinterTurbo are optional engine adapters behind one stable contract. Removing either engine must not require changing the Coordinator, canonical 38-role registry, media job state machine, command center, or other engine adapters.

This is an extension of the existing v8.1 native-video work, not a second video subsystem.

### Explicit boundaries

- Do not create another agent, Coordinator, registry, public API, database, scheduler or command center.
- Do not add a new canonical role. The existing media-producer / creative-media workflow remains responsible for preparing and reviewing content.
- Do not vendor MoneyPrinterTurbo source or import its Python package into the uneXpected application runtime.
- Do not make MoneyPrinterTurbo a mandatory package, container layer, runtime import, default provider or startup dependency.
- Do not replace the existing OpenFilm capability. Refactor it to implement the shared engine contract.
- Do not expose a MoneyPrinterTurbo WebUI or API publicly. Any MPT API used by an adapter is a private, authenticated worker-local endpoint.
- Do not merge or deploy this feature, alter production databases, activate a renderer, spend credits, upload, schedule or publish as part of this change.

## 2. Repository baseline and observed coupling

The current native-video feature branch already contains a durable media-job service, a one-job worker, rootless Podman isolation, path controls, FFprobe/FFmpeg QA and artifact manifests. These are useful foundations and should be retained.

The current implementation is nevertheless OpenFilm-specific in several places:

- The MCP adapter exposes openfilm.job.create/status/cancel tool IDs and requires an OpenFilm project path.
- The worker stages a film project, creates an OpenFilm .film cache directory and constructs an OpenFilm-specific runner request.
- Worker configuration is named around OpenFilm.
- The artifact manifest hard-codes the renderer name as OpenFilm.
- The capability record and workflow describe OpenFilm as the only engine.

MoneyPrinterTurbo is a materially different engine shape. Its current repository source declares package version 1.3.11 and MIT licensing in pyproject.toml. Its FastAPI API accepts video requests at POST /api/v1/videos, exposes task status through GET /api/v1/tasks/{task_id}, and serves generated task artifacts beneath /tasks. Its API-key protection is optional in the sample configuration and must be enabled explicitly. Its delete endpoint refuses to delete a task while it is busy, so the current API does not provide a reliable stop operation for an in-progress render.

These differences are exactly why the engine contract must be stable and provider-neutral while adapters retain their own implementation details.

Observed upstream references:
- MoneyPrinterTurbo source: https://github.com/harry0703/MoneyPrinterTurbo
- MoneyPrinterTurbo package and license metadata: https://github.com/harry0703/MoneyPrinterTurbo/blob/main/pyproject.toml
- MoneyPrinterTurbo API routes: https://github.com/harry0703/MoneyPrinterTurbo/blob/main/app/controllers/v1/video.py
- MoneyPrinterTurbo API-key verification: https://github.com/harry0703/MoneyPrinterTurbo/blob/main/app/controllers/base.py
- MoneyPrinterTurbo configuration: https://github.com/harry0703/MoneyPrinterTurbo/blob/main/config.example.toml
- Existing uneXpected OpenFilm adapter: https://github.com/soueilouay-creator/uneXpected-/blob/feat/v8.1-native-video-engine/unexpected_runtime/media/openfilm_adapter.py

The MPT version above is a source observation, not an approved immutable dependency pin. Before an adapter can be enabled, record an exact upstream commit, verify the relevant license and dependency inventory, review security advisories, and test the selected configuration.

## 3. Target architecture

Request → existing Coordinator and creative-media workflow → engine-neutral media request → engine selection through verified capabilities → durable media job → selected engine adapter → isolated engine worker → common artifact verification and QA → human review.

The existing uneXpected StateStore remains the only authoritative media-job and event store. Engine-local task IDs are execution handles only; they never replace the stable uneXpected job ID.

The existing MCP boundary remains the short synchronous control plane. Its media tools enqueue, inspect or request cancellation only; long-running rendering remains in the optional one-job worker. No MCP call waits for a completed video render.

### Components and responsibilities

- **Media workflow:** prepares the script, story/scene plan, assets and rights evidence. It does not depend on an engine.
- **MediaEngineRegistry:** resolves adapters that are registered in-process and whose corresponding capability records are verified, enabled and permitted. It is not a second agent or capability registry.
- **MediaEngineAdapter:** translates the normalized request into one engine's native input and returns normalized artifacts and diagnostics.
- **MediaJobService:** owns idempotency, state transitions, leases, cancellation intent, selected engine/version and event provenance.
- **MediaWorker:** claims at most one job, invokes the selected adapter under its declared isolation profile, performs common output verification and exits.
- **MediaQualityAssurance:** performs engine-independent checks on the actual output file. Engine-specific inspection may add evidence but cannot bypass common QA.
- **MediaManifest:** records engine identity/version, adapter version, request and rights hashes, output hashes and QA evidence without host paths or secrets.

## 4. Stable contracts

### 4.1 Normalized media request

The core request is independent of vendor API fields. It contains:

- uneXpected task ID, idempotency key, campaign/content identifiers and requesting canonical role;
- input mode and a bounded content package;
- output profile: platform, width, height, frame rate, duration ceiling and required audio/caption properties;
- language and caption-track requirements;
- required features, such as editable project, voice-over, stock footage, music, scene rendering or subtitles;
- rights/source manifest and synthetic-data declaration;
- budget policy, including a hard zero-spend policy when that is the selected user constraint;
- optional requested engine ID. When omitted, policy may select only among compatible engines that are already enabled.

Supported input modes are explicit capabilities, not assumptions:
- **editable_project:** a path/reference to a validated local project package, used by engines such as OpenFilm;
- **scripted_short:** a structured script, visual-search terms and approved asset references, suitable for engines such as MoneyPrinterTurbo.

An adapter must reject an input mode or requested feature it does not declare. The runtime must not silently drop unsupported fields.

### 4.2 Engine descriptor

Each adapter publishes a validated descriptor with:

- stable engine ID, display name, adapter protocol version and installed engine version;
- upstream source URL, publisher, immutable revision and license evidence;
- supported input modes, output profiles, features and languages;
- maximum duration, project/input size, output size, timeout and concurrency limits;
- network requirements and exact allowed destinations for its worker profile;
- cost class: free/local, usage-based, paid, or unknown; any quote/price evidence date and source;
- secret reference names only, never secret values;
- cancellation mode: immediate, cooperative, or unsupported;
- data-access boundary, artifact behavior and known limitations.

The descriptor is evidence and capability metadata, not permission. The PermissionPolicy and capability lifecycle remain authoritative.

### 4.3 Adapter protocol

The implementation should define one small Python Protocol (or equivalent typed interface) with these operations:

- describe() returns the validated EngineDescriptor.
- preflight(request, context) verifies local dependencies, endpoint reachability, worker isolation, quota and budget constraints without creating a render task.
- supports(request) returns a structured compatibility decision and reason.
- render(request, output_dir, context) performs one bounded render and returns a normalized EngineResult.
- cancel(context) returns an explicit accepted, unsupported or already-terminal outcome.

The adapter may use a synchronous local runner or an asynchronous provider API internally. For an asynchronous API it submits once, records the engine task reference, polls with bounded backoff and the job deadline, and downloads artifacts only after the provider reports completion. Provider-specific polling logic never leaks into MediaJobService or the Coordinator.

The execution context supplies the stable uneXpected job ID, deadline, cancellation check, progress callback, output directory and minimal engine-specific secret references. It does not contain unrestricted filesystem access, a shell command, provider credentials for unrelated systems, or the uneXpected owner bearer token.

Typed failures distinguish unsupported request, unavailable engine, budget denial, timeout, cancellation, provider failure, unsafe artifact and invalid output. A timeout is not permission to retry or switch engines automatically.

## 5. Engine selection and lifecycle

Capability IDs are per engine, for example media.engine.openfilm and media.engine.moneyprinterturbo. They use the existing capability provenance and lifecycle controls. Discovery, evaluation, approval, installation, connection, testing and enablement remain distinct states.

Selection rules:

1. Filter to adapters whose capability is verified and enabled.
2. Require the adapter to support the input mode, output profile and every required feature.
3. Enforce data-access, network, rights, credential and budget policies before creating an engine task.
4. Select the requested engine when it is compatible and permitted; otherwise return a clear rejection.
5. When no engine is requested, the runtime may choose only from the eligible set and must record why it selected that engine.
6. Pin engine ID, immutable engine version and adapter protocol version into the durable media job at creation.
7. Never change the engine of an accepted job. A different engine requires a new, separately idempotent job with explicit provenance.

There is no silent fallback. In particular, a failed free/local engine must never fall through to a paid cloud generator. When an engine is unavailable or a budget is unknown, stop and report the blocker.

## 6. Common tool and job contract

The canonical tool IDs become:

- media.job.create
- media.job.status
- media.job.cancel

Existing openfilm.job.* IDs may remain as short-lived compatibility aliases during the transition, but they must delegate to the same generic job service and must not create a parallel queue. New workflow code uses only the generic IDs.

Every job stores the normalized request, request hash, selected engine ID/version, adapter protocol version, engine task reference (when applicable), state, lease/fencing metadata, cancellation outcome, artifact metadata and provenance. The selected engine is included in the idempotency hash. A replay with a changed engine, input or budget policy must conflict rather than silently reusing a different render.

The job state remains engine-neutral: queued → claimed → inspecting/preflight → rendering → post_render_qa → ready_for_human_review. Explicit failed, qa_blocked, cancel_requested and cancelled outcomes remain. An adapter that cannot stop an active job must not report cancellation as complete until the upstream task has ended and the worker has reconciled its artifacts.

## 7. Adapter-specific decisions

### OpenFilm adapter

- Retain the existing pinned OpenFilm 0.2.7 package and source revision already recorded by the native-video feature.
- Move its project inspection, .film cache, Node runner and Podman command construction behind the OpenFilm adapter.
- Keep rootless Podman, no-network execution, fixed public package imports, fixed runner arguments, non-root UID, CPU/memory/PID limits, output-size limits, path containment and process-tree cleanup.
- Advertise editable_project support and its actual rendering/inspection features. Do not claim it generates speech, music or stock footage.
- Remove OpenFilm-specific assumptions from the generic job service, tool interface, worker orchestration and manifest.

### MoneyPrinterTurbo adapter

- Treat MoneyPrinterTurbo as an optional local engine package, not an uneXpected runtime dependency and not a new agent.
- Do not vendor its source. Run it only in a separate pinned, isolated worker environment on a resource-appropriate user-controlled computer.
- Use the private FastAPI API only when its configured API key is non-empty. Keep its API bound to loopback or a private worker network; do not expose its WebUI or API publicly.
- Map the normalized scripted_short package to the upstream video request fields. Use the upstream task ID only as an opaque engine reference, poll its task status with a bounded deadline, and download the completed MP4 and allowed sidecar artifacts through authenticated requests.
- Keep MPT's provider configuration independent. The V8 adapter must not pass OpenAI, Anthropic, OpenRouter, Gmail, Metricool, database or owner bearer credentials into MPT.
- For a strict zero-spend profile, allow only exact sources and features whose current terms, quota and cost have been reviewed. Disable text-to-video, paid media sources and paid fallback routes. Supply the script and visual terms from uneXpected so MPT does not need to call another LLM for those fields. Unknown cost is a denial, not an estimate.
- Record stock-media provenance and rights metadata wherever the upstream response exposes it. Missing rights/source evidence prevents the artifact from becoming ready for human review.
- The current MPT API delete endpoint refuses active tasks; therefore the adapter descriptor must declare cancellation unsupported unless a future pinned version proves an actual stop operation. A cancellation request remains pending until the upstream operation reaches a terminal state. Do not claim that deleting a task record stops rendering.
- Do not enable MPT until the local host, storage, API authentication, network destinations, source-provider terms, cost profile and one-job resource limits pass preflight and a real local test.

MPT is currently a discovered candidate only. Its source package version observation does not count as reviewed, installed, connected, tested or enabled.

## 8. Common artifact and quality contract

Every adapter returns the same normalized artifact shape: relative file reference, media type, file size, SHA-256, role (master, caption, editable project, contact sheet or diagnostic) and source/license references when applicable.

The common QA gate verifies the actual output bytes, not provider claims:

- file exists, is non-empty, is within the configured size limit and resolves inside the job artifact root;
- FFprobe confirms container, video/audio streams, dimensions, frame rate and duration against the requested profile;
- FFmpeg checks black/frozen frames and required audio coverage; caption files are checked for valid syntax, monotonic timestamps and duration bounds;
- hashes are recomputed after finalization and match the artifact manifest;
- each requested aspect ratio is a separate job and receives independent QA;
- missing rights metadata, unknown costs, missing required tracks or failed technical checks produce qa_blocked, never ready_for_human_review.

The portable manifest records engine ID/name/version, adapter version, pinned source revision, normalized request hash, rights-manifest hash, artifact hashes, QA tool versions and normalized diagnostics. It must not include secrets, absolute host paths, raw API responses or unrestricted provider logs.

Passing automated QA means ready_for_human_review only. Human review and any later upload, scheduling or publication remain separate actions and approvals.

## 9. Security, isolation and reliability

- The main uneXpected command center remains one Python application, one Coordinator, one canonical registry, one PermissionPolicy and one StateStore.
- Long renders remain outside the MCP synchronous call. The existing one-job worker model is retained.
- Each engine declares a distinct isolation and network profile. OpenFilm remains network-denied. MoneyPrinterTurbo may require narrowly allowlisted outbound access for its configured stock-media and TTS sources; it must not inherit OpenFilm's network policy or receive unrestricted internet access.
- The adapter worker receives only the minimum engine-specific secrets by secret reference. Credentials are never placed in Git, job JSON, events, manifests or logs.
- All job paths are relative, canonicalized, symlink-safe and scoped to the per-job directory. The engine cannot choose its own output root or executable.
- Bound request bytes, asset count, file size, CPU, memory, PIDs, wall-clock time, output bytes and polling frequency. Deny unknown configuration fields and paid provider flags.
- Preserve job idempotency and worker fencing. A stale worker cannot advance the state or overwrite a verified artifact.
- Cancellation support is accurately advertised per engine; unsupported cancellation never becomes a false terminal success.
- Rollback disables/removes one adapter and its isolated worker only. The uneXpected media workflow and other adapters remain available.

## 10. Acceptance gates

1. A fake engine implements the protocol and passes conformance tests without network credentials.
2. Unverified, disabled, stale or role-incompatible engine capabilities are rejected before adapter invocation.
3. Engine selection checks input modes, features, output profile, data access and budget; the selected engine/version is pinned into job and idempotency records.
4. OpenFilm still produces the same normalized artifact contract through its adapter, with no OpenFilm import or assumption in generic job/tool code.
5. MPT request mapping, auth headers, status polling, authenticated artifact download, timeouts, rate/backoff limits and unsupported cancellation are tested using a fake HTTP transport.
6. A strict zero-spend policy rejects unknown-cost, paid and text-to-video providers before submitting any MPT task.
7. Cross-engine manifest tests prove that neither engine name is hard-coded in the common manifest.
8. SQLite/PostgreSQL media-job behavior, worker leases, cancellation paths and existing 38-role/provider/workflow regressions remain green.
9. A real MPT smoke render may be attempted only on the owner's resource-appropriate computer after the engine is reviewed, installed and connected. It is not a hosted Render Free task.
10. A real render and complete audio/video human review are required before any engine is marked tested for production use. Deployment and publishing require separate approval.

## 11. Source references

- uneXpected native-video implementation branch: https://github.com/soueilouay-creator/uneXpected-/tree/feat/v8.1-native-video-engine
- Existing OpenFilm feature PR: https://github.com/soueilouay-creator/uneXpected-/pull/20
- MoneyPrinterTurbo project: https://github.com/harry0703/MoneyPrinterTurbo
- MoneyPrinterTurbo current sample API configuration: https://github.com/harry0703/MoneyPrinterTurbo/blob/main/config.example.toml
- MoneyPrinterTurbo video and task endpoints: https://github.com/harry0703/MoneyPrinterTurbo/blob/main/app/controllers/v1/video.py
- MoneyPrinterTurbo optional API-key verification: https://github.com/harry0703/MoneyPrinterTurbo/blob/main/app/controllers/base.py
