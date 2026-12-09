---
name: github-pr-review
description: Review code changes on a pull request as a senior staff engineer. Check for correctness, performance, security, design quality, and more. Provide specific, actionable feedback with file names, line numbers, explanations, and proposed fixes. Use when asked to review a pull request, code changes, or diffs with an expert eye for detail and quality.
argument-hint: "[github-pr-link] [humans|agents?]"
---

# GitHub PR Review

Review every change on the current branch. Get the full diff, then review each changed file in context.

Review the code as a super-genius, mega-brained senior staff engineer. Be specific: cite file names and line numbers, explain *why* something is a problem, and propose concrete fixes with code snippets where useful.

## Steps to Review

1. Navigate to the local clone of the repository the GitHub PR link ($0) belongs to, and make sure you have the latest default branch (`main` or `master`, depending on the repo):
   ```bash
   DEFAULT_BRANCH=$(gh repo view --json defaultBranchRef --jq .defaultBranchRef.name)
   git checkout "$DEFAULT_BRANCH" && git pull
   ```
2. Check out the PR branch from the GitHub PR link ($0).
3. Get the full diff of the current branch against the PR's target branch (`gh pr view $0 --json baseRefName --jq .baseRefName`), which is usually the default branch.
4. For each changed file, review the changes in context. Don't just look at the diff — understand how the changed code fits into the file and the codebase as a whole.
5. For each issue you find, note the file name and line number, explain why it's a problem, and propose a specific fix.

## What to check

### Correctness & edge cases
- Logic errors, off-by-one, null/undefined, empty collections, boundary conditions
- Race conditions, stale closures, unhandled promise rejections, missing `await`
- Anything that could block the main thread or lock up the render loop

### Performance
- Unnecessary re-renders, missing memoisation, expensive computations in render paths
- Algorithmic complexity -- flag anything worse than O(n) that could be improved
- Bundle size impact, unnecessary dependencies, large imports that could be tree-shaken
- Will this work well on low-powered mobile devices?

### Security
- XSS vectors, unsanitized user input, innerHTML usage
- Sensitive data exposure in logs, URLs, or client-side state
- Auth/authz gaps

### Error handling & resilience
- Missing try/catch, missing error boundaries, ungraceful failure modes
- Swallowed errors, catch blocks that silently discard context

### Code quality & design
- DRY violations, dead code, copy-pasted logic that should be extracted
- Naming clarity -- misleading or overly vague variable/function names
- Single Responsibility -- functions or components doing too many things
- Encapsulation, reusability, and extensibility of abstractions
- Consistency with existing codebase patterns and conventions
- Atomic, succinct, encapsulated changes
- Make sure code is appropriately commented, albeit not verbosely, and if function and variable arguments are descriptive enough, don't add what I would deem to be excessive commenting.
- Code should adhere to the styling, rules, and formatting of the rest of the codebase, so check if changes is overly aberrant to how code is elsewhere is in the codebase. 
- Similarly, don't reinvent the wheel, try and find pre-existing utilities or other helper functions, instead of reimplementing prior work. Note where something could be genericised and reused, instead of having two similar implementations of a concept or utility.
- Can we see if there are any avenues to make it so this is split into multiple PRs? We like to try and keep PRs to under 300, maybe 500 lines, and split them out into a PR train if they go above that change count.

### Type safety
- Use of `any`, missing generics, loose typing that could mask bugs
- Generally make sure things are in line with the monorepo's linting and prettier rules

### Accessibility
- Missing or incorrect ARIA attributes, keyboard navigation gaps, focus management
- Colour contrast, screen reader compatibility
- Reduced motion must be supported for users who prefer this

### Memory & cleanup
- Event listener leaks, unsubscribed observables, missing useEffect cleanup

### Testing
- Are changes covered by tests? Are the tests meaningful or just asserting implementation details?
- Missing edge case coverage

### Backwards compatibility
- Will this break existing consumers, APIs, or contracts?

## Output format

Write the review for one of two readers, using its template:

| Tone | Template | Use for |
|---|---|---|
| `humans` | `templates/review-for-humans.md` | Reading in the terminal or chat, and deciding what to do next |
| `agents` | `templates/review-for-agents.md` | A PR comment the author can point an AI agent at to close the gaps later |

Take the tone from the second argument ($1). If it isn't given, ask which one before writing.

Follow the template's structure and the tone notes in its leading comment, and leave the comment
out of the review itself. Both templates group findings by priority:

- **P0 / before merge:** bugs, security, data loss, crashes
- **P1:** performance, error handling, design issues
- **P2:** style, naming, minor improvements

Every finding states the file and location, the problem, why it matters, and a suggested fix. End
the `humans` review with a brief summary and a ship/don't-ship recommendation, and end the `agents`
review with its Definition of done.

Only post a review to GitHub when asked to.

## Posting `humans` findings as pending inline comments

After writing a `humans` review, use AskUserQuestion to ask whether to post the findings to the
PR as pending inline comments. Options: post all findings, post only the ones they pick (then ask
which, by number), or don't post. Skip this for the `agents` tone.

If they say yes, create one pending review holding all the chosen comments. A review created
without an `event` stays pending: only its author can see it, and they submit it from the PR's
"Files changed" tab on GitHub. Never submit it yourself.

1. GitHub allows one pending review per user per PR. Check for an existing one first:
   ```bash
   gh api "repos/{owner}/{repo}/pulls/<number>/reviews" \
     --jq '.[] | select(.state == "PENDING") | .id'
   ```
   If one exists, stop and ask whether to add to it from the GitHub UI or delete it
   (`gh api -X DELETE repos/{owner}/{repo}/pulls/<number>/reviews/<id>`) and create a fresh one.
2. Anchor each comment on the line it's about. GitHub only accepts lines inside the PR's diff
   hunks:
   - `path`: repo-relative file path.
   - `line`: the line number in the file. Use `side: "RIGHT"` for added or unchanged lines and
     `side: "LEFT"` for deleted lines.
   - For a range, also set `start_line` and `start_side`.
   - A finding that can't be anchored inside the diff, such as a missing test file or a
     PR-wide concern, goes in the review `body` instead.
3. Write each comment `body` for the PR author, not the person who asked for the review: start
   with the priority (`**P0:**`, `**P1:**` or `**P2:**`), then the problem, why it matters and
   the fix, keeping any snippet. Drop the review's finding numbers, since they mean nothing on
   GitHub. Use a ```` ```suggestion ```` block when the fix replaces the anchored lines exactly.
4. Write the payload to a JSON file in the scratchpad directory and post it in one call:
   ```bash
   gh api -X POST "repos/{owner}/{repo}/pulls/<number>/reviews" --input review.json
   ```
   ```json
   {
     "commit_id": "<head SHA from gh pr view <number> --json headRefOid --jq .headRefOid>",
     "body": "<findings that couldn't be anchored, or empty>",
     "comments": [
       { "path": "web/src/foo.ts", "line": 42, "side": "RIGHT", "body": "**P1:** ..." }
     ]
   }
   ```
   Leave `event` out. If GitHub rejects a comment's position (HTTP 422), move that finding into
   `body` and retry rather than dropping it.
5. Give the user the PR's "Files changed" link and say how many comments are pending and which
   findings went in the review body.
