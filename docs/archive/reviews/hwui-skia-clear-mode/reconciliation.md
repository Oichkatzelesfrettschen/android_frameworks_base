# Reconciliation: android_frameworks_base #36, round 1

Head under review: ca25e3ccd35c. Reviewer: codex (gpt-daybreak-blue-latest, high); owner choice 2026-12-05. Fix commit: 7184b723a639; companion change android_external_skia #2.

| # | Finding | Disposition | Evidence |
|---|---|---|---|
| 1 | kNo also turns scissored stencil clears native through performPartialClearsAsDraws (high) | Fixed by owner-chosen route: android_external_skia #2 keeps partial clears as draws on non-iOS SGX54x; the PR body states the option's full scope | job 765: 18.1/18.1 ms (false) against 21.1/21.1 ms (true) with the Skia change |
| 2 | Comments promise glClear for color only; the option governs color and stencil on every Ganesh backend | Fixed in 7184b72 | Properties.h |
| 3 | HardwareBitmapUploader builds its own Vulkan options | Boundary: tuna runs GL only; named in residual risk | HardwareBitmapUploader.cpp:262 |
| 4 | Exact-head experiment lacks balanced replication; a 7-frame arm unexplained | Fixed: job 765 gives two arms each; the PR body records the excluded 7-frame run and its criterion | results.txt |
| 5 | Screenshots cover seven static screens only | Fixed in the PR body: claim narrowed; animated, layered, WebView and third-party cases marked not run | pixeldiff.txt |
| 6 | Comment carries a one-run measurement and an unmarked mechanism | Fixed in 7184b72: the comment keeps the sampling invariant; measurements live in the PR body | diff |
| 7 | No regression test for parsing or context coverage | Boundary: no test added; no existing hwui test references initGrContextOptions; not run | rg over libs/hwui/tests |
| 8 | The ca25e3c body describes the change as quad clears to glClear only | Boundary: the commit is pushed; 7184b72 and the PR body carry the corrected scope | git log |

Advisor: rows 1-6 accepted; row 7 reworded to what was checked. Condition: an image that carries this change must also carry android_external_skia #2, because tuna already sets the property to false; the round-36 job checks both heads.
