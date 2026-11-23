<!--
Tone: for agents. A PR comment addressed to the author by first name, written so they can point an
AI agent at it and have it close the gaps later. Warm, direct and specific; no hedging.

- Open with "Heya <first name>!" and what's in good shape, as short bullets of concrete strengths
  (a guard, a test, a design choice), each something you actually saw in the code. Allow one emoji
  at most, on the last strength.
- State verification you actually ran (linters, test suites, counts). Never claim a result you
  didn't see; leave the line out instead.
- Say plainly which items must be fixed before merge and why, and that the rest can be follow-ups.
- Number items across the whole comment (1, 2, 3, …). Each item gets an emoji and a short,
  plain-language heading that states the problem, not the fix.
- Point at symbols and snippets, not line numbers: the lines will move before the agent gets there.
- Each behaviour item: what the code does (quote the snippet), a Repro or a concrete scenario when
  it is user-facing, a **Fix:** with a snippet where useful, and the test to add.
- Group related small findings under one item with bold lead-ins (**Name.** text), rather than
  many one-line items.
- A decision that belongs to someone else (a reviewer, a product owner) is stated as such.
- Leave out empty sections. Keep the Definition of done in step with the sections that exist.
-->

Heya <first name>! <One sentence on what the PR does well overall>, and it's in good shape where it counts most:

- <Concrete strength, naming the function, guard or test.>
- <Concrete strength.>
- <Concrete strength.> 🙌

<Verification you actually ran, for example: "ESLint is clean on all changed files, and the N tests in the changed areas pass.">

I'd like items <1–N> fixed before this merges. <Why, in one short sentence: user-facing, data loss, small.> Everything else is fine as follow-ups. Below is everything I found, written so you can point an AI agent at this comment and have it close the gaps.

## 🤖 How to use this comment (for the agent)

- The code is in <where; if more than one place, a sub-bullet per place with a bold name>.
- **Check each item against current `<default branch>` (or the branch, for items <1–N>) before fixing it.** Skip anything that's already been addressed, and say so.
- Items point at symbols and snippets, not line numbers, because the lines will have moved.
- Write a failing test first for each behaviour fix. Tests go <where the project keeps them>.
- <Any project-specific trap the agent's tests won't catch, such as a build step that renames keys or a generated file that must not be edited by hand. Leave out if there are none.>
- Keep the follow-up PRs small: roughly one PR per section below, each under ~400 lines.

---

## 🔴 Priority 1: before merge

### 1. <emoji> <The problem, in plain words>

`<path>`, `<symbol>`:

```<lang>
<the snippet that shows the problem>
```

<What goes wrong and why, in two or three sentences.>

**Repro:**
1. <Step.>
2. <Step.>
3. <What you see instead of what you should.>

**Fix:** <the specific change, with a snippet where useful>. Add a test <what it checks>.

---

## 🛡️ Priority 1: correctness and resilience

### 2. <emoji> <The problem, in plain words>

<Same shape as above.>

### 3. ♿ Accessibility

- **<Name>.** <Problem and fix.>
- **<Name>.** <Problem and fix.>

---

## 🧹 Priority 1: duplication, design and PR size

### 4. 🚂 Split into a train

<Size of the PR, and the PRs it splits into, as a numbered list.>

---

## 🟡 Priority 2: smaller things

### 5. <emoji> <The problem, in plain words>

<Problem and fix, briefly.>

### 6. ✏️ Small things

- **<Name>.** <Problem and fix.>
- **<Name>.** <Problem and fix.>

---

## ✅ Definition of done

- [ ] Items <1–N> fixed on this branch, each with a test that fails before the fix
- [ ] Items <N+1–M> fixed, with tests where it's behaviour
- [ ] Items <M+1–end> fixed, or explicitly marked won't-fix with a reason
- [ ] <Docs to update, if any>
- [ ] <Formatter run>, and CI green
