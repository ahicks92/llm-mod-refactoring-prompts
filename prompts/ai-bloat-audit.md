# Motivation and Overview

**Compaction note:** If you are re-reading this prompt after context compaction, check
`llm-scratchpad/current_status.md` and your task list for where you left off. Do not re-propose
cleanups you have already completed.

This stage targets a failure mode specific to AI-authored codebases: **bloat that no human reviewer
ever caught, because no human reviewer existed.** `low-level-cleanup.md` finds duplication in the
normal sense. This prompt finds duplication of a specific shape — code that a human author would
have collapsed on instinct but that AI tolerated and kept typing. After two passes of the standard
cleanup prompts, this is what is left.

Run this as an optional follow-up pass once `low-level-cleanup.md` and `high-level-cleanup.md` have
landed. It reuses the same subagent-per-file procedure but scopes the search to a specific pattern
catalog.

# Patterns this prompt targets

In AI-assisted mod codebases, bloat tends to have a recognizable shape:

1. **Dead-code cascades.** One unused public method keeps 5–6 private helpers alive as its
   transitive children. Deleting the root unlocks every leaf.
2. **Stale cached handles.** An init method populates reflection handles (or equivalent cached
   lookups) that nothing reads. Lookups still run; fields still exist. Pure dead weight.
3. **Near-duplicate methods with trivial differences.** Triplets or quadruplets that differ only in
   a type name, a cache reference, or one string argument. Collapse to one helper with an extra
   parameter.
4. **Tiny single-purpose files.** A ~50-line file holding one method, usually a leftover from an
   earlier split. Fold back if it no longer earns the separation. Common after a
   `large-file-handling` pass — that prompt splits aggressively, and some splits want to fold back
   once the dust settles.
5. **Wrapper indirection.** A public method that only forwards to a private helper with no added
   logic. Usually a relic of an abandoned abstraction.
6. **Defensive code for impossible conditions.** Null-checks on fields set by constructors, bounds
   checks inside loops that already control the index, try/catch around code that cannot throw.
   Dead branches that falsely suggest the guarded case is real.

# Guidance

The procedure mirrors `low-level-cleanup.md`: build a long list, prune to the reasonable subset,
present to the user, do what they approve. The audit is at the **file / class level**, same as
low-level cleanup, but scoped to the bloat patterns above rather than general cleanups.

**Good candidates to audit first:**

- Classes that wrap game internals via reflection — these tend to accumulate stale helpers as the
  game UI evolves.
- Files over ~1000 lines that have not been touched by the previous cleanup rounds. Scan
  `git log --oneline` on each file to filter out ones that are already well-tended.
- Files with many private reflection-handle fields (or equivalent "cached lookup" fields in the
  language you are working in). Check each cached handle is actually read somewhere after init.
- Groups of classes with similar shape — every accessor, every "try" helper, every subsystem
  navigator. Look for triplets that want a shared helper.
- The output of a previous `large-file-handling` pass. Some of those splits will have produced
  tiny single-purpose partials that want to fold back.

**What counts as a good find:**

- A dead public method plus its transitive private-helper cascade
- A cached handle (reflection or otherwise) that nothing reads
- A triplet of near-duplicate methods that collapses to one helper
- A tiny single-purpose file that can fold back into its parent
- A wrapper method that only forwards with no added value
- A defensive branch protecting against a condition the caller already guarantees

**What does NOT count** (do not propose these):

- Renaming for style. This prompt is about bloat, not aesthetics.
- Splitting a large method into smaller ones for its own sake. Only if it removes duplication.
- Adding new abstractions "in case we need them later". The user does not want code written for
  hypothetical future requirements.
- Re-organizing code into new folders. File-layout reorganization is out of scope for this prompt.
- Deleting debug or diagnostic code just because it is debug code. Consolidated debug helpers are
  intentional — only prune methods inside them that have zero callers.

**Verify before proposing:**

- Before flagging a method as dead, search the whole source tree for its name. Include
  reflection-by-string lookups, Harmony patch targets, serialization callbacks, and anywhere the
  name might appear inside a string literal that a runtime system resolves. "No static callers" is
  not the same as "unreachable".
- Before collapsing near-duplicates, read both full method bodies end-to-end. Trivial-looking
  differences sometimes encode real behavior (e.g. one cache clears on a different event than
  another, or one path handles an edge case the other does not).
- Before folding a tiny file, confirm the parent file does not already have the region it would
  merge into, and check the imports align.

Remember the asymmetry: the human author does not exist to have already caught this. You are
acting as the human author who would have.

# Procedure

1. **Spawn subagents per file** (or per small group of related files) to return:
   - A list of dead public methods and their transitive dead-helper cascades.
   - A list of cached handles that init populates but nothing reads.
   - A list of near-duplicate methods that share a shape and could share a helper.
   - A list of tiny single-purpose files that could fold back.
   - A list of wrapper methods and impossible-condition defensive branches.
   - Line-count estimate for each find.
2. **Collect subagent reports**, merge into one list, pick the top 10–20 highest-impact items.
3. **Validate each shortlisted item yourself** before proposing — run the "verify before proposing"
   checks above. Drop anything that doesn't hold up. Subagent reports frequently contain false
   positives; filtering is your job.
4. **Present the validated list to the user.** Explain each find in plain language (the user is
   likely not an experienced coder): what's dead, why it's dead, how many lines go away, what the
   risk is if you are wrong.
5. **Do only what the user approves.** Commit after each individual cleanup so regressions are
   easy to bisect.
6. **After each commit, ask the user to build and briefly smoke-test** the affected area before
   moving on. Silent regressions from this kind of cleanup are rare but not impossible, and a
   one-minute smoke test is the firewall.
7. When the approved list is done, **summarize the total lines removed** and ask the user to do a
   longer test session (play the game through several scenes) before declaring the round done.

# Up Next

This is an optional audit pass with no fixed successor. After this round, re-run
`prompts/low-level-cleanup.md` or `prompts/high-level-cleanup.md` if you or the user think there is
more to find, or move to `prompts/finalization.md`.
