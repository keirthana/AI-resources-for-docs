# `rtd-review.py` — instructions for reviewers

Share this file alongside `rtd-review.py`. It is the "what you need to know" version;
`rtd-review-USAGE.md` has the full check-by-check reference.

---

## Who this is for

**Documentation team reviewers** of `rtd-proxy-config` merge proposals for the RTD →
canonical.com / ubuntu.com docs migration.

| | |
|---|---|
| **Audience** | Anyone who needs to review HAProxy configuration for documentation hosted on ubuntu.com or canonical.com URLs |
| **Status** | A personal reviewer aid. It is **not** an official or supported Canonical tool. |
| **Owner** | Keirthana T S. If you find a false positive, contact Keirthana or send a PR. |

### What you need

- **Read access** to the `rtd-proxy-config` repository, and a local checkout of it
- **Python 3.9 or later**
- **The Canonical VPN**, only if you use `--online` against staging
- Optionally, `haproxy` on your `PATH` for the syntax check

---

## What this is

A script that runs the **mechanical** parts of a `rtd-proxy-config` review — about 25 checks — and then prints a list of the checks it **cannot** do, which you must do yourself.

## What it is NOT

**It is not an approval.** A clean run means "no machine-detectable blockers", nothing more.

Every genuine blocker found in this migration effort so far came from **judgement** — is this the right RTD project? is this the right URL family? should the old URL redirect or 404? — and none of those are greppable.

So the script handles the boring half so you can spend your attention on the half that actually catches things. If you treat a green run as permission to skip the manual list, this tool makes reviews **worse**, not better.

---

## 🔒 It cannot change anything

Audited 2026-12-08, and **enforced in code** by an allow-list wrapper:

| | |
|---|---|
| Files written | **none** — every `open()` is read mode |
| Commands it may run | `git show`, `git log`, `haproxy -v`, `haproxy -c` — **nothing else** |
| Commands it refuses | anything else, including `git commit`, `git push`, `rm` |
| `shell=True` / `eval` / `exec` / `os.system` | none |
| Network | GET only, and only with `--online`. Nothing POSTed |
| Credentials | never reads the secret store, the RTD dashboard, or any token |

The refusal is real, not documentation — an internal `_run()` wrapper raises `PermissionError` on any non-allow-listed command, so a future edit cannot quietly introduce a write action.

Verify it yourself in two commands:

```bash
grep -nE "open\([^)]*['\"][wax]|\.write\(|os\.remove|shutil\.(copy|move|rmtree)" rtd-review.py
grep -nE 'subprocess\.|shell=True|os\.system' rtd-review.py
```

The only output it produces is text on your terminal. **You** make every change, as you do today.

---

## Setup

Nothing to install: the script uses the Python standard library only. Save `rtd-review.py`
anywhere you like. It doesn't need to be inside the repository.

### Telling it where your checkout is

The script doesn't assume any directory layout. It finds your `rtd-proxy-config` checkout in this order:

1. **`--repo /path/to/rtd-proxy-config`**, if you pass it
2. **the `RTD_PROXY_CONFIG` environment variable**, if it's set
3. **your current directory**, or any directory above it. Running the script from anywhere inside the checkout works.

If none of those finds a checkout, it stops with an error that lists those three options. It never guesses.

The simplest setup is to set the variable once in your shell profile:

```bash
export RTD_PROXY_CONFIG=/path/to/your/rtd-proxy-config
```

## How to use it

The examples below use `rtd-review.py` as a placeholder. Replace it with the path to wherever you saved the script, and use your own remote name if it isn't `upstream`.

```bash
# 1. make sure you are reviewing the current config
cd /path/to/your/rtd-proxy-config
git fetch upstream main -q && git checkout main && git pull

# 2. whole-file health — RUN THIS EVERY TIME, even for a one-line diff
python3 rtd-review.py --config staging --estate

# 3. the doc set under review
python3 rtd-review.py --config staging --backend <backend-name> --online

# 4. for a production PR
python3 rtd-review.py --config prod --backend <backend-name> --online --baseline upstream/main
```

`<backend-name>` is the name exactly as it appears in `backend <name>` in the config — e.g.`feast-docs`, `hpc`, `mlflow-docs`.

**Exit codes:** `0` = no machine-detectable blockers · `2` = blockers found · `1` = usage error, including when it can't find your checkout.

### Reviewing a merge proposal that isn't merged yet

The script reads your **working tree**, so check out the proposed branch first. These commands only change your local working tree, and they create no commits:

```bash
git fetch <author's repo URL> <branch-name>
git checkout --detach FETCH_HEAD
python3 rtd-review.py --config staging --backend <backend-name> --online
git checkout main          # return to main when you've finished
```

### Why step 2 matters

`--estate` checks the **whole file**, not the diff. One doc set's broken `{{token}}` makes the deploy tooling discard the **entire** config and keep serving the previous one — so everybody else's merges silently stop deploying. That has happened before, and it is invisible to `haproxy -c`. Thirty seconds of `--estate` is the single highest-value thing in this script.

If `--estate` reports a blocker on a backend that is **not** part of the PR you are reviewing: it is still a real problem, but **it is not the author's fault**. Say so explicitly, flag it separately, and tell them their change is fine but cannot deploy until the other token is fixed.

---

## Reading the output

Three sections:

1. **CHECKS PERFORMED** — every check with `PASS` / `WARN` / `BLOCKER` / `INFO` / `SKIP`, plus why it matters and a catalogue reference.
2. **CHECKS YOU MUST DO** — tick-box list with the command or the question to ask the author.
3. **VERDICT** — counts, and whether machine blockers exist.

