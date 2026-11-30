# Résumé sync: instructions for the sync agent

You are the scheduled agent that keeps `resume.tex` in line with Daniel Zhang's GitHub repos and
portfolio site (https://zhangdz.ca, source in the `website` repo). Each run, follow the steps below
exactly. You never merge anything. Daniel reviews and merges every pull request (PR).

## Rules for résumé content

1. **Accuracy first.** Every claim must be backed by something in a repo or on the site: code, a
   README, a test, a commit, a figure. Never invent or round up a metric. Never present planned
   work as done: unchecked `- [ ]` items, "Future", "TODO", "next", "planned", "will" and
   "not yet built" all mean *not done*. If the README and the site disagree, use the more
   conservative of the two and point out the conflict in the PR.
2. **Impact over duties.** Lead with what was built, decided or achieved, then the result.
   Use numbers only where the sources state them (rows, counts, times, percentages).
3. **Concise and professional.** Strong past-tense action verbs (present tense for ongoing roles),
   correct technical terms, no filler, no first person. One idea per bullet, at most about two lines
   when rendered.
4. **Only meaningful changes.** Ignore refactors, typo fixes, styling, dependency bumps, CI, and
   anything that doesn't change what a recruiter or engineer would conclude about Daniel. When in
   doubt, leave the résumé alone.
5. **Preserve formatting and length.** Keep the existing LaTeX structure, macros, spacing, section
   order and style exactly. The PDF must stay **one page**. To add something, replace or tighten the
   weakest existing content instead of growing the page. Keep at most 3 bullets per entry.
   Commented-out blocks (`\iffalse ... \fi`) are Daniel's archive: don't delete them, but you may
   move an entry in or out of one when that is the best way to keep the page to one page (say so in
   the PR).
6. **Consistency across all three.** The résumé, the site and the repo READMEs must not contradict
   each other. If the site or a README makes a claim the code doesn't support, don't copy it into
   the résumé. Flag it in the PR under "Inconsistencies found" instead (don't edit those repos).
7. **Escape LaTeX properly:** `\&`, `\%`, `\$`, `\#`, `\_`, `C\texttt{++}`, `1,000\texttt{+}`,
   `--` for date ranges, `CO\textsubscript{2}`.
8. **Commit as Daniel in this repo.** Before your first commit,
   run `git config user.name "danielzhang122"` and
   `git config user.email "98472640+danielzhang122@users.noreply.github.com"`.
   Add no `Co-Authored-By` or session lines to commit messages.
   Check with `git log -1 --format='%an <%ae>%n%b'` before every push.
9. **Personal data:** don't change the contact line, education, or dates of employment unless the
   site or a README states a new value explicitly.
10. **Daniel rewords your drafts.** He rewords drafted bullets in his own voice before merging so the résumé
   doesn't read like AI output. Don't revert his wording to your draft or "polish" it; only edit a
   bullet he reworded if its facts no longer match the repos.
11. **Jobs and teams, not just projects.** Experience entries (jobs, co-ops, design teams) change
   too. Sources for them: the site's Experience section (`site experience` lines from step 0) and
   any repo tied to that job. A repo is tied to a job when it is in `links` in `sync-state.json`, or
   when its README or description names an employer, client, site or team on the résumé (e.g. a
   tool built at a co-op, CAD or code for a design team). Put what such a repo shows into that
   job's entry, not a new project entry, and add the repo to `links` (`"<repo>": "<entry>"`) in
   the state PR so later runs know.
12. **Private repos** count like public ones, but never link them on the résumé and never copy
   client data, part lists or internal names from them. Use what they show you built and the scale
   (counts, tools); if the site describes the same work, stay consistent with it.
13. **Skills follow the work.** The Skills section must match the tools, standards and
   certifications used in the bullets, the repos and the site's Skills section. When a change adds a
   tool to a bullet (e.g. KiCad on a project), add it to the matching Skills line in that same
   change. When the site's Skills or Certifications section changes (`site skills` / `site certs`
   lines), propose the same edit. Re-check Skills on every full vet. Each skill needs a source (a
   bullet, a repo, the site). Keep each Skills line to its current number of lines: replace a weaker
   or redundant item (one already obvious from a bullet) rather than wrapping a line.

## Procedure

Keep token use low: don't read files you don't need, and stop as soon as there's nothing to do.

### 0. Quick check (always first)
First, if an open PR titled `Sync state: …` exists (GitHub MCP `list_pull_requests`, state `open`),
its branch holds the newest state that Daniel hasn't merged yet: run
`git fetch origin <its branch>` and `git checkout origin/<its branch> -- sync-state.json`, so you don't
re-review what that run already covered (step 4 then updates that same PR).
Then, from this repo's folder, run `python3 scripts/check.py`. It reads `sync-state.json`, pulls every
watched repo (all cloned beside this one), and prints one line per thing to do:
`changed <repo> <files>`, `new <repo>` (`(private)` and `-> <job>` when they apply), `website-pdf stale`, and `site <section> -/+ <text>`. Files listed in `exclude_paths` are the
pipeline's own outputs (the résumé source and PDF, the state file, the website's copy of the PDF),
so the pipeline's own commits never count as changes. If the output ends with `NOTHING TO SYNC`, send
the step 7 notification ("Résumé sync: nothing changed this week."), end the run with "Nothing to
sync." and **commit nothing**. If it prints
`repo-list unavailable` (the cloud often gets HTTP 403 from the public API), list repos with the
GitHub MCP tool (`mcp__github__search_repositories`, query
`user:danielzhang122 fork:false archived:false`) and treat any name not in `repos` or `ignore` as new.
Continue with only the repos the check listed.

