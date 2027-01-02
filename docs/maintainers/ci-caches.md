# CI caches

This repository's workflows share one GitHub Actions cache, and it has a size
limit. This page covers what's in the cache, who saves and restores each entry,
why the cache kept going over the limit around January 1, 2027, and the rules
and cleanup that keep it under now. It also explains how to add a cache without
breaking them.

Numbers marked _measured_ come from the Actions cache API
(`repos/githubnext/projections/actions/caches`) and from the log of a pruning
script that ran while the fixes were in review. Its log covers 07:05 UTC on
January 1 to 15:35 UTC on January 2. Numbers marked _estimate_ are worked out
from those.

## The budget

- **10 GB.** GitHub limits a repository's caches to 10 GB by default. An admin
  can raise the limit, but storage past 10 GB is billed; this repository uses
  the default. When a save pushes the total over the limit, GitHub keeps the new
  cache and evicts the least recently accessed ones until the total is back
  under. It also deletes any cache nobody has restored for 7 days
  ([GitHub's limits](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching#usage-limits-and-eviction-policy)).
- **Scope.** A run restores caches saved on its own ref and on the default
  branch (and, for a pull request, on its base). A pull request's run saves
  under `refs/pull/<number>/merge`, so only that pull request's later runs can
  restore what it saved. Main's runs and other pull requests never see it
  ([access restrictions](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching#restrictions-for-accessing-a-cache)).
- **Eviction ignores value.** It goes by last access, so a pull request's npm
  cache saved a minute ago outlives main's Windows build cache if that was last
  restored an hour ago. Every run restores main's caches; a pull request's cache
  serves only its own reruns. Yet both count against the same 10 GB.

## What's cached

Sizes are one entry of each, _measured_ on January 2. "On main" means saved by a
`push` to main, or by the schedule on main.

| Cache                           | Key, without its hashes                                | Saved by                                                                                                                                            | Restored by                                                                      | Size                                   |
| ------------------------------- | ------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------- |
| Rust suites, Linux              | `v0-rust-rust-public-product-Linux-x64`                | `public-product`'s Rust parts on main ([`check`](../../.github/actions/check/action.yml), `save-if` main)                                           | the same jobs on pull requests                                                   | 2.17 GB                                |
| Rust build, Linux               | `v0-rust-build-public-product-Linux-x64`               | `public-product`'s other parts on main                                                                                                              | the same jobs on pull requests; `copilot-setup-steps.yml`, with `save-if: false` | 1.89 GB                                |
| Rust, macOS                     | `v0-rust-{rust,build}-public-product-Darwin-arm64`     | `public-product` on macOS, on main                                                                                                                  | the same jobs on pull requests                                                   | 0.75 and 0.48 GB                       |
| Rust, renderer coverage         | `v0-rust-build-renderer-coverage-Linux-x64`            | `renderer-coverage` on main, when the plan runs it ([`renderer-coverage`](../../.github/actions/renderer-coverage/action.yml), `save-if` main)      | the same job on pull requests                                                    | none saved on January 2                |
| Rust, Windows                   | `v0-rust-windows-test-…`, `v0-rust-windows-build-…`    | `windows` (test), and `windows-node` and `windows-integration` (build), on main ([`windows-build`](../../.github/actions/windows-build/action.yml)) | the same jobs on pull requests                                                   | 0.67 and 0.57 GB                       |
| npm                             | `node-cache-<OS>-<arch>-npm`                           | `actions/setup-node`'s `cache: npm`, off pull requests ([`node`](../../.github/actions/node/action.yml))                                            | `actions/cache/restore` on pull requests                                         | 0.15 GB per OS                         |
| NuGet                           | `dotnet-cache-<OS>`                                    | `actions/setup-dotnet`'s `cache`, off pull requests ([`dotnet`](../../.github/actions/dotnet/action.yml))                                           | `actions/cache/restore` on pull requests                                         | 0.07 GB                                |
| Gradle                          | `gradle-*`                                             | `gradle/actions/setup-gradle` in `check`, on main: its own default is read-only away from the default branch                                        | the same jobs on pull requests                                                   | 0.2 GB in all                          |
| Upgrade test's release          | `projections-upgrade-<OS>-<arch>`                      | `check`'s upgrade part, off pull requests                                                                                                           | `actions/cache/restore` on pull requests                                         | 0.02 GB                                |
| Verus                           | `verus-<OS>-<arch>-<release>`                          | [`verus`](../../.github/actions/verus/action.yml), off pull requests                                                                                | `actions/cache/restore` on pull requests                                         | 0.03 GB                                |
| dollarlint's schemas            | `dollarlint-schemas-<day>`                             | [`dollarlint`](../../.github/actions/dollarlint/action.yml), off pull requests                                                                      | `actions/cache/restore` on pull requests                                         | under 0.01 GB                          |
| CodeQL's overlay base databases | `codeql-overlay-base-database-…-<language>-…-<commit>` | CodeQL default setup, on every push to main                                                                                                         | CodeQL on pull requests                                                          | 0.6 GB for JavaScript, 0.76 GB for all |
| CodeQL's dependency caches      | `codeql-dependencies-1-Linux-<language>`               | CodeQL default setup, on main **and on every pull request**                                                                                         | CodeQL                                                                           | 0.17 GB Go, 0.07 GB Java               |

A run on current main restores the newest entry of each family. A run whose key
matches an older generation exactly restores that one instead: a pull request on
an older base, or main after a lockfile is reverted. Main's newest set is 7.5 GB
in 34 entries (_measured_ at 15:45 UTC on January 2), or about 8.3 GB when the
macOS Rust suites' cache is also present (_estimate_). The two Linux Rust caches
take more than half of it.

## What pushed it over

The cache went past 10 GB again and again on January 1 and 2. The highest
reading the pruning script saw was 12.4 GB (_measured_). There were three
sources:

1. **Pull request runs saving caches.** Every pull request run saved its own npm
   cache on three operating systems, and its own NuGet, upgrade and Verus
   caches. None of them would ever be restored by anyone else. Over the 32
   logged hours, the script deleted 198 GB of pull request caches in 1,699
   entries (_measured_). npm was 129 GB of that, NuGet 10 GB, the upgrade cache
   3.7 GB and Verus 3.3 GB. Saves peaked at 19 GB in one hour on the afternoon
   of January 1, and ran at 0.4 to 3.5 GB an hour overnight (_measured_; each is
   a floor, since the script deleted pull request caches only while usage was
   over 9 GB).
2. **CodeQL's default setup.** It saves its dependency caches on every pull
   request: 36.5 GB of Go and 16.6 GB of Java in those hours (_measured_).
   Default setup has no setting to restore main's dependency cache without
   saving its own. Only advanced setup, a workflow of our own, has one
   (`dependency-caching`). It also saves a new overlay base database on every
   push to main, and 51 GB of those were superseded in the same hours
   (_measured_).
3. **Main's superseded generations.** rust-cache writes a new key whenever the
   lockfile, the toolchain or the job's environment changes, about 4 GB for the
   two Linux caches. Nothing deleted the old one, so each such merge left about
   4 GB behind until eviction took it. 57 GB of superseded Linux Rust caches
   went in those hours (_measured_).

Eviction then took main's caches, the ones that matter. On January 1 it took the
Windows build cache, and 8 of 24 pull request builds in `windows-integration`
ran into the step's 25-minute limit building from nothing
([flaky tests](flaky-tests.md)).

## What keeps it under

- **Pull requests restore and never save.** #2171 made npm restore-only on pull
  requests, #2245 NuGet, and #2275 the upgrade, Verus and dollarlint caches. The
  Rust caches already saved only on main (`save-if`). A cache a pull request run
  saves is of no use to any later run but its own reruns, since every pull
  request restores main's.
- **The check.** `npm run check:workflow-caches` (a `tools check --fast` gate)
  fails any job a pull request runs that can save a cache, including jobs in the
  composite actions and reusable workflows it reaches. A cache step there is
  `actions/cache/restore`, or saves only behind an `if` (or an input) that keeps
  it off pull requests. [Linting](linting.md#workflows) lists what it accepts.
  The same check keeps caches out of credentialed jobs
  ([privileged jobs](privileged-jobs.md)).
- **The cleanup.** Every 15 minutes, `pull-request-caches.yml` deletes every
  cache under `refs/pull/*`. Those come from workflows that predate the rule,
  such as a stacked pull request whose base is older than #2171, and from
  CodeQL. It also deletes main's superseded generations, keeping each family's
  newest entry and the one used last (`tools/scripts/cache-families.mjs`, from
  #2245). A key it doesn't recognize is never deleted.
- **One Rust cache, not two.** `copilot-setup-steps.yml` restores
  `public-product`'s Linux build cache (`shared-key: build-public-product`,
  `save-if: false`) instead of keeping its own 0.45 GB copy (#2245).

With these, the cache should hold main's newest set, 7.5 to 8.3 GB (_estimate_,
from the table). The cleanup also keeps a family's most recently used entry when
that isn't its newest, so an older generation a run restored last stays too: up
to about 2 GB more for one Linux Rust family (_estimate_), until a run restores
the newest again. Between cleanups, it also holds what the last 15 minutes
saved: up to about 4 GB after a merge that changes `Cargo.lock` (_estimate_),
and the CodeQL dependency caches of that quarter hour's pull request runs, about
0.25 GB each. A merge that changes `Cargo.lock` can still take the total over 10
GB until the next cleanup. Eviction then takes whatever was used least recently,
usually an older generation or a pull request's cache, but not always.

## Adding a cache

1. **Save on main, restore on pull requests.** Use `actions/cache` with
   `if: github.event_name != 'pull_request'` beside `actions/cache/restore` with
   `if: github.event_name == 'pull_request'`. For rust-cache, set
   `save-if: ${{ github.ref == 'refs/heads/main' }}`. For a setup action, turn
   its cache on only off pull requests, and explicitly turn off any cache it
   saves by default (`package-manager-cache: false` for `actions/setup-node`).
   The `dotnet`, `node` and `verus` actions are examples to copy.
2. **Nothing in a credentialed job.** A job that holds credentials restores no
   cache, and sets each setup action's caching off explicitly.
3. **Name its family.** If its key changes per lockfile, toolchain or commit,
   add its shape to `FAMILIES` in `tools/scripts/cache-families.mjs`, with a
   test, so the cleanup deletes its superseded generations. Without that, each
   old generation stays until eviction, and eviction may take main's newest
   caches first.
4. **Fit the budget.** Add the new entry's size, once per operating system it
   runs on, to main's newest set above. If the total leaves less than about 1.5
   GB for the 15 minutes between cleanups, make room first: share a key, as
   `copilot-setup-steps.yml` shares `public-product`'s, rather than save a
   second copy.
5. **Run the check.** `npm run check:workflow-caches`.

## The local pruner

While these changes were in review, a script on a maintainer's machine called
the cache API every 3 minutes, on January 1 and 2. It deleted superseded
generations on main and, whenever usage was over 9 GB, pull request caches. It
was a stopgap, not part of this design: nothing in the repository runs it. It
stopped at 16:00 UTC on January 2, once the 15-minute cleanup from #2275 had run
on main (at 15:57 UTC) and usage was 7.96 GB. If usage climbs past 9 GB again,
find the source and fix it in the workflows rather than start a pruner. Its log
is where the _measured_ hourly figures above come from.

## Next

- CodeQL's pull request saves stay until advanced setup replaces default setup,
  with `dependency-caching: restore` on pull requests. That means the repository
  keeps its own CodeQL workflow, which is the owner's call. Until then, the
  cleanup deletes those saves within 15 minutes.
- GitHub's `cache-mode` key sets a job's cache access with a scoped token, so a
  job with `read` can't save at all, whatever its steps say
  ([`cache-mode`](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#cache-mode)).
  Its docs show only literal values. If it takes an expression, so that one
  workflow could be `read` on pull requests and `write` on main, it would
  enforce the first rule at the token rather than step by step. That hasn't been
  tried.