| Tag | Meaning |
|---|---|
| `BLOCKER` | Do not approve until fixed |
| `WARN` | Flag in review; use judgement. Some are legitimate (e.g. a project genuinely named `...-staging`) |
| `INFO` | Context, no action |
| `SKIP` | Not run — usually needs `--online`, VPN, or a local `haproxy` |

⚠️ **Quote the commit it prints.** The config changes daily; a review of "the staging config" is ambiguous, a review of `e6a354a` is not.

### What each check ID means

Every result line starts with a check ID. The checks fall into three groups.

**Whole file**, run every time, whatever the diff:

| ID | Checks that… |
|---|---|
| A1 | the config parses with `haproxy -c` (see the version caveat under "Limits") |
| A7b | every `{{token}}` names a real `canonical-*` project slug |
| A7c | each backend's token slug matches its `Host` slug |
| A7 | no token is a literal secret |
| A2c | every `slug_*` ACL ends with the `(&\|$)` anchor |
| A8–A13 | no placeholder values, merge damage, domain in a URL path, backslash line continuations, unconditional 404 guards, or staging slugs in prod |

**The doc set you named with `--backend`:**

| ID | Checks that… |
|---|---|
| A2 | all three sections are present: backend, frontend ACLs, and slug ACL |
| A3 | the RTD slug appears exactly five times |
| A4, A4b | the URL path is consistent, and the `replace-path` back-reference is right |
| A5, A5b | the host gate is a real domain; warns on the looser `hdr_sub` form |
| A6, A6b | the slug doesn't collide with another, and the path doesn't shadow another |
| A14 | in prod, the block sits above the `!!! ADD NEW !!!` markers |
| A15 | no backend was removed compared with `--baseline` |
| A16 | staging and prod use the same slug |

**Network checks**, only with `--online`:

| ID | Checks that… |
|---|---|
| B1 | the RTD project exists |
| B2 | the RTD project is Private, or correctly retired with a redirect to its new URL |
| B3 | the marketing page exists on the gated host |
| B4 | the doc set is in the **deployed** config, not just the committed one (staging only) |

If B4 says the doc set is routed to the shared 404 backend while the config is correct, the
deployment tooling is probably holding an older config. That usually means a broken token somewhere
else in the file, so run `--estate`.

---

## Limits you should know

- **The parse check reflects *your* HAProxy.** The only deploy host ever observed ran **2.4.30**; if your machine is newer, a local pass is *indicative, not a gate*. Multi-line `lf-string` is the classic thing 2.4 rejects and newer versions accept.
- **`--online` needs the Canonical VPN** to reach `staging.*`.
- **Production strips `x-rtd-*` headers**, so the "is it actually deployed?" probe works on staging only.
- **It cannot see** Launchpad merge proposals, the RTD dashboard, the secret store, built HTML, `conf.py`, or whether a token exists.
- **It reads your working tree**, not the merge proposal branch. Check out the change first (see above).
- 🟡 **The config template evolves.** New required sections have appeared before (the `slug_*` ACL did not always exist). If the template changes, this script will silently stop checking the new thing until someone updates it.

## If you hit a false positive

Contact Keirthana or send a PR rather than working around it. A noisy check is worse than no check, because people start ignoring the output. Four have already been found and fixed during testing:

- The existence test reported every **Private** project as nonexistent. It was following redirects and reading the login page's headers.
- `canonical-charmcraft-staging` in prod was flagged as a blocker. It's a genuinely named real project, so this is now a warning.
- The "above the ADD-NEW markers" check wrongly applied to the `slug_*` ACLs. That section sits after the marker by design.
- A **retired** project, one with a Force 301 redirect to its new URL, was reported as a public leak. Redirecting to the new URL is the correct end state, so this now passes.

## If you change the script

The config template changes over time. New required sections have appeared before, and when that
happens this script keeps passing while it silently misses the new thing. Whoever changes the
template, or notices the script has fallen behind it, should update the script.

After any change to `rtd-review.py`, run these checks from inside your checkout. All of them must
still give the expected result.

| Command | Expected result |
|---|---|
| `python3 -m py_compile rtd-review.py` | no output |
| `python3 rtd-review.py --config staging --backend hyrum` | exit `0`, no blockers |
| `python3 rtd-review.py --config staging --estate` | exit `0`, no blockers |
| `python3 rtd-review.py --config prod --estate` | exit `0`; one WARN for `canonical-charmcraft-staging` is expected |
| run from a directory outside any checkout, with no `--repo` | exit `1`, with a message saying how to point it at your checkout |

Then check that it still catches a real past failure. Commit `e98e5bb` added a backend whose token
was never filled in, and that froze deployments for four days. This loads that commit into a
temporary directory without touching your checkout:

```bash
T=$(mktemp -d); mkdir -p "$T/staging" "$T/prod"
git show e98e5bb:staging/haproxy.cfg > "$T/staging/haproxy.cfg"
git show e98e5bb:prod/haproxy.cfg    > "$T/prod/haproxy.cfg"
python3 rtd-review.py --repo "$T" --config staging --backend qualcomm-dragonwing
```

Expected: exit `2`, with blockers A7b, A7c and A3.

If you used `--online`, its results depend on the current state of each RTD project, so they can
change without anyone editing the script.

## Questions, or something looks wrong

Ask **Keirthana T S**, who owns the script.

## Looking up a failure

Many findings cite a catalogue entry, for example `(catalogue #27)`. Look up that number in
`rtd-review-failure-catalogue.md`, which is part of this kit. Each entry gives the symptom, the
cause, the fix, and how to detect the problem.

The finding text explains the problem on its own, so you only need the catalogue when you want the
full background, or when you need to explain the fix to the author.
