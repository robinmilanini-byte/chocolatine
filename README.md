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

# Continuous Integration (Chocolatine project)

Every push to this repository is validated by **GitHub Actions**. Only code that passes
every check is mirrored to
[`chocolatine-mirror`](https://github.com/robinmilanini-byte/chocolatine-mirror), the
production-ready copy. The pipeline lives in
[`.github/workflows/ci.yml`](.github/workflows/ci.yml).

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
* `if: github.repository == 'robinmilanini-byte/chocolatine-source'` — the workflow file is
  mirrored along with the code, so without this guard it would run again inside
  `chocolatine-mirror` and try to mirror without the SSH secret.
* `fetch-depth: 0` on the checkout — a default checkout is shallow (one commit), and a
  shallow repository cannot be pushed with all its refs: the server rejects the push with
  `did not receive expected object`.
* The action used is **`robinmilanini-byte/mirror-action`**, a fork of
  `yesolutions/mirror-action` patched for one bug: its Docker image resolves `~/.ssh/...`
  against `/root` instead of `$HOME` (`/github/home`) inside the container, so ssh read an
  empty `known_hosts` and failed with `Host key verification failed`. The fork uses
  `${HOME}/.ssh/...` and needs no other change.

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
gh ssh-key add ~/.ssh/chocolatine_mirror.pub --title "chocolatine mirror"
gh secret set GIT_SSH_PRIVATE_KEY < ~/.ssh/chocolatine_mirror \
  -R robinmilanini-byte/chocolatine-source
ssh-keyscan -t ed25519 github.com 2>/dev/null \
  | gh secret set GIT_SSH_KNOWN_HOSTS -R robinmilanini-byte/chocolatine-source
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

<!-- demo: documentation-only change, outside cli/ and gui/ -->
