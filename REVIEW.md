# Technical review: daily-pulse (pre-release)

**Reviewed:** [`themikemoniker/daily-pulse`](https://github.com/themikemoniker/daily-pulse) at commit [`98235a5`](https://github.com/themikemoniker/daily-pulse/tree/98235a5). Python 3.11+, standard library only at runtime, pytest for tests. Sources: YouTube (yt-dlp), GitHub (REST), Instagram (external CLI), X (deferred). Output: notes, a digest (markdown and HTML) and a static site published to `gh-pages`.
**Format:** the seven-section format of [`rn-review-sample`](https://github.com/Blankiparty/rn-review-sample). The CI section follows the [`pour-ledger-demo`](https://github.com/Blankiparty/pour-ledger-demo) workflow.

## How this review was done

- I read all of `daily_pulse/`, `scripts/`, `config/`, the README, `docs/agents/afk.md` and the CI workflow.
- **I did not run the test suite.** The sandbox for this session refused every `pytest` command (it needs approval, and this session cannot ask). So no claim below depends on a test run.
- Every finding below comes from reading the code. If I could not confirm something from the code, it is not here.
- The digest output format, the rubric and the scoring are out of scope. I changed none of them.

---

## 1. What works

- **Source isolation.** Each adapter runs inside its own `try`. One failing source cannot hide the others. State errors stop the run but keep the partial result ([runner.py L97-L143](https://github.com/themikemoniker/daily-pulse/blob/98235a5/daily_pulse/runner.py#L97-L143), [L184-L211](https://github.com/themikemoniker/daily-pulse/blob/98235a5/daily_pulse/runner.py#L184-L211)).
- **No lost items.** An item is marked processed only after its note is on disk. The item is checked for serialisation first ([runner.py L125-L141](https://github.com/themikemoniker/daily-pulse/blob/98235a5/daily_pulse/runner.py#L125-L141)).
- **Safe state files.** Writes are atomic (temp file, `fsync`, `os.replace`). A damaged state file raises `StateError` instead of silently resetting and reprocessing everything ([state.py L15-L63](https://github.com/themikemoniker/daily-pulse/blob/98235a5/daily_pulse/state.py#L15-L63)).
- **Hardened `claude -p` calls.** No tools, no skills, no MCP, no saved session, an empty scratch directory, and the whole process group is killed on timeout ([claude.py L26-L64](https://github.com/themikemoniker/daily-pulse/blob/98235a5/daily_pulse/claude.py#L26-L64)). Untrusted item text goes in on stdin.
- **Strict reply validation.** A rating needs an integer 1-10, a known verdict and well-formed beats. A bad reply is retried once, then the item is left unrated ([summarizer.py L58-L100](https://github.com/themikemoniker/daily-pulse/blob/98235a5/daily_pulse/summarizer.py#L58-L100)).
- **Quote guard.** A run of 40+ copied words is cut. Quoted words share one budget under 50. Matching ignores case, zero-width characters and caption markup ([quoteguard.py](https://github.com/themikemoniker/daily-pulse/blob/98235a5/daily_pulse/quoteguard.py)).
- **Publish gate.** `check_site` refuses symlinks, dotfiles, unknown file types, a site that overlaps `data/`, and known secret patterns. It also refuses any value of a secret-looking environment variable ([publish.py L38-L67](https://github.com/themikemoniker/daily-pulse/blob/98235a5/daily_pulse/publish.py#L38-L67)). Git never prompts.
- **HTML safety.** The site and digest escape all text. Links must be absolute `http(s)` ([digest.py L159-L165](https://github.com/themikemoniker/daily-pulse/blob/98235a5/daily_pulse/digest.py#L159-L165), [site.py L70-L101](https://github.com/themikemoniker/daily-pulse/blob/98235a5/daily_pulse/site.py#L70-L101)).
- **Token handling.** The GitHub token goes only in the `Authorization` header. A redirect to another host drops it. A borrowed `gh` login is held in memory only ([github.py L55-L62](https://github.com/themikemoniker/daily-pulse/blob/98235a5/daily_pulse/adapters/github.py#L55-L62), [L75-L150](https://github.com/themikemoniker/daily-pulse/blob/98235a5/daily_pulse/adapters/github.py#L75-L150)).
- **Reruns are safe.** A run lock (`flock`) stops overlap, and the kernel drops it when the process dies ([lock.py](https://github.com/themikemoniker/daily-pulse/blob/98235a5/daily_pulse/lock.py)). Digest and site builds give identical files on a rerun.
- **A large test suite** of 25 test files, with recorded fixtures and a fake `claude`, and an end-to-end test ([tests/test_e2e.py](https://github.com/themikemoniker/daily-pulse/blob/98235a5/tests/test_e2e.py)). I did not run it (see above).

## 2. What's broken or incomplete

- **The YouTube pacing setting does not do what the README says.** See bug 1.
- **A non-UTF-8 config file crashes with a traceback** instead of a one-line error. See bug 2.
- **Publish errors name the wrong git command.** See bug 3.
- **The README contradicts itself** about whether GitHub and Instagram reach the digest. See bug 4.
- **X is stored but can never run, and the tooling says otherwise.** See bug 5.
- **CI is one job on one Python version** with no timeout, no permissions block and no aggregator job. See section 5.

## 3. Top bugs

| # | Bug | Where | Impact |
|---|---|---|---|
| 1 | `pace_seconds` is lost between videos. `YouTubeAdapter._yt` returns `self._client or make_client(...)`. In production `_client` is `None`, so every call builds a new `ProcessYtDlp`. The pause is only applied when that client's own `_calls` counter is above 0. So the first yt-dlp call of each video (and the first call after listing) is never paced. The 429 backoff still works. | [youtube.py L328-L329](https://github.com/themikemoniker/daily-pulse/blob/98235a5/daily_pulse/adapters/youtube.py#L328-L329), [L384](https://github.com/themikemoniker/daily-pulse/blob/98235a5/daily_pulse/adapters/youtube.py#L384), [L647](https://github.com/themikemoniker/daily-pulse/blob/98235a5/daily_pulse/adapters/youtube.py#L647), [L160-L162](https://github.com/themikemoniker/daily-pulse/blob/98235a5/daily_pulse/adapters/youtube.py#L160-L162) | Medium |
| 2 | A config that is not valid text crashes `daily-pulse` with a traceback. `load_config` reads with `path.read_text()` (locale encoding, no handler). `main` catches only `OSError`, `TOMLDecodeError` and `ConfigError`. `UnicodeDecodeError` is none of these. | [config.py L92](https://github.com/themikemoniker/daily-pulse/blob/98235a5/daily_pulse/config.py#L92), [cli.py L116-L119](https://github.com/themikemoniker/daily-pulse/blob/98235a5/daily_pulse/cli.py#L116-L119) | Low |
| 3 | A failed `commit-tree` reports `git -c failed: ...`. `_git` names the command from `args[0]`, and the commit call passes `-c user.name=... -c user.email=...` first. | [publish.py L78](https://github.com/themikemoniker/daily-pulse/blob/98235a5/daily_pulse/publish.py#L78), [L82](https://github.com/themikemoniker/daily-pulse/blob/98235a5/daily_pulse/publish.py#L82), [L102-L103](https://github.com/themikemoniker/daily-pulse/blob/98235a5/daily_pulse/publish.py#L102-L103) | Low |
| 4 | The README is stale. The intro says the runner does not rate or note GitHub and Instagram items, so they "do not reach the digest or the site". Two other lines say the runner calls the note writer for YouTube only. The code and the "Rating and notes" section say the opposite (`rated_by_runner = True`). | [README L9-L11](https://github.com/themikemoniker/daily-pulse/blob/98235a5/README.md#L9-L11), [L96](https://github.com/themikemoniker/daily-pulse/blob/98235a5/README.md#L96), [L127](https://github.com/themikemoniker/daily-pulse/blob/98235a5/README.md#L127); [github.py L175](https://github.com/themikemoniker/daily-pulse/blob/98235a5/daily_pulse/adapters/github.py#L175), [instagram.py L55](https://github.com/themikemoniker/daily-pulse/blob/98235a5/daily_pulse/adapters/instagram.py#L55), [runner.py L128-L129](https://github.com/themikemoniker/daily-pulse/blob/98235a5/daily_pulse/runner.py#L128-L129) | Low |
| 5 | `watch add` tells the user "X stays off until it is enabled". But the X adapter returns `deferred` on every run, whatever `enabled` says, and the shipped config already has `enabled = true`. The stored X names also go to `usernames` (watchlist) while the shipped config and README use `handles`. Nothing reads either key. | [watchlist.py L25](https://github.com/themikemoniker/daily-pulse/blob/98235a5/daily_pulse/watchlist.py#L25), [L22](https://github.com/themikemoniker/daily-pulse/blob/98235a5/daily_pulse/watchlist.py#L22), [x.py L13-L14](https://github.com/themikemoniker/daily-pulse/blob/98235a5/daily_pulse/adapters/x.py#L13-L14), [daily-pulse.toml L41-L43](https://github.com/themikemoniker/daily-pulse/blob/98235a5/config/daily-pulse.toml#L41-L43) | Low |

## 4. Security, performance and architecture concerns

**Security**
- **Unvalidated names reach the GitHub URL with the token attached.** `watch_accounts` and `watch_repos` from the main config are put into the request path as they are. Only the watchlist command validates them. The host is fixed to `api.github.com`, and the call is a `GET`, so the risk is small. A stray `?` or `/` would still change which endpoint the token is sent to ([github.py L256](https://github.com/themikemoniker/daily-pulse/blob/98235a5/daily_pulse/adapters/github.py#L256), [L368](https://github.com/themikemoniker/daily-pulse/blob/98235a5/daily_pulse/adapters/github.py#L368), [L419](https://github.com/themikemoniker/daily-pulse/blob/98235a5/daily_pulse/adapters/github.py#L419)).
- **The shipped config borrows the operator's `gh` login.** It is a broad credential. The code handles it well (memory only, host-pinned, dropped on 401), but the default is on ([daily-pulse.toml L58](https://github.com/themikemoniker/daily-pulse/blob/98235a5/config/daily-pulse.toml#L58)). A fine-grained read-only token in `GITHUB_TOKEN` would be safer.
- **The secret scan is pattern-based.** It knows six token formats and the values of environment variables whose names look secret. A secret in another format and not in the environment would pass ([publish.py L23-L27](https://github.com/themikemoniker/daily-pulse/blob/98235a5/daily_pulse/publish.py#L23-L27)). The site only holds model-written text, so the exposure is low.
- **`publish` force-pushes** a single orphan commit to `gh-pages`. This is intended and documented. Anyone who can change the remote URL or the branch name controls what is overwritten ([publish.py L104](https://github.com/themikemoniker/daily-pulse/blob/98235a5/daily_pulse/publish.py#L104)).

**Performance**
- **`processed.json` only grows, and each item rewrites all of it.** `mark_processed` flushes the whole list with an `fsync` per call, and nothing prunes it. GitHub ids include a date (`push:`, `stars:`), so the list grows every day. It is fine for months, but the cost per item rises over time ([state.py L88-L102](https://github.com/themikemoniker/daily-pulse/blob/98235a5/daily_pulse/state.py#L88-L102)).
- **Triage chunking uses `list.pop(0)`** in a loop, which is quadratic. It is harmless at 40-250 items ([quality.py L173-L177](https://github.com/themikemoniker/daily-pulse/blob/98235a5/daily_pulse/quality.py#L173-L177)).
- **yt-dlp runs one video at a time** with a 3 s pause. That is deliberate (429 protection), so a long backlog takes many runs.

**Architecture**
- **Test detection in production code.** `_urlopen` checks `urllib.request.urlopen.__module__` so tests can patch it. An injected transport already exists (`GitHubAdapter(transport=...)`), so this check can go ([github.py L68-L72](https://github.com/themikemoniker/daily-pulse/blob/98235a5/daily_pulse/adapters/github.py#L68-L72)).
- **The adapter registry is a module-level singleton.** `register_builtin` uses `setdefault`, so adapters (and their per-run fields such as `_halted`) live as long as the process. This is fine for a cron command. It is a trap for tests and for any long-lived caller ([registry.py L6-L26](https://github.com/themikemoniker/daily-pulse/blob/98235a5/daily_pulse/adapters/registry.py#L6-L26)).
- **Config validation is split.** The `[quality]` table is checked in `config.py`. Each `[sources.*]` table is checked later, inside its adapter, so a typo shows up as a failed source at run time and not at load time.

## 5. What's needed before the next release

1. Fix bug 1 (pacing), so the 429 protection works as documented. Add a test that two `info` calls in different videos are separated by `pace_seconds`.
2. Fix the README (bug 4) and the X messages (bug 5), so the docs match the code.
3. Make config load errors one-line messages (bug 2).
4. CI: add `permissions`, a `timeout-minutes`, `concurrency` and a `ci-ok` aggregator job, and mark `ci ok` as the required check. (This branch does that.) Also run the tests on Python 3.11, the lowest supported version. CI only runs 3.12 today ([ci.yml](https://github.com/themikemoniker/daily-pulse/blob/98235a5/.github/workflows/ci.yml)).
5. Add a lint step (for example `ruff`) as a dev dependency. There is no lint or type check today ([pyproject.toml L11-L12](https://github.com/themikemoniker/daily-pulse/blob/98235a5/pyproject.toml#L11-L12)).
6. Pin GitHub Actions by commit SHA, or at least review them on a schedule.
7. Decide how `processed.json` is pruned or compacted.

## 6. Prioritised repair plan

1. **Make the docs true.** Fix README L9-L11, L96, L127, the `handles`/`usernames` mismatch and the "stays off" message. No behaviour change. Small and safe.
2. **Fix pacing (bug 1).** Keep one yt-dlp client per run: create it in `list_new`, reuse it in `_fetch`. Keep the injected `client` working for tests. Add the pacing test first.
3. **Harden config loading (bugs 2 and 3).** Read as UTF-8, catch `UnicodeDecodeError`, and name the git command correctly. One test each.
4. **Validate `watch_accounts` and `watch_repos` at load time** with the same patterns the watchlist already uses.
5. **CI and tooling:** 3.11 in the matrix, lint, pinned actions, required check `ci ok`.
6. **State growth:** prune `processed.json` for ids older than a set age, or switch to an append-only log.
7. **Remove the `urlopen.__module__` check** and let tests inject the transport.

## 7. Proposed fixed-price-style milestones

These are scopes and "done when" lines only. There are no prices because this is the owner's own repo.

| Milestone | Done when |
|---|---|
| M1: Docs match the code | README, `watchlist.INERT` and the sample config agree with the adapters. No code behaviour changes. |
| M2: Correctness | Bugs 1-3 fixed, each with a test that fails before the fix. A fake-clock test shows `pace_seconds` between videos. |
| M3: Input checks | Source tables are validated at load time. A bad account name fails the config load with a one-line message. |
| M4: CI and release gate | Tests run on 3.11 and 3.12 and a lint step passes. `ci ok` is the only required check. Actions are pinned. |
| M5: State housekeeping (optional) | `processed.json` has a size bound and a test that proves old ids are pruned without reprocessing recent items. |

## Not fixed in this branch

I did not change any code in `daily_pulse/`. I could not run the tests in this session, and the rules say a fix needs a passing test. The bugs above are all small, but none of them is something I can prove safe without a test run. Bug 1 also changes how the real yt-dlp client is created, so it needs a real run to check. This branch adds only this review and the CI hardening.
