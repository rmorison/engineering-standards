# Repository Baseline Standards

**Version**: 1.0
**Date**: 2026-09-27
**Status**: Active

## Overview

This document is the only place the repository baseline is defined: the files and checks a repository needs besides its code. That covers the license decision, a security policy, a contributing guide, issue and pull request templates, and a leak gate. Other documents tell you when an item matters and link here for what it requires. The baseline applies to public and private repositories alike, and to any language.

Each item has a **trigger**, the condition that makes it apply, and says under that trigger whether it is **required** or **recommended**. The required set is deliberately small. Add the recommended items as the repository grows, in keeping with the rest of these standards.

Governance files that are a choice rather than a baseline are out of scope here: a code of conduct, `CODEOWNERS` (except as a way to require review of the leak gate's files, below), and funding files.

## Triggers

**Reading the Trigger column.** A repository matches every trigger whose condition holds, and each item applies under each trigger that names it. When two cells apply to one item, the stricter one wins: a public repository's `SECURITY.md` is required and points to private vulnerability reporting. Most items depend on who contributes to the repository or who uses its code, not on whether it is public.

| Trigger | Holds when |
|---|---|
| always | The repository exists |
| public | The repository is public, or **may become public**: unless a decision to keep it private is recorded, for example in its README, treat it as one that may. A leak in history cannot be retracted after the fact, so a repository that might be opened later adopts the public items that guard against leaks now: the license decision and value rules. Items that depend on a GitHub feature of public repositories, private vulnerability reporting and the chooser link to it, follow actual visibility and switch on in [Going Public](#going-public) |
| outside contributions | People outside the owning team open pull requests |
| distributed | Others use the code: a published package, a released binary, code a client runs, or a public repository people may copy |

| Item | always | public | outside contributions | distributed |
|---|---|---|---|---|
| [License decision recorded](#license) | required | | | |
| [`LICENSE` file](#license) | | required | | required |
| [`SECURITY.md`](#security-policy) | recommended (internal channel) | required (private vulnerability reporting) | | required when private (channel published where users see it) |
| [`CONTRIBUTING.md`](#contributing-guide) | recommended | | required | |
| [DCO sign-off](#developer-certificate-of-origin) | | | option | |
| [PR template, issue chooser config](#issue-and-pull-request-templates) | recommended | contact link required with `SECURITY.md` | | |
| [Credential scanning](#rule-categories) | required | | | |
| [Leak gate shape rules](#rule-categories) | required | | | |
| [Leak gate value rules](#rule-categories) | | required | | recommended (shipped code can carry internal names to its users) |

Skeletons of each file are in the [starter kit](../templates/README.md).

## License

**Always:** record the license decision where a reader will look for it: a `LICENSE` file, or a line in the README for a repository that is not licensed to anyone. "Proprietary, all rights reserved" is a decision too; an unrecorded one is a question the next person has to ask.

**Public or distributed:** commit a `LICENSE` file at the repository root. A public repository with no license is not open source. GitHub's documentation states that without a license, "the default copyright laws apply", and no one may reproduce, distribute, or create derivative works from the code ([Licensing a repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository), checked 2026-09-27). The same page notes that anyone can still view and fork a public repository. [choosealicense.com](https://choosealicense.com/) compares the common choices.

## Security Policy

`SECURITY.md` tells someone who finds a vulnerability how to report it without publishing it. It states which versions get security fixes and where to send a report. What happens to a report after it arrives is owned by [Security Fixes](./technical-work-workflow.md#security-fixes).

**Public:** required, and it points reporters to GitHub's private vulnerability reporting, not an email address. When the feature is enabled, reporters see a **Report a vulnerability** button on the repository's security advisories page, and the report reaches the maintainers privately. Owners and admins enable it under Settings, Code security ([Configuring private vulnerability reporting for a repository](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/configure-vulnerability-reporting/configure-for-a-repository), checked 2026-09-27). Enable it **before** committing a `SECURITY.md` that points at it, or the first reporter finds no button.

**Private:** recommended, pointing to an internal channel, including for a private repository that may become public. GitHub's private vulnerability reporting is available for public repositories only (checked 2026-09-27, same page), and people who can read a private repository are already inside the team.

**Private and distributed:** required. Users of the code cannot see the repository, so publish the reporting channel where they can: the package page, the product's documentation, or a security page on the product's site.

GitHub reads `SECURITY.md` from the repository root, `docs/` or `.github/`, and falls back to one in the account's `.github` repository ([Creating a default community health file](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file), checked 2026-09-27). Use the root.

## Contributing Guide

`CONTRIBUTING.md` tells a contributor how to get from a clone to a mergeable pull request: how to set up, which checks to run before opening a pull request, and where the commit and pull request conventions are. Link to [Git Branching Strategy](./git-branching-strategy.md) for conventions rather than restating them.

**Outside contributions:** required. It also states the terms contributions are accepted under, usually the project's own license ("inbound equals outbound").

**Always:** recommended. A new teammate needs the same setup steps a stranger does.

### Developer Certificate of Origin

The [Developer Certificate of Origin](https://developercertificate.org/) (DCO) is an option when accepting outside contributions: each commit carries a `Signed-off-by:` line in which its author certifies they have the right to submit it. Adopt it or not deliberately, and say which in `CONTRIBUTING.md`.

- **For:** it records provenance per commit with no contributor license agreement to sign, and a check can enforce it.
- **Against:** every commit needs the line, including fix-ups, which trips up first-time contributors.
- **Squash merges:** a squash merge that concatenates the pull request's commit messages leaves earlier sign-offs in the middle of the message rather than in its trailer block, where a DCO check looks. Decide where the sign-off must land before adopting DCO in a repository that squash-merges.
- **AI-assisted work:** a sign-off is a human's attestation. A `Co-Authored-By:` trailer naming an AI assistant does not replace it, and a commit made by a bot cannot carry one. The person who submits the change signs it off.

## Issue and Pull Request Templates

**Always:** a pull request template is recommended. It prompts for the fields in [PR Description](./git-branching-strategy.md#pr-description), plus any fields the [technical work workflow](./technical-work-workflow.md) asks of that kind of change. GitHub reads it from `.github/pull_request_template.md`, `docs/`, or the root ([Creating a pull request template](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/creating-a-pull-request-template-for-your-repository), checked 2026-09-27). Use `.github/`.

**Always:** an issue template chooser config, `.github/ISSUE_TEMPLATE/config.yml`, is recommended. `blank_issues_enabled` decides whether a blank issue is offered, and `contact_links` sends particular reports elsewhere ([Configuring issue templates](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/configuring-issue-templates-for-your-repository), checked 2026-09-27).

**Public, with a `SECURITY.md`:** the chooser config is required, with a contact link to the private vulnerability report, so a reporter choosing a new issue is sent away from a public one. As with `SECURITY.md`, this follows actual visibility: a private repository that may become public adds the link when it goes public.

Issue templates may apply only labels defined in [Label Strategy](./issue-tracking.md#label-strategy). A template that applies any other label creates it on first use.

## Leak Gate

The gate protects the holder of a value list from publishing their private values by mistake, whether the mistake is theirs, their agents', or a contributor's. It is not a control against someone who means to leak or to get around it.

A leak gate fails a change that would publish something that must not be published. It checks files and commits before they reach the default branch, and it says plainly what it cannot see.

This repository's gate is [gitleaks](https://github.com/gitleaks/gitleaks), a single binary, so any repository can run it whatever its language. This follows [the rule](../docs/solutions/tooling-decisions/adopter-checks-ship-in-the-adopters-ecosystem.md) that a check an adopting project runs must ship in that project's ecosystem or as one static binary.

### Rule Categories

| Category | Scans for | Trigger | Where it runs |
|---|---|---|---|
| Credentials | Tokens, keys and passwords | always | CI and locally |
| Shape rules | Values that are wrong by their form, whatever the value: today, an absolute home-directory path | always | CI and locally |
| Value rules | Specific private values: private repository names, internal hostnames and URLs, account handles | public (required), distributed (recommended) | Locally only |

These categories come from leaks that happened. This repository once published a private repository's name, a URL into that private repository, and an absolute home-directory path out of a contributor's machine. The first two are value rules and the third is a shape rule.

**Credentials.** A repository whose language standard names a credential scanner follows it: for Python, see [Secret Detection](../code/python-standards.md#secret-detection). Any other repository uses gitleaks' default rules, which the committed configuration below includes. A Python project that keeps detect-secrets still runs gitleaks for the shape and value rules; [Using gitleaks Instead](../code/python-standards.md#using-gitleaks-instead) makes gitleaks its only scanner.

**Shape rules** are committed, because a shape names no value. A committed list of the values themselves would be the leak it guards against. An adopter may add shape rules for its own domain to `.gitleaks.toml`. A project that handles personal financial data, for example, adds formatted account-number shapes. Such a rule, and any allowlist entry it needs, still names no value: not a real institution's number, the fixed prefix of the project's own accounts, or a real test account.

**Value rules** run only on the machine of someone who holds the private list. CI never runs them: its log is public for a public repository, and the list must never reach it.

### Adopting the Gate

Copy these files from this repository:

- `.gitleaks.toml`: the committed rules. It extends gitleaks' default rules with the home-directory path rule and its allowlist of non-identifying directories such as `runner` and `linuxbrew`.
- `scripts/gitleaks-report.tmpl`: the report template. Findings print as file, line and rule, never the matched text.
- `scripts/leak-gate.sh`: the local wrapper that adds value rules. It needs `sh`, git, gitleaks and standard POSIX utilities, and `iconv` when a value list is declared.
- `scripts/install-gitleaks.sh`: installs the pinned gitleaks. It is the only file that holds the gitleaks version and tarball hashes.
- `.github/workflows/leaks.yml`, with `scripts/test-leak-gate.sh` and `scripts/test-install-gitleaks.sh`: the CI job, and the fixtures that prove every rule fires and the install fails closed before any scan is trusted.

Copy them as they are. The one edit a project makes is the allow-comment opt-in described below, which drops a flag from `leaks.yml`. From the project's root, with this repository cloned at `~/engineering-standards`:

```bash
es=~/engineering-standards && mkdir -p scripts .github/workflows &&
cp "$es/.gitleaks.toml" . && cp "$es/.github/workflows/leaks.yml" .github/workflows/ &&
cp "$es/scripts/gitleaks-report.tmpl" "$es/scripts/leak-gate.sh" "$es/scripts/install-gitleaks.sh" \
  "$es/scripts/test-leak-gate.sh" "$es/scripts/test-install-gitleaks.sh" scripts/
```

Don't copy `.github/workflows/agent-hooks.yml`. It tests this repository's own agent-session hooks against this repository's files, and fails anywhere else.

Install gitleaks in CI and on every developer machine that runs the hook. Without it on `PATH`, or `GITLEAKS` naming it, the wrapper refuses every commit with one line saying that gitleaks was not found and to run `sh scripts/install-gitleaks.sh`. `scripts/install-gitleaks.sh` installs it. CI's Install gitleaks step in `leaks.yml` runs it, as does the step in [Using gitleaks Instead](../code/python-standards.md#using-gitleaks-instead).

On a developer machine, or from a `make dev` target, run it from the repository root. It installs into `~/.local/bin`, or into the directory given as its argument:

```bash
sh scripts/install-gitleaks.sh
```

It picks the Linux or macOS tarball for x86_64 or arm64 from `uname` and checks it against the pinned SHA-256. On a mismatch, a failed download or any other platform it exits non-zero and installs nothing. It never pipes `curl` into a shell, downloads into a temporary directory rather than the working tree, and never prompts, so `make dev` and CI can run it unattended. It prints the installed path. When the `gitleaks` on `PATH` is a different one, it says so: add the directory to `PATH`, or set `GITLEAKS` to the printed path. A `~/.local/bin` the script creates reaches `PATH` only in a new login shell, and only where the shell profile adds it, as Debian's and Ubuntu's default profile does. macOS does not add it, so add it in the shell profile.

The pin block at the top of the script, `GITLEAKS_VERSION=` followed by one `SHA256_<os>_<arch>=` line per tarball, is a stable format, and so is the output of `sh scripts/install-gitleaks.sh --pins`. An upgrade changes the values, never the names or the form, so an adopting project can copy the script whole each time.

The script was run on x86_64 Linux on 2026-10-04 and installed gitleaks 8.24.2. `scripts/test-install-gitleaks.sh` proves, without the network, that it refuses a tampered tarball whether it checks with `sha256sum` or with `shasum -a 256` as on macOS, a failed download, a machine with neither tool, an unknown platform, a missing `HOME`, and a directory where the binary goes. It also proves that each platform requests its own tarball and checks it against its own hash, that a matching tarball installs only `gitleaks` and replaces one already there, and that an interrupted install leaves nothing behind; CI runs it. The script was not run on arm64 Linux or on macOS. Those three hashes were computed from the downloaded tarballs and match the release's checksums file.

To upgrade, change the version and every hash in the script's pin block together. Take each new hash from the downloaded tarball and compare it with the release's `gitleaks_<V>_checksums.txt` before writing it in. That file comes from the same release, so the release is trusted once, at the upgrade, and the pinned hash catches any later replacement of the tarball. Then install the new version and run `sh scripts/test-leak-gate.sh` to prove the rules still fire on it. Nothing else in this repository holds the version or a hash. `node scripts/check-docs.mjs` fails if a hash, a versioned tarball name, a gitleaks release download, a `go install` of gitleaks at a version, or a `rev` on a gitleaks pre-commit hook appears anywhere else. An adopting project re-copies `scripts/install-gitleaks.sh` from this repository, and `scripts/test-install-gitleaks.sh` when it has changed too, then runs the install again. That copy is the only one it keeps.

The job scans every commit the change adds, merge commits included (with git's `-m`, since a plain `git log` shows no changes for a merge), and with git's `--text`, so a `.gitattributes` entry cannot hide a text file's changes as binary. A leak added in one commit and removed in the next still fails. It then scans the whole tree, so existing content is checked against a newly added rule. Every gitleaks call runs without `-v` and prints only through the template. With `-v`, gitleaks prints the line around each match, which can hold a second secret, and prints file paths, which can hold a private value; `--redact` masks only the match itself (gitleaks 8.24.2, run 2026-09-27). Every call also passes `--ignore-gitleaks-allow`, so an inline allow comment suppresses nothing. A Python project whose standard permits reviewed allow comments under `tests/` ([Secret Detection](../code/python-standards.md#secret-detection)) drops that flag from `leaks.yml`, sets `LEAKGATE_HONOR_ALLOW=1` for `scripts/leak-gate.sh` so local runs agree with CI, and keeps the `make security` pragma check, which confines the comments to `tests/`. The opt-in applies to the committed rules only; value rules ignore allow comments always. None of the copied files contains the literal marker, so copying them does not trip that pragma check.

A pull request can weaken its own CI run by editing `.gitleaks.toml`, adding an entry to `.gitleaksignore`, marking files with `.gitattributes`, editing `scripts/install-gitleaks.sh`, which chooses the gitleaks binary the job runs, or editing the workflow. An agent that turns a red check green this way does it by mistake as easily as on purpose. Give those five files required review, for example through `CODEOWNERS`. That review needs more than one maintainer identity. A pull request's author cannot approve it, so in a one-person repository the required review never happens: the change either merges unreviewed through an admin's bypass, which branch protection allows by default, or stays blocked.

### Private Values

The value list is a plain text file with one literal value per line. Blank lines and lines starting with `#` are ignored. Keep it outside every repository. The wrapper turns each value into a case-insensitive literal match on file contents, so a value is never read as a regular expression. It also checks what gitleaks does not read: the path of every file the scanned commits or staged changes touch, including binary, empty, renamed and non-ASCII-named files; in `range` and `history`, the author, committer and message of each commit; and the staged contents of any file git's staged diff shows as binary, whether because of `.gitattributes` or its content. Findings name the list line, never the value. It rejects, by line number only, a line it cannot quote safely: one holding `\E` or `'''`, one that is not valid UTF-8, one with a control character, one shorter than four characters, or one that starts or ends with a non-ASCII space, which usually comes from pasting and would never match. Prefer values of six characters or more: `range` and `history` scan binary content, where a short value can match by chance.

Declare the list with a git config key holding its path. Declared once globally, it applies to every clone on the machine, including a fresh one:

```bash
git config --global leakgate.values ~/.config/leakgate/values
```

A repository whose own name or hosts are in the shared list would fail on every mention of itself. Point that clone at a different list, or opt it out:

```bash
git config --local leakgate.values ~/.config/leakgate/values-for-this-repo
git config --local leakgate.values none
```

With no declaration, or an opt-out, the wrapper runs the committed rules only and prints a line saying value rules were skipped. That is what an outside contributor gets, so nobody is blocked by a file they cannot have. With a declaration, a list that is missing, empty, unreadable or inside the repository fails. A value rule cannot be suppressed by `.gitleaksignore`: the wrapper fails if that file names one.

Keep the list out of a dotfiles repository. A config directory tracked in git puts the list one commit away from being published, and the wrapper warns when the list sits in a git work tree that does not ignore it. It cannot see a bare dotfiles repository used through `git --git-dir=~/.dotfiles --work-tree=~`, since nothing in the list's directory leads git to that repository.

### Running It Locally

The wrapper takes one of four modes:

```bash
sh scripts/leak-gate.sh staged                 # what is staged: run it as a pre-commit hook
sh scripts/leak-gate.sh pre-push               # what a push would send: run it as a pre-push hook
sh scripts/leak-gate.sh range <base>..<head>   # a commit range: a pull request's commits before merging
sh scripts/leak-gate.sh history                # every ref, and commit and tag messages
```

To run it on every commit, make it the clone's pre-commit hook. The main checkout and every worktree of a clone share one hooks directory, so the hook also runs on branches that predate the gate. Where the commit's parent has no `scripts/leak-gate.sh`, the hook skips the check with a message instead of refusing the commit. Where the parent has the script but the working tree does not, because the commit deletes or renames it or a sparse checkout leaves `scripts/` out, the hook refuses the commit; removing the gate on purpose takes `git commit --no-verify`. `git rev-parse --git-path` finds the hooks directory in a worktree too, where `.git` is a file:

```bash
hook="$(git rev-parse --git-path hooks)/pre-commit"
cat > "$hook" <<'EOF'
#!/bin/sh
[ -f scripts/leak-gate.sh ] && exec sh scripts/leak-gate.sh staged
if git cat-file -e HEAD:scripts/leak-gate.sh 2>/dev/null; then
  echo "leak-gate: HEAD has scripts/leak-gate.sh but the working tree does not; commit refused" >&2
  exit 1
fi
echo "leak-gate: this branch has no scripts/leak-gate.sh; check skipped" >&2
EOF
chmod +x "$hook"
```

The hook runs whichever `scripts/leak-gate.sh` the checked-out branch holds, on the machine that holds the list. On a branch you did not write, such as a contributor's pull request checked out to push a fixup, that is code you have not reviewed running where the list is. Commit with `--no-verify` and run the pre-merge check below from the default branch's checkout instead.

**Before merging a pull request**, a maintainer who holds the list runs the value rules over its commits. Run from the default branch's own checkout, never from the pull request's: the pull request can edit the wrapper, `.gitleaks.toml` and `.gitleaksignore`, and this machine holds the list. A mistaken edit there would make the check pass on the pull request's own terms, and running the default branch's copy costs nothing, so the rule holds whatever the author intended.

```bash
git fetch origin pull/<N>/head:refs/leakgate/pr-<N>
sh scripts/leak-gate.sh range origin/main..refs/leakgate/pr-<N>
```

It exits 0 when clean, 1 when it finds a leak, and 2 on a usage, list or gitleaks error.

**With the pre-commit framework.** A repository whose hooks run through the [pre-commit](https://pre-commit.com) framework uses an entry in its `.pre-commit-config.yaml` instead of the hand-written hook, because `pre-commit install` owns the same `.git/hooks/pre-commit` file. Use one form per hook. `pre-commit install` renames a hand-written hook to `pre-commit.legacy` and still runs it, so the gate would run twice; `pre-commit install -f` replaces it instead. The entry runs the same wrapper with the gitleaks installed in [Adopting the Gate](#adopting-the-gate), so CI, the hooks and a maintainer's own runs share one pinned binary. The framework reads each branch's own `.pre-commit-config.yaml`, so a branch that predates the entry does not run it and needs no guard. A branch with no `.pre-commit-config.yaml` at all is the framework's own matter (`pre-commit install --allow-missing-config`).

```yaml
repos:
  - repo: local
    hooks:
      - id: leak-gate
        name: leak gate
        entry: sh scripts/leak-gate.sh staged
        language: system
        pass_filenames: false
        always_run: true
        stages: [pre-commit]
      - id: leak-gate-pre-push
        name: leak gate (pre-push)
        entry: sh scripts/leak-gate.sh pre-push
        language: system
        pass_filenames: false
        always_run: true
        stages: [pre-push]
```

```bash
pre-commit install --hook-type pre-commit --hook-type pre-push
```

`pass_filenames: false` is there because the wrapper reads git's index itself. `always_run: true` is there because, without it, the framework skips a hook when no changed file matches, and that would skip a commit that only deletes files. The `stages` name needs pre-commit 3.2 or later. A project that sets `LEAKGATE_HONOR_ALLOW=1` (see [Adopting the Gate](#adopting-the-gate)) uses `entry: env LEAKGATE_HONOR_ALLOW=1 sh scripts/leak-gate.sh staged`, and the same prefix for `pre-push`. The framework shows a passing hook's output only with `--verbose`, so confirm once that the value rules run, with `pre-commit run leak-gate --verbose`: the line saying value rules were skipped must not appear on a machine that holds the list. The entry checks commits only. `pre-commit run --all-files` runs it against an empty index, so it reports no leaks having scanned nothing. CI's coverage comes from `leaks.yml`.

**Before pushing**, the `pre-push` mode scans every commit the push would give the remote: commit messages, author and committer identities and paths with the value rules, and file contents with every rule. It is the only local check of a commit message, and of a commit made with `--no-verify`. For each ref it scans the pushed commits, less the remote's old commit for that ref, less the commits on the remote's tracking refs. So an existing branch scans what is new, a new branch scans the commits that remote had on no branch when it was last fetched, a force push scans what the remote lacks, and a deletion scans nothing.

The tracking refs are trusted only for a configured remote that pushes where it fetches from, whose name has no `/`, and whose name no other remote's name extends with a `/`. A push to a URL, to a remote with a separate `pushurl`, to a remote named like `origin/private`, or to `origin` beside such a remote has no exclusion, so it scans everything the pushed commits reach, as `history` would. A remote with several `url` values pushes to each but fetches from the first, and the check trusts its tracking refs for all of them; give such a remote one URL, or push to each by URL. The check also assumes `refs/remotes/<name>/` holds only that remote's refs, which a custom `fetch` refspec on another remote, or refs left behind by deleting a remote's config section by hand, would break. The same happens with a remote never fetched, or an empty new remote. Such a push refuses on any finding already in the history, not just on new ones. When the remote already has that history, `git fetch <remote>` first clears it. For an empty remote, run `sh scripts/leak-gate.sh history`, review what it finds, and push with `--no-verify`. Tracking refs that are out of date work the same way. After a remote's URL changes, or after a history rewrite removes a commit from the remote, run `git fetch --prune <remote>` before pushing, or old tracking refs can hide commits from the check.

With the pre-commit framework, the `leak-gate-pre-push` entry above does this. The framework passes its hooks only one ref of a push (pre-commit 4.6.2): the first that is not a deletion and not a ref whose old commit is not here and that adds nothing new, even when that ref sends nothing, as a force push that rewinds a branch does. So `git push --all`, `git push --tags`, or `git push --follow-tags` with a new tag gets only one ref scanned. Push one ref at a time, or use the hand-written pre-push hook, which sees every ref. For a new branch the framework works out the commits already pushed from git's own `--remotes=<name>` match, even when the remote has a `pushurl` or a name that reaches another remote's refs, so in this form such a push is scanned only from those commits on. Run by hand as `pre-commit run --hook-stage pre-push`, the entry refuses, because the framework then passes it no refs.

To run it as a hand-written hook, install it the same way as the pre-commit hook. It skips with a message where the checked-out branch has no `scripts/leak-gate.sh`, or one too old to have the `pre-push` mode. It refuses where `HEAD` has the script but the working tree does not. Like the pre-commit hook, it runs the checked-out branch's wrapper whatever is being pushed, so a skip covers the whole push.

```bash
hook="$(git rev-parse --git-path hooks)/pre-push"
cat > "$hook" <<'EOF'
#!/bin/sh
if [ -f scripts/leak-gate.sh ]; then
  grep -q 'pre-push)' scripts/leak-gate.sh && exec sh scripts/leak-gate.sh pre-push "$@"
  echo "leak-gate: this branch's scripts/leak-gate.sh has no pre-push mode; push not checked" >&2
  exit 0
fi
if git cat-file -e HEAD:scripts/leak-gate.sh 2>/dev/null; then
  echo "leak-gate: HEAD has scripts/leak-gate.sh but the working tree does not; push refused" >&2
  exit 1
fi
echo "leak-gate: this branch has no scripts/leak-gate.sh; push not checked" >&2
EOF
chmod +x "$hook"
```

To pair the framework's pre-commit entry with the hand-written pre-push hook, leave `leak-gate-pre-push` out of `.pre-commit-config.yaml` and install the framework for pre-commit only, then install the block above:

```bash
pre-commit install --hook-type pre-commit
```

### Guarding Agent Sessions

The gate checks what goes into git. Agent sessions also post text to GitHub directly: pull request titles and bodies, issue bodies, comments and review text. `scripts/claude_leak_hook.py` is a Claude Code `PreToolUse` hook that runs before every Bash command a session runs and applies the value list to that text. Like the rest of the gate, it guards against mistakes, an agent's included. It does not stop a session that sets out to get around it.

It denies two kinds of command, with a message saying why and what to do instead:

- **Outbound text holding a listed value.** This covers `gh pr|issue create|edit|comment`, `gh pr|issue close|reopen --comment`, `gh pr review`, `gh release create|edit`, and `gh api` calls that write: any method other than GET, or any field or `--input`. The hook matches the command's text, heredocs and comments included, and the contents of every file passed as the body (`--body-file`, `-F`, `--notes-file`, `gh api -F key=@file`, `--input`). Words that only name a file or a directory are not matched, because `gh` sends a file's contents, never its path: those file operands, redirect targets, and `cd`, `pushd` and `popd` operands. Nor is the repository a write is addressed to, as the paragraph on the address below sets out. Every other word is, including a path after `git -C`, `env -C` or `mkdir -p`, a release asset path (`gh` sends the file's name), and a path in a script nested more than three levels deep, where a body file after an unquoted `$(...)`, a `<(...)` or a `>(...)` is not read either. Name such a path relative to the session's directory, or use it in a separate step. Two things are matched whole, paths included, because the hook cannot split them reliably: a command holding `$'…'` quoting, and the text after a heredoc whose delimiter or terminator the hook cannot read. A command whose `$(...)`, `<(...)` or `>(...)` does not close where the hook can tell, as with a lone parenthesis inside its quotes, is denied. Matching is literal and case-insensitive, and the message names the list line, never the value. To resolve a relative body file, the hook follows `cd`, `pushd` and `popd` in the command, including a `cd` to a glob that matches exactly one directory, and the denial says when it could not follow one. A body file that does not exist yet, or that the same command writes, is denied unless the command writes it only from a heredoc, whose text the hook reads from the command. `sed -i`, `gsed -i` and `perl -i`, in all their spellings, count as writing every file they name. An interpreter run anywhere in the command counts as writing every file, because the hook cannot read what its code writes: `python`, `pypy`, `node`, `nodejs`, `ruby`, `perl`, `php` and `lua`, with or without a version such as `python3.12` or `ruby3.1`, and `deno`, `bun`, `luajit`, `Rscript`, `awk`, `gawk`, `mawk` and `nawk`, in any letter case, whether its code is inline, in a heredoc or in a file. So do:
  - a shell such as `bash`, unless it plainly runs one `-c` script: it counts when it runs a script file or standard input, reads a startup file (`--rcfile`, `-rcfile`, or `BASH_ENV`, `ENV` or `ZDOTDIR` set as a prefix or with `export`, `declare`, `typeset`, `readonly` or `local` anywhere in the command), or takes any option other than `-c`, `-e`, `-u`, `-x`, `-v`, `-l`, `-o` with its value, and `--`, which includes `+c`; and a script read with `source` or `.`;
  - a script run by its path, such as `./fix.py`, with one of the extensions `.py`, `.pyw`, `.sh`, `.bash`, `.zsh`, `.ksh`, `.js`, `.mjs`, `.cjs`, `.jsx`, `.ts`, `.mts`, `.cts`, `.tsx`, `.rb`, `.pl`, `.php`, `.lua`, `.r` or `.awk`;
  - a program named when the command runs, as in `$PY fix.py`, `"$(which python3)" fix.py` or `bash -c "$CMD"`;
  - a script nested more than three levels deep, which the hook does not read.

  With one of these in the command, every body file it sends is denied, one written from a heredoc included. A command that sends no body file, such as one with only an inline `--body`, is unaffected. A body file that is itself a process substitution, as in `--body-file <(cat f)`, is denied too, because its text is made when the command runs. So is a body file that is not a regular file, such as a FIFO or a device, and one over 10 MiB. Write the file in one step and post it in the next. Commands after shell keywords such as `then` and `do`, inside `$(...)`, backticks, `<(...)` or `>(...)`, and inside `sh -c`, `eval` or `env -S` are checked like any other (in a shell, every word after the first `-` or `+` option word holding a `c`, as in `-c`, `-lc` or `+c`, is read as a candidate script), as are commands after `builtin`, `coproc`, or `function` and its name, and a `<(...)` or `>(...)` does not split the command around it, so the options after it are read with the command.
- **Switching the git-side gate off.** This covers `--no-verify` on any git command, `git commit -n`, `git -c core.hooksPath=…`, a `git config` write of `core.hooksPath`, and `SKIP=` on git or pre-commit, which is how the pre-commit framework skips a hook.

**The address is left out.** The repository a write is addressed to says where the text goes, and GitHub already has that name, so a listed value in it is not matched ([#153](https://github.com/rmorison/engineering-standards/issues/153)). Two things count as the address, and nothing else:

- for `gh api`, the `<owner>/<repo>` of an endpoint that starts `repos/<owner>/<repo>` or `/repos/<owner>/<repo>`. The rest of the endpoint, query string included, is matched: it can hold a file name, a branch or a label;
- for the other writes above, the `<owner>/<repo>` given to `-R` or `--repo`, as `-R o/r`, `-Ro/r`, `-R=o/r`, `--repo o/r` or `--repo=o/r`, before or after the subcommand. A host in front of it is matched.

Anything the hook isn't sure is the address is matched, so a listed value there is denied:

- a name that isn't a plain `<owner>/<repo>`, or an endpoint written as a full URL;
- an address right after an option that may take it as its value, as in `--body --repo=o/r`. The hook knows the common options that take no value, such as `--draft` and `--paginate`; after any other option, or a cluster such as `-dw`, the address counts as text;
- any address, when an option other than a plain `-R` or `--repo` comes before the subcommand, as in `gh pr -d create -R o/r`;
- an address after a word the shell may build (one holding a `$`, a backtick or a `{`, or a glob) or after `--`, and any address in a command that holds a carriage return;
- any address inside backticks or in a script another program runs, such as `bash -c`, `eval`, `env -S` or `watch`. One inside `$(...)` is left out as usual;
- the same name anywhere else: a title, body, field or file, a pull request URL, a `GH_REPO=` prefix, or another command on the line, one that only reads included.

If a clean post is denied, run `gh` by itself and put the address first: `gh pr create -R o/r …`, `gh api repos/o/r/… …`.

It reads the global list only, `git config --global leakgate.values`. The text goes to GitHub, not into the clone, and `gh -R` can target any repository, so a clone's `--local` setting, `none` included, does not apply. With no global list declared, or `none`, it allows outbound commands and says value rules were skipped. With a declared list that is missing, unreadable or empty, or that holds a line the wrapper would reject, it denies outbound commands until the list is fixed. It reads the list exactly as the wrapper does, and `scripts/test_claude_leak_hook.py` runs both over the same lists.

Post GitHub text with `--body-file`, from a file written in an earlier step, rather than inline. The hook then sees the whole text in one place, and so does a reviewer.

The uses of `--no-verify` in [Running It Locally](#running-it-locally), such as committing on a branch you did not write, removing the gate on purpose, or pushing to an empty remote, are for a person outside an agent session. Inside one, the hook denies them.

**Installing.** Claude Code's user settings belong to one OS account, so each account that runs agent sessions installs the hook and declares its own value list. The hook needs `python3` 3.10 or later, and git. Copy the script out of the default branch's checkout of this repository, never a pull request's, so that checking out another branch cannot change what guards the machine:

```bash
mkdir -p ~/.claude/hooks && install -m 755 scripts/claude_leak_hook.py ~/.claude/hooks/claude_leak_hook.py
```

Then add this entry to `~/.claude/settings.json`, merged with any `hooks` already there:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "python3 \"$HOME/.claude/hooks/claude_leak_hook.py\" || exit 2"
          }
        ]
      }
    ]
  }
}
```

Claude Code blocks a call only when a hook exits 2, so `|| exit 2` makes a broken install deny every Bash command rather than allow them. If that happens, fix `python3` or the copied script, or remove the entry. Copy the script again whenever it changes on the default branch.

To also keep agent sessions from merging or changing repository settings, install the policy hook beside this one: see [Guarding Repository Authority](#guarding-repository-authority).

The copy command and the settings command were run on 2026-10-04 under bash 5.1 on Linux with Python 3.10, against a scratch home directory. The installed hook denied a listed value and `git commit -n` and allowed clean text. With `python3` missing, the script missing, a planted import failure or a planted syntax error, it denied every command. They were not run under zsh or on macOS.

**What it does not see:**

- GitHub MCP write tools. They are not scanned yet.
- Text produced when the command runs, as in `--body "$(cat f)"`, `--body "$X"`, or a pipe into `--body-file -`, `>(gh … --body-file -)` included, including a path the shell expands, such as `$(pwd)` or `$PWD`, and text encoded so it no longer matches literally, such as `\u` escapes in a JSON `--input` file.
- A body file the hook resolves differently from the shell: a relative path after a change of directory it cannot follow, such as a `cd` to a variable or inside a subshell, a `cd` before a `$(...)` that names a relative file, which the hook resolves from the directory the command started in, or a `$VAR` path the command itself reassigns. It usually resolves to no file and is denied.
- A named fd redirect such as `{fd}< file`, which the hook reads as standard input, so it scans that file in place of the one `--body-file -` reads. An fd number joined to a redirect, such as `3< file` or `2>/dev/null`, is read as part of it. `--body-file -` is read only from a plain `<` or `0<` file, a heredoc or a here-string. Any other redirect onto standard input (`<>`, `<&N`, `0>&N`, `<&-`, or `<` from `/dev/stdin`, `/dev/fd/N` or `/proc/*/fd/N`) is denied, and so is a redirect on a compound command, as in `{ gh … --body-file -; } <f`, `( … ) <f` or `while …; done <f`. A redirect on a command that runs `gh` inside it is not followed, as in `sh -c 'gh … --body-file -' <f`, `eval '…' <f` or a function call `f <f`; the hook reads no file for that `-`. A here-string `<<<` is a redirect whose text the hook matches.
- A body file given in a cluster of short flags, such as `gh pr create -dF body.md`. The hook does not read it, so its contents are not scanned.
- A startup file the hook can't see being set: `BASH_ENV`, `ENV` or `ZDOTDIR` exported by an earlier command, or already in the session's environment, which a later `bash -c` sources.
- A body file another program rewrites in the same command, such as `yq -i`, `ed`, `ex`, `sed`'s `w` command, `sort -o`, `sponge`, `prettier --write`, `dd of=`, `truncate`, `patch`, `rsync`, `git checkout` or `git restore`, `curl -o` or `wget -O`. So is one rewritten by an interpreter the hook does not recognise: one reached through a runner it does not unwrap, such as `uv run`, `npx` or `make`, or through `xargs` or `find -exec`, an interpreter not named above, a script run by its path with an extension not listed above or none, a script run by its bare name from `PATH`, and GNU `sed`'s `e` command or `s///e` flag, which run shell commands. The hook reads the file as it is before the command runs.
- The contents of release assets.
- Commands run through `xargs` or `find -exec`, other GitHub clients such as `curl`, and `gh` subcommands outside the list above, such as `gh gist create`, `gh repo edit --description` and `gh pr merge --body`.
- Forms that take intent: abbreviated long options such as `--no-veri`, combined short flags such as `-nm`, config set through `GIT_CONFIG_COUNT` and `GIT_CONFIG_KEY_<n>` variables, editing or deleting the hook file or its settings entry, and wrapping a command in `eval`, a nested shell such as `bash -lc`, or a wrapper such as `sudo` or `nice`, or spelling an override as `-ccore.hooksPath` or a separate `--config-env`. The hook catches some of the wrapped and respelled forms, but nothing tests that it does. `scripts/test_claude_leak_hook.py` pins the first three, and the `$(...)`, pipe, `sort -o`, `uv run`, `xargs`, named-fd, `sh -c` and function-call standard-input, `gh pr merge`, `gh gist create` and `curl` forms above, as still allowed, so a change that starts denying one fails until this list is updated.
- A clone whose `.claude/settings.json` or `.claude/settings.local.json` sets `"disableAllHooks": true`. Claude Code reads that setting after [settings precedence](https://code.claude.com/docs/en/hooks) applies, and project settings override user settings, so the hook does not run in that clone. Only hooks in managed settings ignore it.
- A session on a machine or account without the hook, and text a person posts through the web UI.

### What the Gate Cannot See

- **Commits made without the value rules.** Commits from an outside pull request, a web edit, or a CI job that commits never ran value rules. The maintainer's pre-merge run keeps such a value off the default branch. In a public repository the value is already published once the pull request exists, so a hit at that point follows the remediation below.
- **Commits the hook skipped.** The pre-commit hook skips on a branch whose parent commit has no `scripts/leak-gate.sh`, and `--no-verify` skips it anywhere outside an agent session that has [the agent-session hook](#guarding-agent-sessions). The hand-written pre-push hook skips the whole push, every ref included, when the checked-out branch has no wrapper or one without the `pre-push` mode; the pre-push check otherwise covers commits made with `--no-verify`. CI's commit scan still reports credential and shape findings in such a commit, but only after the push, when a public repository has already published it, and CI never runs value rules. For a pull request, the maintainer's pre-merge run covers value rules; a direct push has no second check.
- **Commit messages, pull request bodies, and branch and tag names.** gitleaks scans file contents. The wrapper adds paths, commit identities and, before a push, commit messages. Only the going-public sweep below checks ref names and annotated tag messages; a pushed tag is scanned only for the commits it adds, so a tag on a commit the remote already has has nothing to scan. CI checks none of them. Only [the agent-session hook](#guarding-agent-sessions) checks pull request bodies, and only for the `gh` commands it covers, on a machine where it is installed.
- **Later refs of a push, in the pre-commit framework's form.** The framework passes its pre-push hooks only one ref of a push. The hand-written pre-push hook sees every ref.
- **Files on gitleaks' default path allowlist.** Lock files, images and vendored paths are not scanned by the credential or shape rules; `package-lock.json` hid a home path in a test on 2026-09-27. The value rules do scan the text among them, such as lock files, because the generated value configuration does not extend the defaults. `scripts/test-leak-gate.sh` pins both behaviours.
- **Binary file contents, in part.** CI's commit scan and the wrapper's `range` and `history` pass `--text`, so every rule reads each changed file whatever git or `.gitattributes` calls it. CI's tree scan and the wrapper's committed rules in `staged` mode skip content that really is binary, such as an image or a PDF. In `staged` mode the value rules still match its bytes, and the wrapper always checks paths.
- **Allowlists on staged files git shows as binary.** The wrapper scans those from a temporary copy, so a path allowlist or `.gitleaksignore` fingerprint for them does not apply. A false positive there is cleared by fixing the file or its attributes, not by allowlisting.
- **Git LFS contents.** Only the pointer file is committed or checked out, so no rule reads what LFS stores.
- **Names on gitleaks' default global allowlist.** Extending the default rules also inherits an allowlist of placeholder-looking and path-shaped values, so the home-directory rule misses some user directory names, such as one letter repeated. `scripts/test-leak-gate.sh` pins that case.
- **Anything the rules do not describe.** A new kind of leak passes until a rule for it exists.

### When a Leak Is Found

- **A credential:** rotate it at the provider first, then remove it from the tree. It is compromised from the moment it was pushed. A history rewrite is worth considering only after rotation, and it does not retract what has already been fetched or served.
- **Anything else:** remove it from the tree going forward. A history rewrite changes every commit SHA, invalidates every clone, and does not retract what GitHub already serves from pull request refs, so it rarely pays for a value that grants no access.

### Why the Gate Is Separate from `check_secret_refs.py`

`scripts/check_secret_refs.py` holds the [Secrets](../code/python-standards.md#secrets) rule: every line of a committed `secret-refs.env` is a reference into a secret manager. That check allows only what it recognises in one dotenv file type and reads lines the way python-dotenv does. The leak gate is the opposite shape: it rejects what it recognises, in every file and commit. They share no logic, so they stay two checks.

## Guarding Repository Authority

These standards assume a human in the loop: the **operator**, who signs off on agent work and owns repository settings, rulesets and branch protection. On Track 1, the default, the operator also merges, in the GitHub web UI. Agent sessions build, push their own branches and open pull requests; they don't merge or change settings. On Track 1, every session posts as the operator's account, though, so GitHub cannot tell a session from the operator, and a ruleset bypass that covers the operator covers every session. `scripts/claude_policy_hook.py` is a Claude Code `PreToolUse` hook that keeps the merge and the settings with the operator. On Track 2, a lead merges once the operator has approved on GitHub, under a ruleset that requires that approval (under **Roles**, below). Like [the agent-session leak hook](#guarding-agent-sessions), it guards against mistakes, such as an agent that "finishes the job" by merging or loosens a setting to get a check to pass. It does not stop a session that sets out to get around it.

It applies to every agent session on the machine, the operator's own included. A session with no role is denied everything below, so a role marker that goes missing never lets anything through. The operator merges and changes settings in the web UI, or in a terminal outside Claude Code, which the hook never sees.

It denies these, with a message saying the operator does them and the session should say what it needs and stop:

- **Merging.** `gh pr merge`, with any flags, except for a Track 2 lead (under **Roles**, below); `gh api` writes to `repos/{owner}/{repo}/pulls/{n}/merge` and `repos/{owner}/{repo}/merges`; and the GraphQL mutations `mergePullRequest`, `enablePullRequestAutoMerge`, `enqueuePullRequest` and `mergeBranch`.
- **Settings.** `gh repo edit`, `gh repo delete`, `gh repo rename`, `gh repo archive`, `gh repo unarchive`, `gh repo deploy-key add|delete`, `gh secret set`, `gh secret delete`, `gh secret remove`, `gh variable set`, `gh variable delete`, `gh workflow enable` and `gh workflow disable`. Also `gh api` writes to `repos/{owner}/{repo}` itself, to `branches/{branch}/rename`, and to its `transfer`, `topics`, `collaborators`, `teams`, `hooks`, `keys`, `environments`, `pages`, `actions/permissions`, `actions/secrets`, `actions/variables`, `vulnerability-alerts`, `automated-security-fixes` and `private-vulnerability-reporting` paths, and the GraphQL mutations `updateRepository`, `archiveRepository` and `unarchiveRepository`.
- **Rulesets and branch protection.** A `gh ruleset` verb other than `list`, `view` or `check` (none writes today); `gh api` writes to `repos/{owner}/{repo}/rulesets`, `orgs/{org}/rulesets` and `repos/{owner}/{repo}/branches/{branch}/protection`; and the GraphQL mutations `createBranchProtectionRule`, `updateBranchProtectionRule`, `deleteBranchProtectionRule`, `createRepositoryRuleset`, `updateRepositoryRuleset` and `deleteRepositoryRuleset`.
- **Moving the default branch.** A `git push` that reaches the remote's default branch by any route: a refspec naming it (`main`, `refs/heads/main`), a `<src>:<dst>` refspec whose destination is it, either with a leading `+`, `--all`, `--branches`, `--mirror`, and a bare `git push` while the current branch is the default or tracks it. Also `gh api` writes to `repos/{owner}/{repo}/git/refs` and `merge-upstream`; a `gh api` write to `repos/{owner}/{repo}/contents/{path}` whose `branch` field is missing, names `main` or `master` or the clone's default, or is built at run time; `gh repo sync` with a remote repository; and the GraphQL mutations `updateRef`, `updateRefs` and `createCommitOnBranch`. The default branch is read from the clone's `refs/remotes/<remote>/HEAD`, or is `main` and `master` when that is not set. A push whose destination the hook cannot work out, such as a refspec in a variable, is denied.
- **GitHub MCP tools** whose names merge a pull request, update, delete, archive or transfer a repository, or change branch protection or rulesets, and `push_files`, `create_or_update_file` and `delete_file` on `main`, `master` or no branch. No GitHub MCP server runs on the agent hosts today; this is a name rule.

**Commands inside commands.** The hook checks what other commands run, as if the session ran it itself: the command `xargs`, `find -exec` (and `-execdir`, `-ok`, `-okdir`), `script -c`, `watch` and `flock` run, a `sh -c` or `env -S` script among them, though only the words written in the command, not the arguments `xargs` and `find` add when they run (so a Track 2 lead's `gh pr merge` is denied when `xargs`, `find -exec` or `watch` runs it, or a script given to `script -c` or `flock -c`, while a plain `flock f gh pr merge`, which runs it once as written, is read like `timeout`; and so is `gh` with a `merge` or `api` word anywhere in the words of `xargs` or `find`); a command after `setsid`, `stdbuf`, `ionice`, `chrt` or `taskset`, as after `env`, `sudo`, `timeout` and `nice`; and a script a shell or `source` reads on standard input, from a here-string (`bash <<<'…'`), a heredoc it reads itself (`bash <<'EOF'`, also in a group such as `{ bash; } <<'EOF'`), or a heredoc piped into it (`cat <<'EOF' | bash`). `parallel`, `sem`, `parset` and `env_parallel` are denied outright, for every role, wherever they run: their command and options can come from `$PARALLEL`, `~/.parallel/config` or `-J` profiles, which the hook can't see. Use `xargs -P` instead. `command -v` and `command -V` only print what a name is, so `command -v parallel` is allowed; `command parallel` runs it and is denied. A program name the shell builds is denied for every role wherever the hook reads a program name: on its own, after a wrapper such as `env` or `timeout`, under a runner, under `watch`, or as a `sh -c` script's `$0` or first argument. That is a name with an unquoted glob (`{gh,}`, `/usr/bin/[g]h`), an extglob's `@(`, `+(`, `!(`, `?(` or `*(` whatever `shopt` says, `$'…'` or `$"…"` (`$'gh'`, `$"g"it`), or a tilde with no `/` after it (`~`, `~-`, `~+`, `~2`, `~user`), whose text comes from `$HOME`, `$OLDPWD`, `$PWD`, the directory stack or a user's home. A path that starts with `~/` stays allowed. The denial says to rephrase and write the name out in full. Under `xargs` and `find -exec`, any word built that way is denied too, so the harmless `xargs grep x *.md` and `xargs -I{} cp {} ~` are denied; run `grep x *.md` on its own, or write `~/` or `"$HOME"`, instead. An array element's assignment, as `a[$i]=1`, is not a program name. A `sh -c` script decides which of its arguments runs, as with `"$@"`, `shift; "$@"` or `"${@:2}"`, so the hook checks its `$0` and the words after it as a command, from `$0` and from the first argument, and then denies, for every role and with the rephrase message, any `gh`, `git`, shell, runner or built word among them; `$0` may name a shell, as the usual `sh` does. So the harmless `sh -c 'echo "$1"' sh gh` is denied too; pass such a word some other way. The hook finds the script as bash does: every option comes before it, `-c` among them anywhere, as in `bash -c -e '…'`; `-o`, `+o`, `-O` and `+O` take the next word; `--` or `-` ends the options. Because the hook can't always tell where a runner's options or an `-exec` end, `gh`, `git`, a shell, or another runner (`xargs`, `find`, `parallel`, `sem`, `parset` or `env_parallel`), anywhere in the words of `xargs` or `find -exec`, other than as the command the hook found at the start, is denied for every role, and so is a word there that holds a space and `gh` or `git push`. A word with a space that names a shell anywhere in it, as `env -S 'timeout 5 sh -c …'`, counts as a shell. A shell and `gh` or `git` in the same runner's words are denied together, wherever they sit. Such commands are denied even when harmless, as `xargs grep -n gh` or `xargs echo 'gh pr view 1'`, and the denial says to rephrase them rather than stop: for example `xargs grep -n '[g]h'`, or run `gh` on its own. A Track 2 lead merges with `gh pr merge` written out in full. `watch` runs its command through `sh -c`, its words joined with spaces, unless `-x` (`--exec`) is given, so the hook reads its command both ways, as written and as that script, quotes and all, whatever its options seem to say, and denies it if either reading is denied. Before `gh` or `git`, `xargs` may have only `-0`, `--null`, `-r`, `--no-run-if-empty`, `-n`, `--max-args`, `-P`, `--max-procs`, `-L`, `-d`, `--delimiter`, `-I`, `--replace`, `-i`, `-t` and `--verbose`, each spelled out in full (short ones may be bundled, as `-0n1`); any other, an abbreviation such as `--r=` included, could define a replace string, so it is denied with the rephrase message. Since `xargs` and `find -exec` add arguments when they run, `gh` runs under them only for a read, its command and subcommand written as plain words (`pr view`, `list`, `diff`, `checks` or `status`; `issue view`, `list` or `status`; `run view` or `list`; `repo view`; `release view` or `list`; `search code`, `commits`, `issues`, `prs` or `repos`), and `git` only for `log`, `show`, `diff`, `blame`, `ls-files`, `ls-tree`, `status`, `rev-parse`, `cat-file` or `rev-list`, written right after `git` with no option before it; anything else there, `gh api` included, is denied for every role, with the same rephrase message. A `find -exec` command ends only at `;` or at a `+` right after `{}`, never at an `-exec` inside it; a `+` ends `-exec` and `-execdir` only, and `-ok` and `-okdir` end only at `;`; with `-ok` or `-okdir` anywhere in the command, a `+` ends nothing; and with more than one `-exec`, `-execdir`, `-ok` or `-okdir` word, a value spelled like one included, `gh` or `git` after the first is denied; and a quoted or escaped `;`, as `find`'s `\;`, is a word, never a separator, as a quoted `|` or `>` is. It denies `gh alias set` and `gh alias import`, `gh extension exec`, any `gh` command that isn't one of gh's own (an alias or an extension, which runs a command it can't see, gh's default alias `co` included), and the shell's `alias` builtin with a value that names `gh` or `git`. Finding heredocs is best effort. It looks for one only outside quotes and comments, so a `<<X` in a string or a comment hides no line after it. Where it can't tell whether a `<<` starts one, as inside arithmetic or a `${…}`, it hides nothing and also checks the lines after it as commands. As a safety net, a heredoc body that no command it parsed reads is checked as a command too. A body is otherwise text, but with an unquoted delimiter (`<<EOF`) the shell expands it, running any command substitution in it, so a body that holds `$(`, `$((`, a backtick, or the `${` that opens a command substitution in newer bash, not escaped by a backslash, is denied (a backslash-newline between `$` and `(` still opens one). Quote the delimiter (`<<'EOF'`) to keep the body text; a plain `$VAR` runs nothing and stays allowed. It reads `gh api` paths as GitHub routes them, without a query or fragment, with percent escapes decoded and with empty, `.` and `..` segments resolved, so `repos/o/r//pulls/1/./%6Derge#x` is the merge endpoint. A check that runs past 20 seconds is denied, so no input can keep the hook running until Claude Code gives up on it.

A GraphQL query the hook cannot read is denied too: a query file that does not exist, a query on standard input that is not a heredoc on that `gh` command (a here-string `<<<` does not count), and a query built at run time such as `-f query="$(cat q.graphql)"`.

A `gh api` call writes when its method is not GET, or when it sends a field or `--input` without naming a method. Reads of every endpoint above are allowed, and so is everything else a worker or a lead does: pushing its own branch, `--force-with-lease` included; creating, editing, commenting on, reviewing, closing and reopening pull requests and issues; labels; `gh api` writes to comments, reactions, labels and review threads; and GraphQL mutations outside the list, such as `resolveReviewThread`. The hook adds no permission approval of its own, so an allowed command still goes through the session's normal permission prompts.

**A repository that commits straight to its default branch.** A notebook or personal repository with no pull requests, such as a private repository on the free plan, which can't have rulesets, needs agents to push to its default branch. A person exempts that clone once, in a terminal outside Claude Code:

```bash
git config --local agentpolicy.allowDefaultPush true
```

The hook then allows pushes to the default branch from that clone. It still denies merges and settings writes there, and it denies any session writing `agentpolicy.allowDefaultPush`, with `git config` or `git -c`.

**Roles.** Every policy denial goes through one decision point in the script, with a table of roles, what each is granted, and the merge track each grant needs. The table has one grant, described next. `coordinator` and `worker` are rows with no grants, and any other role, or none, is granted nothing. The hook reads the role only from `CLAUDE_AGENT_ROLE` in its own environment, which is the environment the session's Claude Code process starts with. It never reads the role from the command. A call the hook cannot check, such as an unreadable GraphQL query or input that is not a command, is denied outside that table, so no role is ever let through unchecked. `python3 "$HOME/.claude/hooks/claude_policy_hook.py" --whoami` prints the role, the track and what is granted.

**A Track 2 lead merges.** A project picks one of two merge tracks, as the agent team workflow's [§ 11 Merge authority](./agent-team-workflow.md#11-merge-authority) sets out. On Track 1, the default, the operator merges. On Track 2, an agent identity authors each pull request, the operator approves it on GitHub, and the project's lead merges after that approval. A session's track is in `CLAUDE_MERGE_TRACK`, in the same environment as its role. Only the operator sets it, when starting the lead, outside any agent session:

```bash
CLAUDE_AGENT_ROLE=lead CLAUDE_MERGE_TRACK=2 claude
```

Only the exact value `2` is Track 2. A missing, empty or unrecognised value, such as `1`, `two` or ` 2`, is Track 1. Like the role, the hook reads the track only from its own environment, so setting it in a command never changes what that session is granted.

A process inherits its parent's environment, so a session started from a Track 2 lead's shell, such as a worker started with `claude --bg`, is a Track 2 lead to the hook unless its start command says otherwise. Start every session with its own role and with the track unset:

```bash
env -u CLAUDE_MERGE_TRACK CLAUDE_AGENT_ROLE=worker claude --bg --agent agent-team:worker
```

`--whoami` in the new session shows what it holds.

**Only the operator sets the track.** A session that set `CLAUDE_MERGE_TRACK` for a child it starts, as in `CLAUDE_AGENT_ROLE=lead CLAUDE_MERGE_TRACK=2 claude -p …`, would make that child a Track 2 lead. So the hook denies every agent command that sets it, to every role, in every form it parses:
- the name followed by an assignment operator (`=`, `+=`, `:=` and the others), or with `++` or `--` against it, anywhere in the command's words, also when brace expansion builds it (`CLAUDE_MERGE_TRAC{K,}=2`, `CLAUDE_MERGE_{TRACK,X}=2`, `CLAUDE_MERGE_TRAC{J..L}=2`). A word with more than 256 brace forms that holds `=` counts as setting it. That covers an assignment alone or before a command, after `env`, `sudo`, `xargs` or `setsid`, or as an option's value such as `tmux -e`. It also covers `let`, `(( ))`, `$(( ))`, an array subscript, `${CLAUDE_MERGE_TRACK:=…}` and `${v:CLAUDE_MERGE_TRACK=…}`;
- a JSON key `"CLAUDE_MERGE_TRACK":`, or an unquoted key `CLAUDE_MERGE_TRACK:` as `jq` and YAML write it (but not `${CLAUDE_MERGE_TRACK:-…}`, which reads it), after decoding `\u` escapes, as in a settings `env` block passed inline to `claude --settings` or written by `jq` or `printf`, in any command but a search (`grep`, `rg`, `ag`, `ack`, `git grep`);
- a word whose name part the shell could still expand to it, where a setter reads `NAME=value`: one with `$` or a backtick before its `=` (`export ${X}=2`, `export $(echo …)=2`, `export $'…=2'`), or a glob or brace that matches the name (`env CLAUDE_MERGE_TRAC?=2`, `CLAUDE_MERGE_TRAC[K]=2`), as the program's word (where `env` stops), as an argument to `export`, `declare`, `typeset`, `readonly`, `local`, `env`, `sudo` or `let`, or as an option's value; a glob that matches it is denied in any word;
- a redirect target that reads as setting it, as in `: > 'CLAUDE_MERGE_TRACK=2'`, which a glob could then pick up;
- an assignment whose value names it, which points a nameref at it (`r=CLAUDE_MERGE_TRACK`);
- `export`, `declare`, `typeset`, `readonly`, `local`, `let`, `for`, `select`, `read`, `mapfile`, `readarray`, `getopts` or `wait` with a word that names it, as in `declare -n r=CLAUDE_MERGE_TRACK` or `getopts 2 CLAUDE_MERGE_TRACK`;
- `printf -v CLAUDE_MERGE_TRACK`, and a `printf` format that puts the name in a key or an assignment (`printf '{"%s":"2"}' CLAUDE_MERGE_TRACK`);
- a word naming it after `setenv`, `set-environment` or `import-environment`, as in `tmux setenv`, `tmux set-environment -g`, `screen -X setenv`, `launchctl setenv` and `systemctl --user import-environment`;
- any mention of it in a `fish`, `csh` or `tcsh` command, whose scripts the hook doesn't parse.

The same forms are denied inside `sh -c` and `env -S`, in every command the hook checks inside another (under **Commands inside commands**, above), and in a command the hook can't split into words. A here-string or heredoc that a shell or `source` runs is denied if its text names the variable at all, since that text is a script. These stay allowed:
- `env -u CLAUDE_MERGE_TRACK`, `unset`, `declare -p`, `declare +x` and `typeset +x`, and `export -n` with no assignment;
- reading it as `$CLAUDE_MERGE_TRACK`, `${CLAUDE_MERGE_TRACK}`, `${#…}`, `${!…}`, or an expansion such as `${CLAUDE_MERGE_TRACK-=}` that doesn't assign;
- naming it without an assignment in another command's arguments, as `grep` does;
- setting `CLAUDE_AGENT_ROLE`, since a role without the track is granted nothing.

The rule is broad on purpose. Text that reads `CLAUDE_MERGE_TRACK=…` or `CLAUDE_MERGE_TRACK:` is denied even inside an argument, such as a pull request body or commit message passed inline or a pattern given to `grep`, and so is `export X=CLAUDE_MERGE_TRACK`. Search for the bare name, reword the text, or put it in a file (`-F`, `--body-file`). This guard is best effort. A script, an interpreter, or a file the session writes and then runs can still set the variable, by the same routes listed under what the hook does not see. So can a settings file passed to `claude --settings` by its path, or written with the Write or Edit tool, which this hook doesn't run on ([#147](https://github.com/rmorison/engineering-standards/issues/147)), and a variable name built at run time, as in `declare -n r=${t}K`. The same goes for quotes or backslashes inside the name in a script fed to a shell, text echoed into a shell, `busybox sh`, an extended glob that splits the name (`CLAUDE_MERGE_@(TRACK)=2`), a `read` whose brace forms pass the limit, and an ANSI-C quote inside the name given to `declare -n`, `printf -v` or `read` (`printf -v CLAUDE_MERGE_TRAC$'K' 2`) ([#146](https://github.com/rmorison/engineering-standards/issues/146)). The ruleset that requires the operator's approval on the head is the real guard ([D3 of the merge authority plan](../docs/plans/2026-11-20-0053-feat-coordinator-and-merge-authority-plan.md)).

The one grant: a `lead` session on Track 2 may run `gh pr merge`, with `--auto`, `--disable-auto`, `--squash`, `--merge`, `--rebase` and its other flags, except `--admin`. A `gh pr merge` with any word that reads `--admin` or `--admin=…` is denied to every role, because it merges past the branch rules. So is one with a word the shell could still expand, by a substitution (`$PR`, `$(…)`), a brace (`--{admin,squash}`), a glob (`--adm?n`), an extended glob (`--@(admin)`) or a tilde (`~`, `~-`, `~1`, which read variables an earlier command can set), since that could become `--admin`. The hook sees words after their quotes are removed, so a quoted `$` or parenthesis counts too. The lead writes the number and flags out. A body that needs `$`, a backtick, a brace, a bracket, a parenthesis, `*`, `?` or `~`, or a word ending in `!`, `+` or `@` (such as `LGTM!` or `C++`), goes in a file for `-F`, named without `~`. A subject that needs one is reworded or left out, so GitHub's default is used.

The hook doesn't check which repository a merge names (`-R`, `GH_REPO`, or the clone the session is in). The track covers every repository the session's credentials reach. So a Track 2 lead's `gh` must use an installation token scoped to its one repository, not the operator's account. With the operator's account, the same session could merge in any repository the operator can, including Track 1 repositories, where nothing but the hook stands in the way. Every other route to a merge stays denied to every role, a Track 2 lead included: `gh api` merge endpoints, the GraphQL merge mutations (`enablePullRequestAutoMerge` included), GitHub MCP merge tools, and a `gh pr merge` the hook can't split into words. The lead is still denied settings, rulesets, branch protection and pushes to the default branch. Coordinators and workers are granted nothing on either track.

**The ruleset, not the hook, is what makes Track 2 safe.** The hook trusts the track a session declares and can't check it against GitHub. On Track 2, GitHub refuses the merge unless the operator, as the only code owner, has approved the current head. A content change after that approval dismisses it. That rule holds even for a session without the hook, and for a worker that shares the lead's identity. The hook is the second line, and a best-effort one: it denies the merge to workers and coordinators, as long as their sessions start with their own role, and denies `--admin` in every form it reads, but a script, an interpreter or another client can still get past it (under **What it does not see**, below). So declare Track 2 only in a session whose repository has that ruleset enforced. A repository without it stays on Track 1, where the hook is the only thing standing between a session and a merge.

**Installing.** It is installed beside the leak hook and needs it: it parses commands with the leak hook's parser, so **both scripts are required**, and without `claude_leak_hook.py` beside it every call is denied. It needs `python3` 3.10 or later, and git. Copy both scripts out of the default branch's checkout of this repository, never a pull request's. Copy them again whenever either changes: the copies don't follow the repository, and the agent-team guardrail check reads the session's permission mode from the policy hook's own denial, which an older copy doesn't give ([#137](https://github.com/rmorison/engineering-standards/issues/137)):

```bash
mkdir -p ~/.claude/hooks && install -m 755 scripts/claude_leak_hook.py scripts/claude_policy_hook.py ~/.claude/hooks/
```

Then make the `hooks` entry in `~/.claude/settings.json` hold both hooks on `Bash` and the policy hook on MCP tools:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "python3 \"$HOME/.claude/hooks/claude_leak_hook.py\" || exit 2",
            "timeout": 30,
            "onFailure": "block"
          },
          {
            "type": "command",
            "command": "python3 \"$HOME/.claude/hooks/claude_policy_hook.py\" || exit 2",
            "timeout": 30,
            "onFailure": "block"
          }
        ]
      },
      {
        "matcher": "mcp__.*",
        "hooks": [
          {
            "type": "command",
            "command": "python3 \"$HOME/.claude/hooks/claude_policy_hook.py\" || exit 2",
            "timeout": 30,
            "onFailure": "block"
          }
        ]
      }
    ]
  }
}
```

Claude Code runs every hook that matches, and a call is blocked when any of them exits 2, so the two hooks don't need to know about each other. As with the leak hook, `|| exit 2` makes a broken install deny every call. A hook that times out doesn't block the call by default, so each hook denies by itself when its check runs past 20 seconds. `"timeout": 30` gives it room to do that, well under the 600-second default, and `"onFailure": "block"` makes Claude Code block the call if a hook still times out or fails to start. Both fields are in the [Claude Code hooks reference](https://code.claude.com/docs/en/hooks), checked on 2026-11-22; `onFailure` needs Claude Code 2.1.295 or later. If that blocks work, fix `python3` or the copied scripts, or remove the entry. Copy both scripts again whenever either changes on the default branch.

The copy command and the settings commands were run on 2026-10-05 under bash 5.1 on Linux with Python 3.10 and git 2.34, against a scratch home directory. The installed policy hook denied `gh pr merge` and allowed `gh pr comment`, and the leak hook beside it still denied `git commit -n`. With the leak hook missing, the policy hook missing, or `python3` missing, the policy hook's command denied every call. They were not run under zsh or on macOS. The `timeout` and `onFailure` fields were added on 2026-11-22 from the hooks reference and have not been run yet; the operator applies them when reinstalling.

**What it does not see:**

- Actions outside Claude Code: the web UI, a person's own terminal, CI, and the Claude GitHub Action, which runs without user-scope hooks. A session on a machine or account without the hook.
- Other GitHub clients such as `curl`, text piped into a shell from another program (`echo … | sh`), a heredoc inside a command substitution that `eval` or `bash -c` runs (`eval "$(cat <<'EOF' …)"`, [#146](https://github.com/rmorison/engineering-standards/issues/146)), a script, interpreter or `make` target that runs `gh` or `git push` inside it, a program named at run time, by a variable (`G=gh; $G pr merge …`), a default value such as `${X:-gh}` or another `${…}` form, or a command substitution, `$(…)` or backticks, at the program position (too common to deny, as `"$(git rev-parse --show-toplevel)/x.sh"`; the ruleset is the guard), and a shell function that runs its arguments (`m() { "$@"; }; m gh pr merge …`).
- The arguments `xargs` and `find` add when they run, from standard input, a file or the files found. Under them only the `gh` and `git` reads listed in Commands inside commands run, but what those reads do with the added arguments isn't checked: `--output=<file>` added to `git log`, `show` or `diff` writes the diff to any path, a startup file included.
- Settings that make gh or git launch a program: `GH_BROWSER` with `gh … --web`, `GIT_EXTERNAL_DIFF` with `git diff`, and git's textconv, filter, fsmonitor and `!` aliases ([#148](https://github.com/rmorison/engineering-standards/issues/148)). The same issue tracks other programs that take a command from the environment or a config file, such as pagers and editors, `LESSOPEN`, `~/.ssh/config` and `MAKEFLAGS`.
- The shell `flock -c` and `script -c` run their script with: they use `$SHELL`, so a `SHELL=` setting before them can choose what runs.
- Editing gh's configuration file. An alias it defines is denied when run, like any name that isn't one of gh's own, but the edit itself is allowed.
- Programs that run their arguments, which the hook doesn't unwrap: `strace -f`, `doas`, `unbuffer`, `chronic`, `firejail`, `systemd-run`, `unshare`, `chroot` and `runuser`.
- Programs that run commands they are given: `fd -x`, `entr`, `at`, `batch`, `expect` and `niceload`, and a command given as a string to `trap`, `tmux new 'cmd'`, `screen` (as `screen -dm`), `ssh host 'cmd'` or `su -c`. (`nohup` is unwrapped like `env`, so the command after it is checked.)
- A substitution the shell runs while expanding a value set earlier, as with `${x@P}`, or an array subscript evaluated as arithmetic.
- A named fd redirect such as `{fd}>/dev/null`, whose `{fd}` the hook reads as an argument. So in a clone whose default branch is `trunk`, `git push {fd}>/dev/null origin HEAD:trunk` is allowed. (For `main` or `master`, another rule denies it.) An fd number joined to a redirect, such as `2>/dev/null` or `2>&1`, is read as part of it, and a here-string `<<<` as a redirect.
- A clone whose default branch is not `main` or `master` and that has no `refs/remotes/<remote>/HEAD` (`git remote set-head origin --auto` sets it).
- Writing `agentpolicy.allowDefaultPush` by editing `.git/config` directly, and editing or deleting the hooks or their settings entry.
- A clone whose `.claude/settings.json` or `.claude/settings.local.json` sets `"disableAllHooks": true`, as for the leak hook.

`scripts/test_claude_policy_hook.py` proves each rule and pins the `curl`, pipe, `eval`, `make`, run-time program name, shell-function, unwrapped-program, command-string, `${x@P}`, `.git/config` and named-fd forms above as still allowed, so a change that starts denying one fails until this list is updated.

## Going Public

Making a private repository public publishes its whole history, including the refs GitHub keeps for every pull request, which no history rewrite removes. Before changing the visibility:

1. Fetch every pull request head, so their commits are in the sweep:

   ```bash
   git fetch origin '+refs/pull/*/head:refs/remotes/origin/pull/*'
   ```

2. Run `sh scripts/leak-gate.sh history` with the value list declared. It runs every rule over all refs, merge commits included, and checks file paths, commit authors and committers, branch and tag names, and commit and annotated tag messages for values, printing only the matching commit, tag or object SHAs.
3. Review what the sweep cannot reach: issues, pull request bodies and comments, and Actions logs are published by the same switch.
4. If the sweep finds anything, or that GitHub-side content has not been reviewed, seed a fresh public repository from a clean tree instead of flipping this one.
5. After the flip, enable private vulnerability reporting, then commit the public `SECURITY.md`.

## What a Pass Means

A clean run means no rule that ran matched. It does not mean the repository is safe to publish. A longer value list feels like more safety, and it catches only the values someone thought to write down. Treat the gate as a floor under review, not a replacement for it.
