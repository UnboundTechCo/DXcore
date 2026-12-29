# AGENTS.md: DXcore

Public facade of DXcore: mobile bindings and the transparency README. These instructions apply to every AI agent and every task in this repo.

**Before you finish any task**, bring `docs/PLAN.md` (what is wrong or unfinished here) and the central
docs (`UnboundTechCo/docs`) up to date: see *Plan and central documentation* below.

## This repo

- Go 1.24. `DXcore/android` (incl. tun2socks), `DXcore/ios`, `build.sh`.
- `mobile-build.yml` builds on push to `main`.

## Commands

```sh
go build ./... && go vet ./...
./build.sh
```

## Repo rules

- Public repo: bindings and documentation only. Never add proprietary implementation,
  protocol details or endpoints from `DXcore-private`.
- Keep the README's design-transparency statements accurate when behavior changes.
- Keep exported gomobile APIs stable; add instead of changing signatures.

## Team rules (all UnboundTech repos)

**Code quality**
- Clean code and SOLID: one responsibility per function/class/module, depend on abstractions,
  extend instead of editing callers, small interfaces. Clear names over comments. No dead code,
  commented-out blocks or copy-paste: extract shared logic.
- **200 lines max per file.** Every source file you create or change stays within 200 lines.
  If a file you touch is already longer, do not make it longer: split it by responsibility as
  part of your change. Exempt: generated code, lockfiles, translation catalogs, migrations,
  data/fixtures and snapshots. The repo's own lint and size checks must still pass.
- Follow the existing layout, patterns and formatter. Add or update tests for behavior you change.

**Non-destructive changes**
- Additive by default. Do not delete or rename public APIs, endpoints, DB tables/columns, config
  or FlowLine fields, translation keys or files that other repos or older app versions use:
  add the new path, move callers, then deprecate.
- Never drop or rewrite user data; migrations must be backward-compatible.
- No force-push, history rewrites, `reset --hard` on shared branches, or `--no-verify`.
- Stay in the task's scope. Ask the owner before anything irreversible (data deletion, key
  rotation, store releases, paid plans).
- Never commit secrets (`.env`, keys, tokens, keystores); add placeholders to `.env.example`.

**Persian content: always informal (خودمونی)**
- All Persian you write (UI strings, notifications, bot messages, support replies, marketing)
  is informal: «تو» not «شما», spoken verb forms, short and friendly.
  Example: «برای وصل شدن، دکمه رو بزن» not «برای اتصال، دکمه را بزنید».
- When you change an existing formal string, make it informal. Don't bulk-rewrite untouched
  strings unless asked. Never leave a key missing in `fa`.

**Plan and central documentation**: keep `docs/PLAN.md` and `UnboundTechCo/docs` (private) up to date
- A task isn't done while one of the two is out of date. Check both before you finish, also when
  you changed only code.
- **Problems belong in `docs/PLAN.md`.** You found one and don't fix it now: add it (what is wrong,
  where, the fix, done when). You fixed one: delete its entry in the same commit.
- This repo is public and that one is private: copy nothing from there into this one. A security
  problem never goes into the plan here: write it into `reference/known-issues.md` there.
- When you add, change, move or delete a document here (`README.md`, `AGENTS.md`, `docs/`, runbooks),
  pass it on to `UnboundTechCo/docs` in the same task, after your push to `dev`: clone it, run
  `python3 tools/sync.py --only DXcore` and `python3 tools/check.py`, commit, push to its `main`
  (its only branch; nothing is deployed from it). The sync also renews its list of all known issues.
- A new document needs a line in its `sources.yml` first. When you change what this repo does,
  talks to or runs on, correct `repos/DXcore.md` there, and `architecture/` if others need to know.
  Steps: its `guides/keeping-this-up-to-date.md`.
- Edit the document here, never its copy in `library/`.
- If you can't reach that repo, finish your task and name the documents to pass on in your report.

**Git flow** (this repo: `dev`, never `main`)
1. Work directly on an up-to-date `dev`. Do not create feature branches: commit small, focused
   changes to `dev` itself. Branch only when the owner asks for it or rule 5 applies, with one
   branch per task at most; if the task already has a branch, continue on it.
2. Before pushing run build, lint, type-check and tests (see Commands). All must pass.
3. When green, pull `dev` again (`git pull --rebase`), push, then clean up: remove worktrees,
   temp files and debug code. If the pull brought in changes, repeat the checks first.
4. Never push or merge into `main`: it is the production branch. Maintainers promote `dev`
   themselves.
5. If a check fails or cannot run, do not push to `dev`: push the work to one branch, open a PR
   into `dev`, report the blocker.
6. Feature branches you create are yours to finish: when the work is done, merge them into
   `dev`, delete them locally and on origin, and clean up the environment (worktrees, temp
   files, processes you started, debug code). Never leave a branch of yours behind.
7. Never keep work only on this machine. Commit as you go and push everything before you stop,
   without waiting to be asked. Unfinished or failing work goes to the task's one branch on
   origin, never to `dev`, with a note on what is missing. Leave nothing in stashes, worktrees
   or temp clones: done means `git status` is clean, every commit is on origin, and the
   plan and the central docs are up to date. Secrets are the exception: they never go into git.

## Product and mission

UnboundTech UG (Berlin) builds **Defyx**: secure internet access for everyone, everywhere,
especially on unstable and censored networks. Most users read Persian. Their safety and privacy
come before any feature.

- **Defyx VPN** (`defyxVPN`): Flutter app for iOS, Android, Android TV, macOS, Windows and
  Linux. One-tap connect; the app tries connection methods automatically. Free + Defyx Premium.
- **DXcore** (`DXcore-private`; public facade `DXcore`; `dnstt-mobile`): the closed
  circumvention core (WARP, Psiphon, Xray, Outline, DNS tunnel) built to resist traffic
  analysis, protocol fingerprinting and active probing.
- **FlowLine** (`defyxAPI`, `dx-api-proxy`, `refiner`): remote config that tells the app which
  methods and endpoints to try, and in what order.
- **Defyx Market** (`market-backend`, `market-web`, `market-bot`, `market-miniapp`,
  `donor-web`): suppliers sell VPN configs to buyers via Telegram bot, Mini App and web; wallet,
  payments, premium plans, German tax/VAT, and the privacy-preserving growth/analytics engine.
- **Support and ops**: `defyx-support-assistant` (self-hosted AI support drafts),
  `defyx-monitoring`, `radar` (internet-disruption dashboard), `website-next` (unboundtech.de,
  replacing the legacy static `website`).

Principles: user safety first; privacy by default (collect the minimum, no PII or IPs in logs
or analytics); everything must work on bad networks; free tiers first (no paid service or plan
upgrade without the owner's approval).
