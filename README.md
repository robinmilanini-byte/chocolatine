# Infinite Calc

A calculator evaluating expressions on integers of any size, written twice. It handles any number of operations (`+`, `-`, `*`, `/`, `%`, `^`), the usual priorities, parentheses and unary minus.

| Folder | Version | Stack |
| --- | --- | --- |
| [`cli/`](cli) | Command line | C, Makefile, Clang, Criterion, gcovr, clang-tidy |
| [`gui/`](gui) | Web page | TypeScript, React, Vite, Vitest, ESLint |

Both versions share the same use case and the same algorithms (numbers are decimal strings, no native big integers).

> [!WARNING]
> This code base is **not in a good state**. Your workflow is expected to catch it.

## CLI version (`cli/`)

Requirements: `clang`, `make`, `libcriterion-dev`, `gcovr`, `llvm` (for `llvm-cov`), `libclang-rt-dev`, `clang-tidy`.

| Command | Purpose |
| --- | --- |
| `make` | Build the `infinite_calc` executable |
| `make tests_run` | Build and run the unit tests |
| `make coverage` | Print the coverage report of the last `make tests_run` |
| `make lint` | Check the code quality with `clang-tidy` |
| `make clean` / `make fclean` / `make re` | Usual cleaning rules |

Usage:

```sh
./infinite_calc "(2 + 3) * 4 - 10 / 3"
./infinite_calc 123456789123456789 x 987654321987654321 + 1
```

The arguments are joined with spaces, so the expression can be quoted as a whole or not. Quote it when it contains `*` or parentheses, as the shell interprets them; `x` can be used instead of `*`.
`/` is the integer division, truncated toward zero, and `%` its remainder (same sign as the dividend). `^` is the power: it has the highest priority and is right associative (`2 ^ 3 ^ 2` is `2 ^ 9`, `-2 ^ 2` is `-4`); negative exponents are rejected.
The program exits with `84` on error (invalid expression, division by zero, negative exponent).

## GUI version (`gui/`)

Requirements: Node.js 24 (LTS).

| Command | Purpose |
| --- | --- |
| `npm ci` | Install the dependencies from `package-lock.json` |
| `npm run build` | Type-check and build the site into `dist/` |
| `npm test` | Run the unit tests |
| `npm run coverage` | Run the unit tests and print the coverage report |
| `npm run lint` | Check the code quality with ESLint |
| `npm run dev` | Start a local server to use the calculator |
<!-- ====================================================================== -->
<!--  The section below documents the Continuous Integration pipeline.      -->
<!--  Everything above this line is the application documentation provided   -->
<!--  with the project; everything below was added for the Chocolatine       -->
<!--  project (GitHub Actions pipeline + mirroring).                         -->
<!-- ====================================================================== -->

---

# Continuous Integration — part 1: first iteration (historical)

> **Kept for the record.** This describes the first pipeline: a forked mirror
> action, SSH secrets, one job per version. Part 2 below supersedes it: read
> that one for the pipeline as it runs today.

