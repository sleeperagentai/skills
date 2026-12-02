# writing-plans

Writes an implementation plan that someone with no context could follow: tasks of 2 to 5 minutes each, exact file paths, complete code, test commands with expected output, and a commit per task. Written for Hermes Agent and saved to `docs/plans/`. Reach for it before a multi-step feature or before handing work to subagents.

## Example prompts

- "Write an implementation plan for adding email and password login to the Flask app in `src/app.py`. Don't implement anything yet."
- "Break the CSV export feature in `docs/specs/report-export.md` into bite-sized tasks a subagent can execute without asking questions."
- "This plan says 'Task 1: build authentication system'. Rewrite it at the right granularity with file paths and test commands."

## Example output

````markdown
# Email Login Implementation Plan

> **For Hermes:** Use subagent-driven-development skill to implement this plan task-by-task.

**Goal:** Users can register and log in with email and password.
**Architecture:** User model with bcrypt hash, two JSON endpoints, session cookie.
**Tech Stack:** Python 3.11, Flask, bcrypt, pytest

---

### Task 1: Create User model with email field

**Objective:** Add a User class that stores an email.

**Files:**
- Create: `src/models/user.py`
- Test: `tests/models/test_user.py`

**Step 1: Write failing test**
```python
def test_user_stores_email():
    assert User(email="a@example.com").email == "a@example.com"
```

**Step 2: Run test to verify failure**
Run: `pytest tests/models/test_user.py::test_user_stores_email -v`
Expected: FAIL, "User not defined"

**Step 3: Write minimal implementation** (complete code for `src/models/user.py`)
**Step 4: Run test to verify pass**, expected: PASS
**Step 5: Commit** `git commit -m "feat: add User model with email"`

### Task 2: Add password hash field to User
...
````

*Illustrative sample, not a recorded run.*
