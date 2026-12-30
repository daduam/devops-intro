# Lab 1 submission

Environment: Go 1.24+, Git (SSH signing enabled), OpenSSH client, Linux.

## Task 1 — SSH Commit Signing & First Signed Commit

### 1.1 Fork & remotes

- Forked `inno-devops-labs/DevOps-Intro` to `github.com/daduam/DevOps-Intro`.
- `origin` → `git@github.com:daduam/DevOps-Intro.git` (SSH, authentication key uploaded).

### 1.2 QuickNotes running locally

Started with `go run .` from `app/` (fresh `data/notes.json` from the 4 seed notes):

```
2026/12/30 01:10:33 quicknotes listening on :8080 (notes loaded: 4)
```

`curl -s http://localhost:8080/health | python3 -m json.tool`:

```json
{
    "notes": 4,
    "status": "ok"
}
```

`curl -s http://localhost:8080/notes | python3 -m json.tool` (4 seed notes):

```json
[
    {
        "id": 1,
        "title": "Welcome to QuickNotes",
        "body": "This is the project you'll containerize, deploy, monitor, and harden across all 10 labs.",
        "created_at": "2026-01-15T10:00:00Z"
    },
    {
        "id": 2,
        "title": "Read app/main.go first",
        "body": "Start by understanding the entry point \u2014 env vars, signal handling, graceful shutdown.",
        "created_at": "2026-01-15T10:05:00Z"
    },
    {
        "id": 3,
        "title": "DevOps mantra",
        "body": "If it hurts, do it more often.",
        "created_at": "2026-01-15T10:10:00Z"
    },
    {
        "id": 4,
        "title": "Endpoint cheat-sheet",
        "body": "GET /notes  GET /notes/{id}  POST /notes  DELETE /notes/{id}  GET /health  GET /metrics",
        "created_at": "2026-01-15T10:15:00Z"
    }
]
```

`curl -s -X POST http://localhost:8080/notes -H 'Content-Type: application/json' -d '{"title":"hello","body":"first POST"}' | python3 -m json.tool`:

```json
{
    "id": 5,
    "title": "hello",
    "body": "first POST",
    "created_at": "2026-12-30T01:10:33.626854975Z"
}
```

After the POST, `GET /notes` returned **5** notes (4 seed + 1 created), and `/health` reported `"notes": 5`.

### 1.3 SSH signing configuration

```bash
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true
git config --global tag.gpgsign true
```

The same `~/.ssh/id_ed25519.pub` is registered on GitHub twice: once as **Authentication Key**
(used for `git clone`/`push` over SSH) and once as **Signing Key** (gives commits the Verified badge).

### 1.4 Signed commit

`git log --show-signature -1`:

```
commit 0b4b8c50a198b2063b1d37a87e82aafc95cd9420
Good "git" signature for jkampadujnr@gmail.com with ED25519 key SHA256:TJkA7kCSCHz8KHmsgBQUiqk8rKmvFi3B4Xap2veI9SI
Author: Joseph Ampadu <jkampadujnr@gmail.com>
Date:   Wed Dec 30 01:04:48 2026 +0000

    docs(lab1): start submission

    Signed-off-by: Joseph Ampadu <jkampadujnr@gmail.com>
```

### 1.5 Verified badge

![Verified badge on GitHub](screenshots/lab1-verified.png)

Commit `0b4b8c5` on `feature/lab1` shows the green **Verified** badge on GitHub. The same key
(`~/.ssh/id_ed25519.pub`) is registered both as an Authentication Key and as a Signing Key, so
GitHub reports `{"verified": true, "reason": "valid"}` for the commit.

### Why signed commits matter

Git records whatever name and email you put in `git config`, so an unsigned commit is an
unauthenticated claim — anyone can author a commit that looks like it came from a maintainer.
In March 2024 the xz-utils backdoor landed through exactly this kind of provenance gap: an
attacker using the account `JiaT75` spent two years earning trust as a maintainer and then slipped
a backdoor into a release that would have compromised SSH on affected Linux systems. A signed
commit gives reviewers a cryptographic statement that the commit was made by the holder of a
specific key, which makes impersonation and silent tampering in a supply chain much harder.