Every push to this repository is validated by **GitHub Actions**. Only code that passes
every check is mirrored to
[`chocolatine-mirror`](https://github.com/robinmilanini-byte/chocolatine-mirror), the
production-ready copy. The pipeline lives in
[`.github/workflows/ci.yml`](.github/workflows/ci.yml).

> [!NOTE]
> `chocolatine-mirror` is **private, so the link above only resolves for its owner**:
> the repository is not publicly available. It exists for a single reason: it receives
> **only** the code that passed every check, so the copy it holds always builds and runs
> without a single error. Guaranteeing that is exactly why this CI was created — nothing
> reaches the mirror unless the whole pipeline is green.

## Pipeline at a glance

```
push ──┬─▶ cli-checks (build → tests → lint)  ──┐
       └─▶ gui-checks (build → tests → lint)  ──┴─▶ mirror ─▶ chocolatine-mirror
```

* `cli-checks` and `gui-checks` run **in parallel**: they are independent, so running them
  side by side halves the feedback time.
* `mirror` only starts when **both** checks succeed (`needs: [cli-checks, gui-checks]`).
  If one fails, the job is skipped and the mirror never receives broken code.

## What is checked, per version

| Version | Build | Tests | Lint |
| --- | --- | --- | --- |
| CLI | `make` | `make tests_run` (Criterion) | `make lint` (clang-tidy) |
| GUI | `npm run build` (`tsc -b` + `vite build`) | `npm test` (Vitest) | `npm run lint` (ESLint) |

Steps run in that order inside each job: a build failure stops the job before wasting time
on tests, and tests stop it before linting code that does not even run.

## Jobs

### `cli-checks`

Runs on `ubuntu-24.04` and installs the toolchain through `apt` (`clang`, `make`,
`libcriterion-dev`, `gcovr`, `clang-tidy`, `llvm`, `libclang-rt-dev`). Only `clang`,
`make` and `clang-tidy` ship with the runner image: Criterion and gcovr are genuine
requirements, which is why the installation step exists.

All `run:` steps inherit `defaults.run.working-directory: cli`, so the Makefile is found
without repeating the path on every step.

### `gui-checks`

Runs **inside the `node:24.22.3` container** instead of installing Node.js on the runner.
The application targets Node 24, while the runner image ships Node 22 by default, and
`actions/setup-node` is not allowed here (only `actions/checkout`, `actions/cache` and the
mirroring action may be used). The image tag pins an exact version, which keeps the
pipeline reproducible.

### `mirror`

* `needs: [cli-checks, gui-checks]` — mirrors only validated code.
* `if: github.repository == 'robinmilanini-byte/chocolatine'` — the workflow file is
  mirrored along with the code, so without this guard it would run again inside
  `chocolatine-mirror` and try to mirror without the SSH secret.
* `fetch-depth: 0` on the checkout — a default checkout is shallow (one commit), and a
  shallow repository cannot be pushed with all its refs: the server rejects the push with
  `did not receive expected object`.
* The action used is **`yesolutions/mirror-action`**, pinned to `1708f16c` (v0.7.0). The
  `GIT_SSH_COMMAND` env below works around a known bug: inside the container the home
  directory used by ssh is not `$HOME` (`/github/home`), so ssh read an empty
  `known_hosts` and failed with `Host key verification failed`. Pointing `-i` and
  `UserKnownHostsFile` at `${HOME}/.ssh/...` explicitly needs no other change.

## Required secrets

Defined in *Settings → Secrets and variables → Actions* of the **source** repository. No
sensitive value is stored in the repository.

| Secret | Content |
| --- | --- |
| `GIT_SSH_PRIVATE_KEY` | private SSH key of the mirroring key pair (no passphrase) |
| `GIT_SSH_KNOWN_HOSTS` | `ssh-keyscan -t ed25519 github.com` output |

```sh
# one-time setup
ssh-keygen -t ed25519 -f ~/.ssh/chocolatine_mirror -C "chocolatine mirror" -N ""
gh repo deploy-key add ~/.ssh/chocolatine_mirror.pub --allow-write \
  --title "chocolatine mirror (CI)" -R robinmilanini-byte/chocolatine-mirror
gh secret set GIT_SSH_PRIVATE_KEY < ~/.ssh/chocolatine_mirror \
  -R robinmilanini-byte/chocolatine
ssh-keyscan -t ed25519 github.com 2>/dev/null \
  | gh secret set GIT_SSH_KNOWN_HOSTS -R robinmilanini-byte/chocolatine
```

`GIT_SSH_KNOWN_HOSTS` is preferred over disabling host verification: the mirror keeps
proving it talks to GitHub, not to whatever answers on port 22.

## Design decisions

1. **`ubuntu-24.04` instead of `ubuntu-latest`** — `ubuntu-latest` currently means the
   26.04 image transition announced by the runner-images project; a floating label would
   break the pipeline without any commit.
2. **Actions pinned by major tag** (`actions/checkout@v7`) — readable and maintained by
   GitHub. Pinning by commit SHA would be stronger supply-chain hygiene; it is the next
   step for a production pipeline.
3. **No `actions/setup-node`** — not allowed by the subject, and a versioned container
   covers the need with fewer moving parts.
4. **`defaults.run.working-directory`** rather than repeating `working-directory` on every
   step: one place to change, no drift.
5. **Parallel checks, sequential steps inside a job** — jobs are independent (parallel),
   while a build failure inside a job makes the next steps pointless (sequential).
6. **`needs` expresses "mirror only validated code"** — not an `if` on the steps and not
   `continue-on-error`: a failing check must block integration, that is the whole point of
   the pipeline.
7. **Host verification kept** (`GIT_SSH_KNOWN_HOSTS`) instead of
   `GIT_SSH_NO_VERIFY_HOST`.
8. **`clang-tidy` is blocking** — the project ships a `.clang-tidy` with
   `WarningsAsErrors: '*'`; the code was fixed rather than the rules relaxed, because a
   non-blocking style check decays silently.
9. **No cache yet** — `npm ci` and `apt-get` dominate the runtime, so `actions/cache` on
   `~/.npm` and on the apt archives is the first optimisation worth adding; it is kept out
   until measured, to avoid cache noise in a project this size.
10. **Secrets only, no `.env`** — any sensitive value committed to the repository makes the
    project unevaluable.

## Demonstration scenarios (defence)

| Scenario | How to reproduce | Expected pipeline |
| --- | --- | --- |
| CLI does not build | add a syntax error in `cli/src/bignum.c` | `cli-checks` fails at `make`; `mirror` skipped |
| GUI test fails | break an expectation in `gui/src/bignum.test.ts` | `gui-checks` fails at `npm test`; `mirror` skipped |
| Lint regression | drop the braces of an `if` in `cli/src/eval.c` | `cli-checks` fails at `make lint` |
| Everything is fine | fix the code, push | both checks green, `mirror` pushes to `chocolatine-mirror` |

Each scenario is a single commit on `main`, reverted afterwards: the mirror shows exactly
what the pipeline accepted.

## Bugs fixed in the application

The code base was delivered in a broken state on purpose; the pipeline caught each defect
below before the code reached the mirror.

| File | Symptom | Fix |
| --- | --- | --- |
| `cli/Makefile` | `No rule to make target 'src/bignom.c'` | source name corrected to `bignum.c` |
| `cli/src/bignum.c` | `add("999","1")` returned `0` | result buffer needs `max(len) + 1` digits for the final carry |
| `cli/src/bignum.c` | `normalize("007")` returned `007` | `strip_zeros` applied when parsing |
| `cli/src/bignum.c` | `div("-7","2")` returned `3` | sign of the quotient was dropped |
| `cli/src/eval.c` | `1 - 2 - 3` returned `2` | additive level must loop (left associativity) |
| `cli/src/eval.c` | `2 ^ 3 ^ 2` returned `64` | `^` is right associative: recurse on the unary level |
| `cli/src/main.c` | call to undeclared `bignum_eval` | the function is named `bignum_evaluate` |
| `cli/src/bignum.c` | missing `;` after a declaration | syntax error |
| `cli/src/bignum.c`, `cli/src/main.c` | clang-tidy style errors (braces, magic numbers, short names) | braces added, `DIGIT_ZERO` / `EXIT_ERROR` constants, `lhs`/`rhs` renamed |
| `gui/src/bignum.ts` | `isValid("12a")` returned `true` | regex is anchored: `^-?[0-9]+$` |
| `gui/src/bignum.ts` | `sub("3","5")` returned `2` | the special case dropped the negative sign |
| `gui/src/bignum.ts` | `mul("0","123")` returned `000` | strip all leading zeros, not only one |
| `gui/src/bignum.ts` | `mod("-7","2")` returned `1` | remainder takes the sign of the dividend |
| `gui/src/evaluate.ts` | `2 + 6 / 2` returned `4` | `/` belongs to the multiplicative level |
| `gui/src/App.tsx` | build failed on `evalute`, `number` vs `string` | typo fixed, state initialised with `''`, `add(result, '1')` |

Four **test expectations** were wrong as well and were corrected from the specification in
the usage section above (integer division truncated toward zero, `-2 ^ 2 = -4`,
`-4 * -5 = 20`, `-2 + 5 = 3`).

## Run the checks locally

```sh
# CLI (needs clang, make, libcriterion-dev, gcovr, llvm, clang-tidy)
cd cli && make && make tests_run && make lint

# GUI (needs Node 24)
cd gui && npm ci && npm run build && npm test && npm run lint
```

## Possible improvements

* `actions/cache` for `~/.npm` and the apt archives (measure first).
* Upload the coverage report (`make coverage`, `npm run coverage`) as an artifact.
* A `matrix` job on several Node versions once the target is not pinned anymore.
* Pin actions by commit SHA.

---

<!-- ====================================================================== -->
<!--  Everything below this line documents the CURRENT pipeline.            -->
<!--  The section above is the first iteration, kept for the record: it     -->
<!--  described a local fork of the mirror action and a single job per      -->
<!--  version. It is superseded by what follows.                           -->
<!-- ====================================================================== -->

# Continuous Integration — part 2: current implementation

This section documents the pipeline as it runs today: what it does, why it is
built that way, and what was measured to justify each decision. It **supersedes**
the CI section above, which is kept only to show the first iteration.

## 1. The pipeline at a glance

```
push ──┬─▶ cli-checks  (checkout → toolchain → lint → build → tests)  ──┐
       └─▶ gui-checks  (checkout → npm ci → lint → build → tests)     ──┴─▶ mirror ─▶ chocolatine-mirror
```

* `cli-checks` and `gui-checks` are independent and run **in parallel**.
* `mirror` only runs when **no check failed**, **on the default branch only**,
  and **in the source repository only** (`needs` + three conditions in `if:`).
* A push on any other branch runs the checks, but can never reach the mirror.

## 2. Workflow-level settings

| Setting | Value | Why |
| --- | --- | --- |
| `on` | `push` | The subject requires a push trigger; without it the project is not evaluated. |
| `concurrency` | `group: <workflow>-<ref>`, `cancel-in-progress: true` | Two pushes in a row used to start two runs that raced on the mirror: the older one could land last. Cancelling the superseded run also avoids paying for it. The group contains the ref, so two different branches never cancel each other. |
| `permissions` | `contents: read` | The mirror authenticates with its own deploy key, so the automatic token never needs write access. Declaring it keeps the pipeline independent from the repository setting in *Settings → Actions*. |
| `timeout-minutes` | 5 / 5 / 10 per job | The default job timeout is **360 minutes**. A single hanging test could bill six hours; this bounds the worst case. |

## 3. Why the steps run in this order

The order is **checkout → install → lint → build → tests**.

1. **checkout first** — the workspace is empty until then; a step cannot use a
   file that does not exist yet.
2. **install before lint** — `clang-tidy` and `eslint` are installed by the
   previous step. A step can only use what the previous steps made available.
3. **lint before build and tests** — three reasons, in this order:
   * it needs **no build artifact** (`make lint` only needs `-Iinclude`);
   * it is the check **most likely to fail** here: `.clang-tidy` sets
     `WarningsAsErrors: '*'`, so any style remark blocks the pipeline;
   * when it fails, nothing is compiled twice and the test suite never runs.

Measured on this project (`ubuntu-24.04`, same packages as CI):

| Step | Duration |
| --- | --- |
| `make lint` (clang-tidy on 3 files) | 7.2 s |
| `make` (build) | 0.0 s |
| `make tests_run` (41 tests) | 1.0 s |

So the lint is in fact the **slowest** of the three: the ordering is not a
speed argument, it is a *fail-fast and independence* argument. On a small C
project a build is cheaper than an analysis; a syntax error therefore surfaces
at the lint step (`clang-diagnostic-error`), and the build never runs — which is
exactly the behaviour we want.

## 4. What each job does

### `cli-checks`

Runs on `ubuntu-24.04` (no container) with `working-directory: cli`.

The toolchain is installed explicitly rather than relying on what the runner
image happens to ship:

```
clang make libcriterion-dev gcovr clang-tidy llvm libclang-rt-dev
```

`libclang-rt-dev` is not optional: `make tests_run` compiles with `--coverage`,
which needs `libclang_rt.profile-x86_64.a`. Without it the link fails with
`cannot find libclang_rt.profile-x86_64.a`.

### `gui-checks`

Runs **inside the `node:24.22.3-slim` container**, with `working-directory: gui`.
`actions/setup-node` is forbidden by the subject, so a versioned container is the
supported way to pin the Node version.

The image choice is measured, not aesthetic:

| Image | Compressed size | `Initialize containers` |
| --- | --- | --- |
| `node:24.22.3` | 410 MB | 22.1 s |
| `node:24.22.3-slim` | 81 MB | **6.3 s** |

Same version, five times less data. Alpine was considered and rejected: it only
saves 18 MB more than slim, for a musl toolchain that differs from the runner's
glibc — a risk with no measurable payoff here.

The runner image also carries Node 22.23.5, 24.22.3 and 26.13.1 in its tool
cache, which would avoid the pull entirely. It was rejected because the cache
path contains the exact version (`/opt/hostedtoolcache/node/24.22.3/x64/bin`):
the day the image moves to `24.23.0`, the path disappears and the job breaks —
or worse, silently runs another version. A tag is a documented, stable
interface; an internal image path is not.

## 5. The mirror

### 5.1 Authentication: SSH with a deploy key

Two secrets, defined in *Settings → Secrets and variables → Actions* of the
source repository:

| Secret | Content |
| --- | --- |
| `GIT_SSH_PRIVATE_KEY` | private key of the mirroring key pair (no passphrase) |
| `GIT_SSH_KNOWN_HOSTS` | `ssh-keyscan -t ed25519 github.com` output |

### 5.2 Why an `env:` overrides the action's own SSH configuration

`yesolutions/mirror-action@v0.7.0` writes this line in the container:

```
git config --global core.sshCommand "ssh -i ~/.ssh/id_rsa -o UserKnownHostsFile=~/.ssh/known_hosts"
```

Git runs that command through a shell, so a `~` **at the start of a word** is
expanded (`-i ~/.ssh/id_rsa` becomes `/github/home/.ssh/id_rsa`). A `~` **inside
a word is not**: `UserKnownHostsFile=~/.ssh/known_hosts` stays literal, ssh looks
for a file literally named `~/.ssh/known_hosts`, never finds GitHub's host key,
and the push fails with `Host key verification failed`.

Patching the action is not allowed (only `actions/checkout`, `actions/cache` and
`yesolutions/mirror-action` are permitted), and disabling host verification
(`GIT_SSH_NO_VERIFY_HOST`) would expose the mirror to a man-in-the-middle. The
workflow therefore sets `GIT_SSH_COMMAND` on the step:

```yaml
env:
    GIT_SSH_COMMAND: 'ssh -i $HOME/.ssh/id_rsa -o IdentitiesOnly=yes -o UserKnownHostsFile=$HOME/.ssh/known_hosts'
```

Git reads `GIT_SSH_COMMAND` **before** `core.sshCommand`, and `$HOME` is a
parameter expansion, which works anywhere in a word. Measured inside the
action's container (`HOME=/github/home`):

| Configuration | Arguments actually received by ssh |
| --- | --- |
| the action's `core.sshCommand` | `-i /github/home/.ssh/id_rsa` ✓ · `UserKnownHostsFile=~/.ssh/known_hosts` ✗ |
| `GIT_SSH_COMMAND` from the step | `-i /github/home/.ssh/id_rsa` ✓ · `UserKnownHostsFile=/github/home/.ssh/known_hosts` ✓ |

**Host verification stays effective**: the key material is still the one the
action writes from the secret, we only change the path ssh reads. Two different
keys are involved and must not be confused:

| What is checked | With | Against |
| --- | --- | --- |
| that the server really is `github.com` | `known_hosts` + `StrictHostKeyChecking` | a server impersonating GitHub |
| that **we** may write | `-i id_rsa` + `IdentitiesOnly=yes` | a "permission denied" |

With no terminal, `StrictHostKeyChecking: ask` behaves as a refusal: an unknown
or changed host key stops the push instead of falling back to a password.

### 5.3 Which refs reach the mirror

| Setting | Effect |
| --- | --- |
| `PUSH_ALL_REFS: 'false'` | By default the action pushes `refs/remotes/origin/*:refs/heads/*`, i.e. **every branch**. With `false` it pushes `GIT_REF` only, which defaults to `github.ref`. Verified on two bare repositories: with `true`, `demo/*` branches land on the mirror; with `false`, only `main` does. |
| `if: github.ref_name == github.event.repository.default_branch` | Only the integrated state is mirrored. A green push on a work branch must not overwrite production-ready code. |
| `!contains(needs.*.result, 'failure')` | A skipped check (a version that did not change) must not block the mirror; a failed one must. |
| `fetch-depth: 0` | A shallow clone cannot be pushed with its history (`did not receive expected object`). |
| `GIT_PUSH_ARGS` (default `--tags --force --prune`) | The mirror is a derived artefact: it must match `main` even after a rewritten history. We never force-push the source. |

## 6. Security decisions

**In the repository.** No `.env`, no key, no token, no credential-carrying URL
(`https://user:token@…`): checked on the working tree *and* on the whole history
(`git log -S "PRIVATE KEY"`). Secrets are only referenced as
`${{ secrets.… }}`, and GitHub masks their value in the logs.

**In the pipeline.**

* the automatic token is read-only (`permissions: contents: read`) and is not
  used by the mirror, which has its own key pair;
* every action is pinned by **commit SHA**, with its version in a comment.
  `@v7` and `@v0.7.0` are movable tags: a maintainer can re-point them and the
  pipeline would execute code nobody reviewed. This is the same argument as
  using the upstream action instead of a fork;
* no untrusted `${{ … }}` context is interpolated in a `run:` block; the only
  GitHub values used are commit SHAs, passed through `env:` and followed by `--`
  so they can never be read as options.

**What does not apply here.** There is no database and no SQL, so injection
through queries does not exist in this project. The equivalent classes are
expression injection in the pipeline (avoided, see above) and XSS in the GUI
(React escapes by default, there is no `dangerouslySetInnerHTML`, no `eval`).

**Known findings, deliberately not gating.** `npm ci` reports two advisories:
`cross-spawn` (*critical*, command injection **on Windows**, build-time tooling)
and `minimatch` (*low*). Both are `devDependencies`, absent from the bundle
produced by `vite build`, and neither is reachable on the Linux pipeline.
Severity is not exploitability. They are reported, not blocking — and `--no-audit`
was deliberately not added, so the signal stays visible.

## 7. Measurements, including run-to-run variance

Two consecutive runs of the same pipeline, before and after the slim image:

| Step | Run 1 | Run 2 |
| --- | --- | --- |
| `Initialize containers` | 22.1 s | **6.3 s** |
| `npm ci` | 5.7 s | 4.5 s |
| ESLint / build / tests (GUI) | 0.2 / 2.4 / 1.0 s | 0.2 / 2.9 / 1.4 s |
| `Install the CLI toolchain (apt)` | 13.2 s | **31.3 s** |
| `clang-tidy` | 7.2 s | 9.9 s |
| mirror push | 1.6 s | 1.8 s |

The CLI toolchain went from 13 s to 31 s **without a single change to the
workflow**: the apt mirror is network-bound and therefore variable. Two
consequences, both applied to this project:

1. never conclude from a single run — re-run the same commit and look at the
   spread before claiming an optimisation;
2. billed minutes are rounded **per job**, so shaving seconds off a step changes
   almost nothing. The levers that matter are the *number of jobs started*
   (a path filter, not implemented yet) and the *worst case* (`timeout-minutes`).

## 8. What was deliberately not done

| Option | Why not |
| --- | --- |
| `actions/cache` for `~/.npm` | Measured: 1.87 s cold vs 0.78 s warm, for a 45 MB cache to download. Roughly a net zero. |
| `actions/cache` for the apt archives | Would help the most variable step, but restoring root-owned `/var/cache/apt` needs a permission workaround; the measured gain does not cover the complexity yet. |
| Splitting `cli-checks` into several jobs | The toolchain install costs 13 to 31 s per job, for a check that lasts 2 to 10 s: more jobs would be slower and more expensive here. |
| `node:24-alpine` | 18 MB more than slim, for a musl/glibc difference with no benefit. |
| The runner's Node tool cache | Path contains the exact version: breaks silently when the image updates. |
| `actions/setup-node`, `actions/upload-artifact` | Forbidden by the subject (only `checkout`, `cache` and `mirror-action` are allowed), which is also why the coverage report is not published. |
| A path filter (`on.push.paths` / a `changes` job) | Still to be done: it is the next optimisation, and the only one that changes the bill. |

## 9. Demonstration branches

Each branch carries **one** defect, on top of `main`, and is never mirrored
(they fail, and they are not the default branch). Every case below was replayed
in the exact CI images before being committed.

| Branch | Defect | What fails | What it proves |
| --- | --- | --- | --- |
| `demo/cli-syntax` | `;` removed after `EXIT_ERROR = 84` | **lint** | fail-fast: build and tests never run |
| `demo/cli-lint` | a magic number (`42`) | **lint** | `WarningsAsErrors: '*'` blocks code that compiles |
| `demo/cli-link` | `bignum_add` definition renamed | **build** | the lint cannot see the link step, the build can |
| `demo/cli-tests` | expectation `"5"` → `"6"` | **tests** | 40/41 pass, one assertion fails |
| `demo/cli-hang` | a test loops forever | **timeout-minutes** | the default job timeout is 360 min; here the job is bounded |
| `demo/gui-lint` | `==` instead of `===` | **ESLint** | the `eqeqeq` rule, invisible to `tsc` |
| `demo/gui-build` | a `number` where a `string` is expected | **build** | `tsc -b` blocks, ESLint sees nothing |
| `demo/gui-tests` | one inverted expectation | **tests** | 40/41 pass |
| `demo/shared-docs` | one line in `README.md` | nothing (today) | the case a future path filter must keep running |

On all of them, `mirror` appears as **skipped**: the branch condition works.

## 10. Reproduce the checks locally

The CI environment is reproducible with Docker, without installing anything:

```sh
# CLI, same image and same packages as the job
docker run --rm -v "$PWD/cli:/w" -w /w ubuntu:24.04 bash -c \
  "apt-get update && apt-get install -y clang make libcriterion-dev clang-tidy llvm libclang-rt-dev && \
   make lint && make && make tests_run"

# GUI, same image as the job
docker run --rm -v "$PWD/gui:/w" -w /w node:24.22.3-slim bash -c \
  "npm ci && npm run lint && npm run build && npm test"
```

Two facts worth knowing before debugging a pipeline by hand:

* `criterion --timeout` does **not** interrupt a busy loop (measured: 60 s
  without effect), and neither does vitest's per-test timeout (measured: 120 s):
  a synchronous loop blocks the event loop, so the timer never fires. Only an
  external `timeout` (SIGTERM, then SIGKILL) stops it — which is what the job
  level `timeout-minutes` guarantees.
* `make tests_run` needs `libclang-rt-dev`, otherwise the link fails on
  `libclang_rt.profile-x86_64.a`.

## 11. Known limits

* No shell-level `timeout` around the test run: the guard is `timeout-minutes`,
  coarse (it bounds a whole job) but sufficient for this project.
* Every push runs **all** jobs: the path filter is not implemented yet.
* The mirror tracks the default branch only, by design.
* SHA pins are never updated automatically; a dependency bot can bump them
  (Dependabot is a GitHub feature, not an external action, so it stays within
  the subject's rules).
* Coverage is computed locally (`make coverage`, `npm run coverage`) but not
  published, because uploading an artefact requires a forbidden action.
