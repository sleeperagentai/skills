# debugging-and-error-recovery

A fixed triage routine for failing tests, broken builds and runtime bugs: reproduce, localize, reduce, fix the root cause, add a regression test, verify. Reach for it when something that worked has stopped working and you want the cause found, not guessed at.

## Example prompts

- "The `searchTasks` test started failing after I merged the tokenizer change. Find out why and fix it properly."
- "`npm run build` passed yesterday and now fails with an import error in `src/lib/billing.ts`. Work out which commit broke it."
- "Users sometimes see duplicate rows in the orders list, but I can't reproduce it locally. Help me narrow it down."

## Example output

```text
STOP: pausing the feature work. Evidence saved: failing test output, last green SHA 4c1e9a2.

1. Reproduce
   $ npm test -- --grep "finds tasks with special characters"
   FAIL  expected 1 result, received 0        (fails 5/5 runs, also in isolation)

2. Localize
   Layer: API/backend. The UI and DB return the right data; the search query does not.
   $ git bisect run npm test -- --grep "finds tasks with special characters"
   8d3f0b7 is the first bad commit: "refactor: simplify tokenizer"

3. Reduce
   Minimal case: title 'Fix "quotes"' and query 'quotes'. One row, one call.

4. Root cause
   tokenize() now splits on /\W+/ before quotes are stripped, so the stored token
   is '"quotes"' and the query token is 'quotes'. Not a UI or data problem.
   Fix: strip punctuation before splitting in src/search/tokenize.ts (3 lines).

5. Guard
   Added test 'finds tasks with special characters in title'.
   It fails without the fix and passes with it.

6. Verify
   $ npm test          214 passed
   $ npm run build     ok

Root cause documented in the commit message. No unrelated changes made while debugging.
```

*Illustrative sample, not a recorded run.*
