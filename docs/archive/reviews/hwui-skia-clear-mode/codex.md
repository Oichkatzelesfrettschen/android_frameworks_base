# Review: PR 36 at `ca25e3ccd35c`

Scope: exact captured diff, PR body, surrounding HWUI source, Skia source at `62ba81acfe53`, tuna device configuration, and retained measurements. `git status --short` returned empty. `git diff --check HEAD^ HEAD` returned `PASS`. Compilation was not rerun because the read-only boundary excludes Android build outputs.

## Findings

1. **High — [proved] “Only color clears change” is false for scissored stencil clears.**

   `external/skia/src/gpu/ganesh/gl/GrGLCaps.cpp:4085` sets only `fPerformColorClearsAsDraws` for PowerVR SGX54x. However, `external/skia/src/gpu/ganesh/GrCaps.h:425` defines partial-clear behavior as the logical OR of the color and partial-clear flags. `external/skia/src/gpu/ganesh/SurfaceDrawContext.cpp:869` uses that derived partial-clear result for scissored stencil clears.

   The default SGX54x state therefore draws scissored stencil clears. `kNo` sets both color and stencil flags false at `external/skia/src/gpu/ganesh/GrCaps.cpp:137`, which also makes the derived partial-clear result false. Scissored stencil clears then change from rectangle draws to native clear operations.

   This falsifies [pr-body.md:5](pr-body.md:5). Full-target stencil clears remain unchanged when `gl_clear_broken` is absent; partial stencil clears do not.

   Require targeted color and stencil tests with scissors, nonrectangular clips, and offscreen layers before treating the visual risk as bounded.

2. **Medium — [proved] The public description promises GL color behavior while the option controls every Ganesh backend and both clear classes.**

   [Properties.h:223](libs/hwui/Properties.h:223) says `false` issues `glClear` and `true` draws a full-target quad. The option instead sets both color and stencil flags at `external/skia/src/gpu/ganesh/GrCaps.cpp:137-142`. Partial clears draw only their clear rectangle at `external/skia/src/gpu/ganesh/SurfaceFillContext.cpp:266-278`.

   [RenderThread.cpp:305](libs/hwui/renderthread/RenderThread.cpp:305) also passes the option into the Vulkan context. Current Vulkan caps begin with both flags false, so tuna’s `kNo` produces no Vulkan delta. A configured `true` value does force Vulkan color and stencil draws.

   Document “native backend clears” and both color and stencil effects, or restrict this property to the OpenGL construction path.

3. **Medium — [proved] One HWUI Vulkan context bypasses `initGrContextOptions`.**

   [HardwareBitmapUploader.cpp:262](libs/hwui/HardwareBitmapUploader.cpp:262) constructs `GrContextOptions` directly and passes it to `VulkanManager::createContext`. It therefore skips both the new property and `PROPERTY_REDUCE_OPS_TASK_SPLITTING`.

   The main RenderThread GL and Vulkan contexts correctly call the initializer before context construction at [RenderThread.cpp:286](libs/hwui/renderthread/RenderThread.cpp:286) and [RenderThread.cpp:305](libs/hwui/renderthread/RenderThread.cpp:305). `CacheManager::configureContext` does not override the field.

   The uploader appears to use its context for texture upload rather than window rendering, so a clear-related failure there remains unproved. The absolute context-coverage claim is nevertheless false.

4. **Medium — [measured] Performance evidence supports the direction, while the exact-head experiment lacks a balanced replication.**

   The retained `results.txt` records `n=120`, 21.1 ms for `true` and `n=120`, 18.2 ms for the second `false` arm. Its library SHA-256 matches the PR body’s `d287c3a2` prefix.

   The same file records an earlier `false` arm with `n=7` and 43.2 ms. It supplies no exclusion reason. The valid exact-head sequence therefore provides one `true` arm followed by one `false` arm.

   [pr-body.md:13](pr-body.md:13) presents 21.0/20.9 versus 18.0/18.3 as the same test-build split. The retained README attributes those replicated figures to the earlier `bda18ab` binary and its different `debug.hwui.skia_clear_mode` route. That experiment corroborates the mechanism, but it is not an exact-head replication.

   State the two binaries and implementations separately. Record the rejected arm and its exclusion criterion.

