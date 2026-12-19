---
name: grok-review
description: Get a second-opinion review of the current branch from Grok Build, then verify and act on its findings. Use before handing an Amber PR to Flynn, or when Flynn asks for a Grok review.
---

# Grok review

Grok Build reviews this branch's changes; you check what it finds. Grok never edits files here.

1. **Check Grok Build is installed.** Run `grok --version`. If it's missing, tell Flynn it isn't installed on this machine
   (install: `curl -fsSL https://x.ai/cli/install.sh | bash`, then `grok auth`) and stop. Don't install it yourself.
2. **Commit your work first.** `git status` must show a clean tree, so any edit Grok makes is easy to spot.
3. **Run the review** from the repo root, headless:

   ```
   grok -p "Review the changes on this branch compared with origin/main (run: git diff origin/main...HEAD). Check them against AGENTS.md. Report only real bugs, security problems and AGENTS.md rule breaks, each with file:line, why it matters and a suggested fix. No style comments. Do not edit, create or delete any files."
   ```

   Run `git fetch origin main` first if `origin/main` is stale.
4. **Check Grok kept its hands off.** Run `git status`. If anything changed, show Flynn the diff (`git diff`), then
   discard it with `git restore .` and `git clean -n` (list untracked files, and remove only files Grok created).
5. **Verify every finding yourself** against the code. Grok can be wrong. Mark each one:
   - **Fixed:** real; fix it, rerun the tests, commit.
   - **Dismissed:** not a real problem; say why in one line.
   - **For Flynn:** real but needs his decision.
6. **Report.** Add a "Grok review" section to the PR description, or tell Flynn if there's no PR yet:
   how many findings, and each one with its mark. Keep it short.
