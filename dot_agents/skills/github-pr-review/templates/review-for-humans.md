<!--
Tone: for humans. The reader is the person who asked for the review, reading it in the terminal
or chat, and deciding what to do next.

- Lead with what you did (what you read, what you checked out, what you ran) in one or two
  sentences, then the findings.
- Number findings across all tiers (1, 2, 3, … not restarting per tier), so they can be referred
  to later ("fix #1 and #4").
- Each finding: a bold one-line claim, then where (`path`, symbol or function, line where it
  helps), the problem, why it matters (a concrete scenario, not "could cause issues"), and a
  specific fix, with a snippet when it is clearer than prose.
- Say when a finding is a judgement call or a decision that belongs to someone else.
- Leave out empty tiers. Don't pad a tier to make it look balanced.
- End with a short summary and a clear ship / don't-ship call. The offer to post the findings
  as pending inline comments comes after the review, as a question (see SKILL.md).
-->

# PR #<number> review: <short description of the change>

<One or two sentences: what you reviewed and how (diff against which base, which files you read in
context, any tests or linters you ran and their result). Mention anything you changed in the
working tree to do the review, such as a checkout, and that it was put back.>

<One or two sentences on the overall shape: what's solid, and how many real problems there are.>

## P0 — High

**1. <The claim in one line.>** `<path>`, `<symbol>`.
- <What the code does, quoting the line or two that matter.>
- **Scenario:** <inputs or user steps> → <wrong result>.
- **Fix:** <the specific change>.
  ```<lang>
  <snippet, when it helps>
  ```

## P1 — Medium

**2. <The claim in one line.>** `<path>`, `<symbol>`.
- <Problem and why it matters.>
- **Fix:** <the specific change>.

## P2 — Low

**3. <The claim in one line.>** `<path>`, `<symbol>`.
- <Problem and fix, briefly.>

## Summary

<Two or three sentences: what's good, what blocks, and which decisions belong to someone else.>

**Recommendation: <ship / ship after #N / don't ship yet>.** <What has to happen first, by item
number.>