5. **Medium — [measured] The screenshots establish only seven static observations.**

   `clear-pixeldiff/pixeldiff.txt:3-9` shows each clear-mode capture equal to one draw-mode capture or within the variation between the two draw captures. This supports “no observed static difference” on those screens.

   The captures do not isolate scissored stencil clears, nested layers, animated transitions, partial damage, WebView, or third-party applications. Their directory also lacks a per-arm property and library-hash record; filenames carry the arm identity.

   Narrow [pr-body.md:14](pr-body.md:14) to static-screen evidence and retain per-arm state with future captures.

6. **Low — [proved] The RenderThread comment violates the workspace evidence rules.**

   [RenderThread.cpp:322](libs/hwui/renderthread/RenderThread.cpp:322) embeds a product-specific workaround history and a single Settings measurement in shared framework code. Its tile-initialization explanation appears as documented fact, although the retained evidence measures timing rather than tile-load implementation.

   The parenthetical measurement names SGX540 but omits the driver, build, workload definition, and evidence path. The workspace rule requires an undocumented mechanism to carry `hypothesis:` and reserves one-run numbers for evidence records.

   Keep the code comment to the option invariant. Put the platform measurement and unresolved tile mechanism in the PR evidence.

7. **Low — [proved] The change adds no regression test for parsing or context coverage.**

   `rg initGrContextOptions libs/hwui/tests` and the property-name search returned zero tests. A regression could restore the property’s previous no-op state or change invalid-value behavior without detection.

   Add checks for `false`, `true`, unset, and an invalid value. Add a construction-path check covering RenderThread GL, RenderThread Vulkan, and the explicitly excluded or included upload context.

## Claim verdicts

- **Claim 1 — partly proved.** The mapping, default preservation, ordering before main-context creation, and absence of a later override hold. The Vulkan upload context bypass falsifies complete HWUI context coverage.

- **Claim 2 — falsified.** `kNo` enables native GL clears for color, but it also changes scissored stencil clears through the derived partial-clear capability.

- **Claim 3 — partly measured.** The retained data supports a roughly 2.9 ms median cadence improvement on the tested Settings workload. Static captures and the current experiment do not establish general rendering correctness.

- **Claim 4 — partly proved.** The macro name and placement follow the adjacent HWUI convention. Both added comments underdescribe the mechanism, and the RenderThread comment misclassifies an inferred hardware explanation.

The commit subject follows `component: mechanism`. `git show -s --format=fuller HEAD` shows that its body repeats the overly broad “quad clears to glClear” account and omits the partial-stencil and Vulkan scope.

## Missing-case assessment

[Proved] The property is sampled when a new context is created. Existing GL or Vulkan contexts return early at [RenderThread.cpp:278](libs/hwui/renderthread/RenderThread.cpp:278) and [RenderThread.cpp:301](libs/hwui/renderthread/RenderThread.cpp:301), so a live property change takes effect only after context recreation. A boot property and a freshly restarted application follow the measured path; an already-running application does not.

[Proved] The change adds no owned resource or cleanup obligation. The local option and property string introduce no new concurrency edge. Invalid values silently retain `kDefault` as claimed.

## Conjecture

[Hypothesis] Tuna can exhibit clip-mask or offscreen-layer corruption only under `usedrawinsteadofclear=false`, because that value changes scissored stencil clears even though the SGX54x renderer rule names only color clears.

Falsifier: repeated nonrectangular clips, nested `saveLayer` operations, and dirty-region animation produce identical readbacks and frame sequences under `true` and `false`.

Cheapest decisive test: extend Skia’s existing `ClearOp` and `FullScreenClearWithLayers` coverage with a `kNo` context, scissored stencil clears, and readback; then run that focused test on tuna. Device execution was not run under this review’s device prohibition.

The local Skia history cannot verify upstream commit `35c886bd`: `git show 35c886bd` returned `fatal: ambiguous argument`. The review performed no fetch, so the 2017 rationale remains an unverified historical claim.