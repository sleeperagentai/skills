# frontend-ui-engineering

Engineering rules for building production UI: focused, composable components, semantic design tokens, WCAG 2.1 AA accessibility, responsive layout, and real loading, empty and error states. Reach for it when adding or changing a component or page that has to ship, not just demo well.

## Example prompts

- "Build a `TaskList` component for the release page in React. It needs loading, empty and error states and must work from the keyboard."
- "Make the settings form in `src/pages/Settings.tsx` usable at 320px wide and fix its focus order."
- "This card grid looks AI-generated. Rebuild it using our spacing scale and colour tokens."

## Example output

![Four states of a task list component: a list with checkboxes and due dates, a loading skeleton, an empty state with a Create task button, and an error state with a Try again button](readme-media/task-list-states.png)

Output of the first prompt above, captured from a real run of the skill. The component is colocated as `src/components/TaskList/TaskList.tsx` with its `types.ts`; an excerpt:

```tsx
<section className="task-list" aria-labelledby={headingId} aria-busy={status === 'loading'}>
  {status === 'loading' && <TaskListSkeleton />}

  {status === 'error' && (
    <div className="task-list__state" role="alert">
      <h3>Tasks could not be loaded</h3>
      <p>Check your connection, then try again. Nothing has been lost.</p>
      <button type="button" className="button" onClick={onRetry}>Try again</button>
    </div>
  )}

  {status === 'ready' && tasks.length === 0 && (
    <div className="task-list__state" role="status">
      <h3>No tasks yet</h3>
      <p>Create your first task to start tracking this release.</p>
      <button type="button" className="button button--primary" onClick={onCreate}>Create task</button>
    </div>
  )}
</section>
```
