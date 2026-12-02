# test-driven-development

Drives changes with the red, green, refactor loop: write a failing test, write the minimum code to pass it, then clean up. For bugs it reproduces the problem in a test before fixing it. Reach for it when implementing logic, fixing a bug or changing existing behaviour.

## Example prompts

- "Bug: completing a task doesn't set `completedAt`. Reproduce it with a test first, then fix it."
- "Add title validation to `createTask` in `src/services/task.ts`: reject empty titles, trim whitespace, cap at 255 characters. Test first."
- "The tests in `tests/orders/` mock the database everywhere and keep passing while production breaks. Rework them to test state, not calls."

## Example output

```
Stack: package.json → vitest. Focused run: npx vitest run <file>. Full suite: npm test.

RED: reproduction test in tests/services/task.test.ts

  it('sets completedAt when task is completed', async () => {
    const task = await taskService.createTask({ title: 'Test' });
    const completed = await taskService.completeTask(task.id);

    expect(completed.status).toBe('completed');
    expect(completed.completedAt).toBeInstanceOf(Date);
  });

$ npx vitest run tests/services/task.test.ts
  FAIL  sets completedAt when task is completed
    expected undefined to be an instance of Date
→ Bug confirmed.

GREEN: src/services/task.ts

  return db.tasks.update(id, {
    status: 'completed',
    completedAt: new Date(),  // was missing
  });

$ npx vitest run tests/services/task.test.ts
  PASS  6 passed
$ npm test
  PASS  142 passed, 0 skipped
→ Fixed, no regressions. The reproduction test stays as the regression guard.
```

*Illustrative sample, not a recorded run.*
