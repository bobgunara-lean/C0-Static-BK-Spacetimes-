# Spacelike ends and the C⁰-inextendibility of Birmingham–Kottler spacetimes

## CP163 · 29 December 2026

This is the manuscript-free public verification edition of CP163. The original private CP163 archive and its nested CP162 archive were checked before repackaging. The nested archive is not distributed; its digest and relevant baseline records are retained. All 776 earlier Lean files are byte-identical, including 13 historical checking drivers. The project has 54 new proof modules beginning with BKCP163, for 817 proof modules and 830 Lean files in lean. The nine dependency revisions, toolchain and dependency restoration script are unchanged. The new Lake targets supplement the original ones.

## Inspect the evidence offline

Run at the extracted project root with Python 3.11 or newer and GNU coreutils.

    sha256sum --quiet -c SHA256SUMS
    python3 scripts/final_check.py

These commands validate the retained recorded evidence. They do not compile proof terms. The manuscript, its auxiliary files, manuscript text excerpts, private review files, and the manuscript/PDF regeneration scripts are intentionally absent. The paper's SHA-256 and theorem-statement digests are retained for comparison with a separately obtained matching manuscript. The public offline checker validates the retained records and cannot independently match them to manuscript text without that text. All Lean sources, project configuration, proof-root mappings, build logs and kernel-replay evidence are unchanged.

## Clean replay

The recorded environment is x86-64 Linux. Use Bash, Git, curl, tar, Zstandard and Python 3.11 or newer. The official Lean release commit is 611c117bfaf7b7ae1cfcf246ce6fba31e8f509e9. The Mathlib commit is fc4f59e577feb1a4956671bc04ac18aaaf8cd842. Use the real bin directory, not a toolchain shim. The release archive name and digest are retained from CP162.

    curl -fL https://github.com/leanprover/lean4/releases/download/v4.36.0/lean-4.36.0-linux.tar.zst -o ../lean-4.36.0-linux.tar.zst
    echo '2b7ab1ed8b92d2e6abfaf41344823b510064dbc9c0260cac73eb496ab2dea6eb  ../lean-4.36.0-linux.tar.zst' | sha256sum -c -
    tar --zstd -xf ../lean-4.36.0-linux.tar.zst -C ..
    export BK_LEAN_BIN="$(cd ../lean-4.36.0-linux/bin && pwd)"
    BK_JOBS=3 bash rebuild.sh ../BK_CP163_rebuilt

Use an unused build directory. To reuse compiled dependencies as in the recorded run, set BK_PACKAGES to the absolute path of a clean pinned .lake/packages directory before the last command. All nine repositories and their build products must be present there. The script checks the exact Git revisions and tracked changes. If BK_PACKAGES is unset the bundled restoration script downloads the pinned dependencies and relevant Mathlib caches. The latter route needs Internet access and was not exercised for this release. The container runtime, dependency repositories and compiled objects are not distributed. Lower BK_JOBS to 1 to limit simultaneous native replays. The default clean build sets LEAN_NUM_THREADS to 6 unless already specified.

The rebuild script checks the manifest and offline evidence, then copies just lean into the empty working directory, confirms no project objects exist, runs lake build and checks every named type and axiom list, replays every project proof module with leanchecker, reconstructs the graph, and compares the results with the archive. Absolute paths, timestamps and durations in logs are machine-specific. Object equality is tested on the same pinned platform.

## Where the assertions are checked

- correspondence/results.csv maps every numbered result to its exact TeX location, digest, hypotheses and terminal declarations. The roots of a result form a group. In particular, the earlier finite-displacement proofs remain alongside the new more general proofs.
- correspondence/statements.json includes the statement digests and the module, kind and line of every selected root. evidence/names/types-axioms.log records printed types, including typeclass assumptions. evidence/names/CheckAll.lean is the generated query.
- correspondence/displays.csv and essential_steps.csv include the lower bounds, intermediate analytic steps and older routes. These are supporting correspondences, not a count of independent results.
- scripts/endpoints.json and ancillary.json specify the groups. evidence/graph contains separate type and proof edges, direct module records including generated constants, and all reachable project declarations for each group. External Mathlib code is governed by the pin. The transitive axiom query includes imported dependencies.
- evidence/cp162 records the unmodified regression. evidence/clean.log and final-build.log document the staged release build. evidence/onepass documents a fresh build of the complete set of targets in one invocation. evidence/names contains release checks of 4,577 names and native replay of the 54 additions. evidence/independent records a separate native replay of all 817 on a second set of built objects with the same SHA-256 digests. Native replay uses Lean's own kernel. It does not constitute verification by an independently implemented kernel.
- The proof inventory excludes the further general attachment analysis in the comparative report. Neither the manuscript nor the private reviewer files are included in this public edition.
- evidence/critical-modules.sha256 records development paths and digests as used in the earlier focused replay. The authoritative portable manifests are SHA256SUMS and evidence/names/source_hashes.json. The source scanner is a diagnostic only. The project was built with the toolchain identified in evidence/names/lean.log.

The first theorem concerns arbitrary sequences for independent warps, and label-restricted sequences for a separate diagonal metric. The second concerns the unquotiented canonical geometry. Lemma 5.7 tests nondegeneracy in specified polar null coordinates. Proposition 5.8 constructs a smooth extension of the actual matched real-fiber chain through one block. The general Euclidean or circle attachments in the report are separate mathematical analysis.

## GitHub

Extract the ZIP, then upload or commit the contents of this directory (rather than the ZIP) to a repository. The project is in lean/ and the full replay instructions above start from this directory. No manuscript or compiled Lean objects are distributed. The archive was repackaged without modifying any Lean source. The original clean-build and native kernel replay evidence is retained, and the adapted offline checker was rerun after repackaging; a new clean Lean build was not performed for this redistribution.
