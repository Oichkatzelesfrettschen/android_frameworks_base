# Brief: android_frameworks_base pull request 36 at ca25e3ccd35c

Read first: <local>/AGENTS.md, then the sections "Comments, commits and pull-request detail" and "Reviews and merges detail" of <local>/reference.md, then any AGENTS.md in the repository. Work read-only: change no file except your report; never commit, push, stash, fetch, or touch a device; spawn no subagents; use no MCP tools. You may run git, grep, rg, shellcheck, sh -n, and compilers for a syntax check in a scratch directory outside every repository. Keep each command under 5 minutes.

Material:
- The working directory is a checkout of the pull request head ca25e3ccd35c (branch fix/hwui-skia-clear-mode).
- The exact pull request diff is pr.diff (from gh pr diff); read it first, since the local base ref may be stale. Read surrounding code in the checkout.
- The pull request body is pr-body.md.

## Claims under review (each is a claim, not a fact; justify or falsify it)

1. hwui maps renderthread.skia.usedrawinsteadofclear onto GrContextOptions::fUseDrawInsteadOfClear ("false" -> kNo, "true" -> kYes, unset or anything else -> kDefault) in RenderThread::initGrContextOptions, which both the GL and Vulkan context paths call. Falsifier: a context path that skips initGrContextOptions; a later override of the option; a property read that happens after the GrContext exists; a Vulkan-path behavior change.
2. With kNo, Skia issues glClear on PowerVR SGX54x instead of quad draws (external/skia/src/gpu/ganesh/GrCaps.cpp applyOptionsOverrides), and only color clears change on SGX54x because Skia never sets fPerformStencilClearsAsDraws for that renderer. Falsifier: another cap the option flips, or a stencil path set for kPowerVR54x elsewhere (e.g. driver bug workarounds).
3. Device measurements in the PR body (21.1 vs 18.2 ms frame interval; screenshots equal within noise) support enabling it on tuna. Falsifier: a reason the measurement would differ with the property read at boot rather than at app start, or a Skia path (offscreen layers, scissored clears, partial clears) that the seven screens do not exercise and that the 2017 upstream note (workaround enabled on PowerVR because of issues on Android) points at.
4. Comment and naming follow hwui conventions (Properties.h PROPERTY_ macro beside PROPERTY_REDUCE_OPS_TASK_SPLITTING). Falsifier: a comment that violates the workspace comment rules (provenance, product names as reasons, missing evidence class).

## Questions to answer

- Defects: code, comments and commit messages, with file:line. Check comments against the workspace comment rules (no provenance, no stock-vendor product names as reasons, evidence class marked).
- Missing cases: error paths, concurrency, ownership and cleanup the change does not cover.
- Conjecture: a related defect the same mechanism predicts elsewhere, with its falsifier and cheapest test.

Report ranked by consequence, every finding tied to a file:line or a command with its output, each marked proved, computed, measured or hypothesis. Print the report as your answer, under 150 lines.