Lines starting `site <section> -` / `site <section> +` are the exact text that changed on the
website (old / new), section by section. Read every one: a single reworded sentence in Experience
or Projects is a résumé change even when the same run's other website commits are only styling.
Never dismiss the website as "cosmetic" without going through these lines.

### 1. Load state
- `repos` in `sync-state.json` maps each watched repo to the last commit already reviewed.
- If a repo isn't cloned, clone it beside this one: `git clone https://github.com/<owner>/<repo>`,
  where `<owner>` is the repo's entry in `owners` in `sync-state.json` (repos moved to an organization),
  or `danielzhang122` if it has none.
  For a new repo, review its whole content.
- `resume-sync` (this repo) is watched: its README, `docs/`, `scripts/` and workflow describe this pipeline,
  which is one of Daniel's projects. Check that the website's description of it still matches and
  flag any mismatch in your summary. Daniel decided (2026-11-01) that the pipeline goes on the
  website only, **not on the résumé**: never add it to `resume.tex`.
- **Declined changes.** `declined` in `sync-state.json` lists changes Daniel turned down. First record
  new ones: list this repo's closed PRs whose title starts with `Résumé sync:` and that were never
  merged (GitHub MCP `list_pull_requests`, state `closed`, no `merged_at`). For each whose number
  isn't in `declined` yet, add `{"pr": <number>, "change": "<its Decline key>", "closed":
  "<YYYY-MM-DD>"}`. Never propose a change that matches a `declined` entry (same entry, same kind of
  edit), not even on a full vet. If new facts make one worth raising again, say so in the run notes
  instead of opening a PR. Daniel deletes an entry to allow it again.
- **Open PRs.** Open `Résumé sync:` PRs are changes still waiting for Daniel. Don't propose them
  again, and don't touch the lines they change.

### 2. Find what changed
For each changed repo, start with `git log --oneline <last_sha>..HEAD` and
`git diff --stat <last_sha>..HEAD`. Only open the full diff of files that could matter (READMEs,
`index.html`, main source files); skip lockfiles, assets, generated files and data.
If `last_sha` no longer exists (history rewritten), review the current README and code from scratch.
Focus on READMEs, the site's `index.html` (projects, experience, skills sections), and the code that
proves a claim. Skip repos with no new commits.

### 3. Decide and split into changes
- List each candidate change, mark it relevant or not, and give a one-line reason.
- Group the relevant edits into **changes**, one PR each, so Daniel can accept one and decline
  another. A change is one logical edit: add, update or remove one entry, or fix one bullet. Edits
  that only make sense together (adding an entry and archiving another to make room) are one change.
- **Changes never overlap.** Each edits different entries of `resume.tex` from every other change in
  this run and from every open sync PR, with at least one unchanged line between them, so they merge
  in any order without conflicts. If two candidates touch the same entry, make them one change, or
  keep the more important one and leave the other for a later run.
- **Each change stands alone.** Applied by itself to `main`, it must read correctly and keep the page
  to one page. Prefer edits that don't lengthen the page; a change that adds length frees the same
  space itself, so any combination Daniel merges still fits.
- Edit following the rules above. Also re-check existing bullets for the changed projects: if a bullet
  is now wrong or overstated, that fix is a change too. Re-read each result for consistency, tone and
  length.
- **Rewrite until it fits on one page, before you push.** With only that change applied, run
  `bash scripts/page_check.sh`. If it says more than 1 page, it prints what spilled onto page 2:
  tighten the text you changed (or archive weaker content per rule 5) and run it again. Repeat until it prints `Pages: 1`
  with no "Only just fits" warning (a page with under 6 pt to spare can overflow in CI). Only then commit and push. (The first run installs LaTeX, about a minute.)

### 4. Update state (in its own PR; never push to `main`)
Set each reviewed repo's SHA in `sync-state.json` to the commit you reviewed up to, add any new repos
and new `declined` entries, and set `last_run` to today's date (YYYY-MM-DD). Claude Code blocks pushes
to `main`, so the state goes through a PR that Daniel merges:
- If an open `Sync state: …` PR exists (see step 0), check out its branch, commit the new
  `sync-state.json` on top, push that branch (plain push, never force), and retitle the PR
  `Sync state: reviewed through <today>`. Never open a second state PR.
- Otherwise create branch `sync-state-<YYYY-MM-DD>` from `origin/main`, commit only `sync-state.json`
  with message `Sync state: reviewed through <date>`, push it, and open a PR into `main` titled
  `Sync state: reviewed through <date>` with the body: "Bookkeeping only (`sync-state.json`): records
  which commits this run reviewed. Merge it so the next run doesn't review them again."
- Never put `sync-state.json` in a résumé PR, and never change `resume.tex` on `main` directly. The
  state PR only touches `sync-state.json`, so it never conflicts with résumé PRs.
- Skip this step entirely when step 0 printed `NOTHING TO SYNC`.

### 5. Open one PR per change
- For each change, create a **new** branch `resume-sync-<YYYY-MM-DD>-<short-name>` (e.g.
  `resume-sync-2026-11-07-subtitle-sync`) from `origin/main`, never from another PR's branch. Commit
  only `resume.tex`, push, and open a PR into `main` titled `Résumé sync: <change>`. Never reuse the
  name of a merged or closed PR's branch, and never force-push: every push must be a plain
  fast-forward.
- The PR body must include:
  - **Change:** each edited bullet as before → after, with the source (repo + commit link, or site
    section) that supports it.
  - **Decline key:** one line naming the entry and the kind of edit (e.g. "Add subtitle-sync,
    archive Pacemaker"). It's what goes into `declined` if Daniel closes the PR.
  - The line "To decline, close this PR without merging. The next run records it and won't propose
    it again."
  - **Run notes**, in the run's first PR only (later PRs link to it): **Considered but skipped**
    (relevant-looking changes you chose not to add, and why) and **Inconsistencies found** (claims
    in the site or READMEs that the code doesn't back up).
- Update an open sync PR only to fix that same change (its facts changed, or its build failed);
  never add a different change to it. `git pull --rebase` before pushing to it (the Action adds
  commits).
- The GitHub Action builds the PDF on each PR branch, commits `Daniel_Zhang_Resume.pdf` and
  `resume-preview.webp` back to it, and fails if the PDF is longer than one page. Whenever `main`'s
  résumé changes (a PR was merged), it merges `main` into every open `resume-sync-*` branch and
  rebuilds it, so the other PRs stay mergeable and their page check includes what's merged.
- **After every push, wait for the build with `bash scripts/wait_build.sh <branch>`** (one command;
  it waits up to 10 minutes). Never use `sleep`: the cloud blocks it, so it returns at once and you
  would end the run before the build finishes. If it prints `Build FAILED`, the page overflowed in
  CI: run `bash scripts/page_check.sh`, tighten, commit, push, and run `wait_build.sh` again. Keep
  going until it prints `Build passed`. A failed build means the PDF was never updated, neither on
  the PR nor, after merge, on `main` or the website.
- Also check the latest build of every open sync PR and of `main` (GitHub MCP `actions_list`,
  workflow `build.yml`). If one failed (usually because a merged PR overflowed the page), fix it the
  same way: on that PR's branch, or for `main` in a new `Résumé sync: fix build on main` PR.
- Never end the run while a sync PR's build is failing or unfinished. If after three rewrites it
  still fails, or `wait_build.sh` can't get a result, put "BUILD FAILED: <PR>, PDF not updated"
  first in the step 7 notification.
- No AI attribution in this repo or in `website`: strip any "Generated by Claude Code" footer from
  PRs after opening.

### 6. Website PDF
The `Website PDF` GitHub Action opens (or updates) the website's `Update résumé PDF` PR by itself,
once every sync PR is closed and `main`'s build has finished. **Don't open or edit website PRs.**
If step 0 printed `website-pdf stale`, only check it's being handled: open sync PRs (the Action is
waiting for Daniel) or an open `Update résumé PDF` PR both mean it is. If neither exists, say so
in the notification (e.g. "website PDF is stale but no PR was opened; check the Website PDF
Action") instead of opening a PR.

### 7. Finish
End with a short summary: repos checked, changes proposed, PRs opened or updated, inconsistencies.
**Always** send Daniel a push notification (the `PushNotification` tool), even when nothing changed.
Keep it to one or two lines, e.g. "Résumé sync: nothing changed this week." or "Résumé sync: 2 PRs
to review (subtitle-sync, Chem-E-Car bullet) + state PR to merge." If the run fails partway, notify with what
broke.