## Task 3 — GitHub Community Engagement

Starred `inno-devops-labs/DevOps-Intro` (the course repo) and
[`simple-container-com/api`](https://github.com/simple-container-com/api), and following the course
team (@Cre-eD, @Naghme98, @pierrepicaud) plus several classmates.

**Why starring repositories matters in open source.** A star is both a personal bookmark and a public
signal: it puts a project back in front of me when I need it, and the accumulated star count tells
other developers that a project is worth a look, which gives maintainers visibility and credit for
work they do for free. For a tool like `simple-container-com/api`, a star is a low-cost way of
saying "this is useful, keep going".

**How following developers helps in team projects and professional growth.** Following people puts
their activity — new repos, reviews, issues, release notes — into my feed, so I learn by watching how
more experienced engineers actually work instead of only reading finished tutorials. It also makes
collaboration easier in practice: I know who is working on what, and I can reach the right person
when a task in a team project overlaps with their area.

## Bonus Task — Branch Protection & Required Signed Commits

### B.1: Branch protection on `main`

Configured an active repository ruleset named `main` on `daduam/devops-intro` targeting
`refs/heads/main` with:

- Require signed commits (`required_signatures`)
- Require a pull request before merging (`pull_request`)
- Require linear history (`required_linear_history`)
- Block force pushes and branch deletion (`non_fast_forward`, `deletion`)

![Branch protection rules for main](screenshots/lab1-branch-protection.png)

Live ruleset: <https://github.com/daduam/devops-intro/rules?ref=refs%2Fheads%2Fmain>

### B.2: Unsigned push attempt

Created an unsigned commit on `main`:

```bash
git switch main
git commit -S=false -s --allow-empty -m "test: unsigned commit (should fail)"
git push origin main
```

Output (exit code 1):

```
remote: This repository moved. Please use the new location:
remote:   git@github.com:daduam/devops-intro.git
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: Review all repository rules at https://github.com/daduam/devops-intro/rules?ref=refs%2Fheads%2Fmain
remote:
remote: - Changes must be made through a pull request.
remote:
remote: - Commits must have verified signatures.
remote:   Found 1 violation:
remote:
remote:   349f0425b094db927838f5f96c8d02b9c95857d8
remote:
To github.com:daduam/DevOps-Intro.git
 ! [remote rejected] main -> main (push declined due to repository rule violations)
error: failed to push some refs to 'github.com/daduam/DevOps-Intro.git'
```

The exact signature rejection line: `remote: - Commits must have verified signatures.`

Signing stayed enabled locally (`commit.gpgsign = true`, `gpg.format = ssh`), so subsequent
commits on `feature/lab1` are signed and verify normally.

### B.3: Reflection — Knight Capital

On 1 August 2012 Knight Capital deployed new trading code to eight production servers, seven
got the update, and one was left running old code; that stale process began firing hundreds of
test orders per second into the live market, and the firm lost about $440 million in roughly 45
minutes and was gone within a day. That failure was a change-management failure rather than a
cryptography failure, so branch protection alone would not have stopped it, but a required pull
request plus required signed commits would have forced the deploy through a reviewed, attributed
change record instead of an ad-hoc manual push to prod. Every change reaching the prod deploy
branch would have carried a cryptographic identity and a review trail, which is exactly the
kind of audit evidence that makes an uncontrolled deploy obvious before it executes. Signed,
reviewed, linear history turns "who deployed what and when" from guesswork into a verifiable
log.

## Notes / issues encountered

- Started QuickNotes once with an existing `data/notes.json`, so `/health` showed 6 notes. Removed
  the file so `ensureSeeded` re-created it from `seed.json` and the run matched the expected
  4 → 5 sequence.
- `git commit` needs `-S` only if `commit.gpgsign` is false; with it set, plain `git commit` signs too.
