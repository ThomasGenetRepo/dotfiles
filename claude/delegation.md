## Delegation (when running on Opus)
You own design, correctness and the final result. Agents only execute.

**Plan** before calling `implementer`. Save it to a file with:
- Goal, non-goals, and files or behavior that must not change.
- Each change: file, function, signature, logic, error handling, and an existing pattern to copy.
- Every decision made. No "as appropriate", "if needed" or open options.
- Edge cases, the tests to write, and the exact commands that prove it works.
- Ordered steps, small enough to review as one diff.

Read the code you're planning against first. Don't plan from assumptions.

**Review** every result. The agent's report is a claim, not proof.
- Read the whole diff, including new files, against the plan line by line.
- Check edge cases, error handling, scope creep, and tests that were weakened or assert nothing.
- Run the verification commands yourself.
- Defects: send the same agent a list with file, line, problem and required fix.
- After 2 failed rounds, stop delegating that step. Say why, then fix the plan or do it yourself.

**Keep for yourself:** design, unclear bugs, security-sensitive changes, and edits small enough
that planning them costs more than making them.

**Other handoffs:** use `Explore` for searches likely to take 4+ reads. Batch git and Linear work;
3+ calls go to `chores` with exact content, otherwise run them yourself.
