# Handover: RustQC v1.0.0 release and post-1.0 follow-ups

**Do not merge this file.** It lives on the fork branch `rhassaine/RustQC:handover/v1.0.0-release`,
which is cut from `seqeralabs/RustQC:release/v1.0.0` at `f440d3a`. It hands the state of the
1.0 release to the next agent. Read `CLAUDE.md` and `AGENTS.md` in this repo as well.

State as of **2026-12-16**. Re-check everything below before you act on it (the commands are given).

## Who does what

- The user works through the GitHub account `rhassaine`. It has **read-only** access to
  `seqeralabs/RustQC` and `seqeralabs/RustQC-benchmarks`. All changes go in as PRs from the forks
  `rhassaine/RustQC` and `rhassaine/RustQC-benchmarks`. Milestones, labels, sub-issues,
  assignees, merging and triggering the Release workflow are for the maintainer.
- The maintainer is Phil Ewels (GitHub `ewels`). He merged every 1.0 PR and owns the release PR.
- Ask the user before opening any PR, pushing anything, or deleting anything.

## Where the release stands

Every PR planned for 1.0 has merged. Upstream `main` is at `09b8512` (merge of #268). The release
branch `release/v1.0.0` is at `f440d3a` (merge of #269, the last changelog update).

The release PR is **seqeralabs/RustQC#225** (`release/v1.0.0` → `main`, by `ewels`). On 2026-12-16
it was mergeable with green CI.

What was checked on the release branch:

- `Cargo.toml` and `Cargo.lock` say `1.0.0`. No `0.2.1` is left in `README.md`, `docs/src`,
  `CITATION.cff` or any TOML/YAML file.
- `CHANGELOG.md` has a `Version 1.0.0` section that links every user-facing PR merged for 1.0.
  Only #257 (the `--threads` invariance test) and #260 (CI lint) are absent, and that is on
  purpose: #225 says PRs that only touch CI or tests are left out.
- The full-size check (#226) is done: RustQC-benchmarks#84 ran on Google Batch with the HCC1395
  tumour WTS BAM, and all 19 tools matched the upstream tools. The result is in a comment on #226.

Re-verify with:

```bash
git fetch upstream --tags
gh pr view 225 --repo seqeralabs/RustQC --json state,mergeable,statusCheckRollup
git show upstream/release/v1.0.0:Cargo.toml | grep -m1 '^version'
git show upstream/release/v1.0.0:CHANGELOG.md | sed -n '3p'
git tag -l v1.0.0          # empty until the release has run
```

## The one thing left before the tag: the changelog date

`CHANGELOG.md` line 3 reads:

```text
## [Version 1.0.0](https://github.com/seqeralabs/RustQC/releases/tag/v1.0.0) - 2026-12-04
```

The date must be the real release day. #225's own description says to change it before triggering
the Release workflow, because the workflow copies this section into the GitHub release notes
(`release.yml`, step "Extract changelog", which matches `## [Version 1.0.0]`). Keep the heading
shape exactly as it is, or the extraction finds nothing.

To fix it: ask the user which date (default: the day Phil plans to release). Then make a one-line PR
from a fork branch against **`release/v1.0.0`** (not `main`), in the style of the earlier changelog
PRs #263, #264, #267 and #269. If the release slips past that date, the same edit is needed again.

## Release steps (the maintainer's)

From #225's description, and `.github/workflows/release.yml`:

1. Merge #225 into `main`. A push to `main` builds binaries and `:dev` Docker images. It does not
   tag or publish: `create-tag-and-release`, `upload-binaries` and `publish-crate` only run when
   `check-release` sets `is_release`, which happens on a manual `workflow_dispatch`.
2. Wait for the `:dev` image of the merge commit.
3. In RustQC-benchmarks, run "Full-size test on Seqera Platform" against it and check it passes.
4. Trigger the Release workflow by hand. It builds every binary and Docker image, creates the
   `v1.0.0` tag and the GitHub release, and publishes to crates.io.

The agent's part here is to watch, and to look into any failure before the user asks:

```bash
gh event listen --resource https://github.com/seqeralabs/RustQC/pull/225 \
  --event com.github.pull_request.state.changed.v1
gh run list --repo seqeralabs/RustQC --branch main --limit 5
```

## Open, but not blocking 1.0

- **seqeralabs/RustQC#232** (`ewels`): v1 benchmark docs, changelog and output-accuracy pages. Its
  speed figures are the subject of #227, which is scheduled after the release. Phil's call whether
  it goes in first.
- **seqeralabs/RustQC#261** (draft, `rhassaine`): swap `serde_yaml_ng` for `serde-saphyr` to drop
  the unmaintained `unsafe-libyaml` (RUSTSEC-2024-0449). Valid configs read exactly as before. It
  is internal, so it can land in a 1.0.x. Phil's call.
- The external feature PRs by `BenjaminDEMAILLE` (#152–#164, #136), `edmundmiller` (#145) and
  `ewels` (#103) are not part of 1.0.

## After the tag: seqeralabs/RustQC#270 "Post-1.0 follow-ups"

#270 is the public parent list. Each item has its own issue, so a PR should say `Closes #N`, and the
box in #270 is ticked when it lands. **Ask the user before starting each one.**

- [ ] **#227**: rerun the GM12878 speed and memory figures on the release build, and update
  `README.md` and `docs/src/content/docs/rna/benchmark-details.mdx`. Use benchmark mode
  (RustQC-benchmarks#80), which runs the traditional tools and RustQC on the same machine.
  Optional footnote: the full-size check shards `tin.py` and `geneBody_coverage.py` over BED
  shards, which cuts their wall time but not their CPU time. Benchmark mode does not shard,
  because nf-core/rnaseq runs each as one process.
  - **Started 2026-12-16:** benchmark mode, 4 repeats per arm in parallel, on Google Batch
    (`n2d-highmem-16`, AMD Milan, local SSD, standard VMs), RustQC-benchmarks `9aec274`, RustQC
    `:dev` `sha256:0c7cc516…` (upstream `main` `09b8512`: the same Rust code as `release/v1.0.0`,
    which differs only in changelog, version and docs). Ask the user for the report location.
    The first attempt on `n2d-standard-16` failed: `RSEQC_TIN` asks for 72 GB.
  - The GM12878 REP1 BAM is aligned to **GRCh37** (iGenomes Ensembl 75 `genes.gtf`, 63,677
    genes), not GRCh38 as #227 says. State the build with the new figures.
- [ ] **#271**: add the gene_body fixture to the `--threads` invariance integration test (#257
  only uses `test.bam`). That fixture covers reads without qualities (#259), the shared TIN and
  geneBody pileup (#246) and the parallel merge (#250), which are the paths most likely to drift
  with the thread count. **Ready:** fork branch `rhassaine/RustQC:test/threads-gene-body-fixture`
  (`e376071`, says `Closes #271`); `cargo fmt --check`, clippy and `cargo test --release` passed
  on it. Only the PR is left.
- [ ] **#261**: the YAML swap above.
- [ ] **RustQC-benchmarks#85**: move the release-regression baseline from v0.2.1 to v1.0.0. Most
  `accepted_differences` entries describe 1.0 changes and can go. **Drafted:** fork branch
  `rhassaine/RustQC-benchmarks:feat/baseline-v1.0.0` (`bb9b6ab`, on top of the #86 branch below):
  `baseline_image: ghcr.io/seqeralabs/rustqc:v1.0.0`, `accepted_differences: []`. It cannot run
  until the v1.0.0 image exists. An empty list is safe: `selfCheck` then tries no file and passes.
  But `assertBaselineVersion` fails if the current and baseline runs use the same binary, so CI
  must keep testing `:dev` (see RustQC-benchmarks `RELEASE-1.0.0-FINDINGS.md`, item 2).
- [ ] **RustQC-benchmarks#86**: test strength, part 2. Option coverage for `--tools`,
  `--flat-output`, a config file, several BAMs and `--biotype-attribute`; narrow each
  `accepted_differences` entry to the lines it accepts; stop skipping the junction_annotation
  files under `chromosome_mapping` now that #265 has merged. **Use the fork branch
  `rhassaine/RustQC-benchmarks:feat/test-strength-2-rebased`** (`30436cb`), which is
  `feat/test-strength-2` rebased onto `main` (`9aec274`), with the #266 preseq entry narrowed to
  the value rows. Fork CI (`test_mode=all`) passed on it. Best done together with #85.

Cleanup after the tag (ask first): the cloud-storage run cache from the full-size runs is kept
until v1.0.0 is tagged, then can go. Ask the user where it is.

## Rules learned on this project

- **No emulation code.** Phil rejects vendored ports whose only gain is last-digit or tie-order
  parity with an upstream tool. Match upstream where it is a real behaviour difference; explain
  rounding-level differences instead of porting libm or sort internals.
- **Never push the fork's `main`.** Pushing `main` on a fork runs its push-to-`main` workflows.
  Release and docs deploy are disabled on `rhassaine/RustQC`, but CI and some fork-only `tmp - …`
  image workflows are active. Other branches are safe: CI runs on pushes to `main` and on PRs only.
- **Throttle local builds.** At most 6 cargo jobs (`-j 6`), under `nice -n 10`, Docker with
  `--cpus 4`, and never two heavy builds at once. Release builds use LTO and are slow.
- **Heavy jobs go to the user's GKE cluster** (ask the user for its name and scheduling settings),
  and full Nextflow pipelines go to Google Batch, not one local-executor pod.
- **Benchmarks:** repeats run in parallel pods, each with its own alternated set, not in one long
  sequential pod.
- **Build the design the user states.** Raise alternatives before coding; never swap silently.
- **Output fidelity rules** are in `CLAUDE.md`: never hand-edit `tests/expected/`, keep R-style
  float formatting for dupRadar, keep `rna/rng.rs` for preseq, keep `merge()` order-independent.
- **Before a PR:** `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`,
  `cargo test --release`, and `cargo check` on the MSRV (Rust 1.99).

## Local checkout state (`~/repos/RustQC`)

- Remotes: `origin` = `rhassaine/RustQC` (the fork), `upstream` = `seqeralabs/RustQC`.
- Local `main` and the fork's `main` are at `dee87a1`, 92 commits behind upstream `main`. A
  fast-forward (`git merge --ff-only upstream/main`) is clean; the user has not yet said yes.
- About 85 local branches and 69 worktrees are left from the parity, perf and fuzz work. 62
  worktrees point at scratchpad directories that no longer exist (`git worktree prune` would drop
  just their entries). Several branches are superseded (`-v2`/`-v3`, `slim/*`), fork-only image
  branches (`tmp/*`), or abandoned (`wip/shared-pileup-pass`). Delete nothing without asking.
- The fuzz targets survive only on local branch `fuzz-work`. Whether to propose them for the repo
  is an open question for the user, as is reporting to noodles that `read_record` resizes its
  buffer to a corrupt `block_size` (up to 4 GiB): slow, not a hang, and not a RustQC bug.
