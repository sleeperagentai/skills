# github-repo-management

Handles repository-level GitHub work: cloning, creating and forking repos, keeping forks in sync, editing settings and branch protection, setting Actions secrets, cutting releases, running workflows and creating gists. Each task is shown with `gh` and with a `git` plus `curl` fallback.

## Example prompts

- "Fork pallets/flask, clone my fork, and add the original as an upstream remote so I can keep it in sync."
- "Create a private repo called invoice-parser from the folder I am in, MIT licence, and push what is here."
- "Cut release v1.2.0 for this repo with generated notes and attach ./dist/invoice-parser-amd64."

## Example output

```text
$ gh repo fork pallets/flask --clone
Created fork octocat/flask
Cloning into 'flask'...
Cloned fork

$ cd flask && git remote -v
origin    https://github.com/octocat/flask.git (fetch)
origin    https://github.com/octocat/flask.git (push)
upstream  https://github.com/pallets/flask.git (fetch)
upstream  https://github.com/pallets/flask.git (push)

Your fork is at octocat/flask, cloned to ./flask, with pallets/flask
set as the upstream remote.

To pull in upstream changes later:
  git fetch upstream
  git checkout main
  git merge upstream/main
  git push origin main
or in one step: gh repo sync octocat/flask
```

*Illustrative sample, not a recorded run.*
