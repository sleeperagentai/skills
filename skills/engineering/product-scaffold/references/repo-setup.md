# Repository setup through cloud-infrastructure

The GitHub repository is declared in the `cloud-infrastructure` Terraform repository and created by its apply. Do not create it with `gh repo create` or in the browser: a repository made by hand drifts from the declared state.

Read that repository's `README.md` and `infra/terraform/stacks/github/README.md` at the start of every run. They are the source of truth; if they differ from this page, follow them and tell the user what changed.

## 1. Find the infrastructure repository

Look for a local checkout (ask the user for the path only if a search of the workspace does not find one). If there is none, clone it. Update it from its default branch before changing anything, using `gitbutler`.

## 2. Settle the repository's settings

These come from step 1 of the skill; confirm none is missing before writing:

- Owner: one of the var-files in `infra/terraform/stacks/github/owners/`. A new owner is a separate, larger change: ask before adding one.
- Name, description, visibility, homepage, topics.
- Issues, wiki, discussions, and any other option the module's `variables.tf` offers that the user cares about. Read `modules/github/repositories/variables.tf` for the list and the defaults, and ask about each option that is not obviously irrelevant.
- Branch rules: whether the default branch requires a pull request, reviews and status checks. Check the owner's plan first: rulesets on private repositories need a paid plan, and the var-file comments say what the owner has.

## 3. Declare it

On a new branch, add the entry to the owner's var-file:

```hcl
repositories = {
  "my-product" = {
    description = "What it is"
    visibility  = "private"
  }
}
```

Do not set `import_existing` for a new repository; that flag adopts one that already exists. Run the repository's format and lint tasks. Commit and push with `gitbutler`, then open a pull request.

## 4. Plan, and get it approved

The plan workflow runs on the pull request and posts the plan as a comment. Wait for it, read it, and show the user the part for this owner in plain words: what will be created, changed or destroyed.

A correct plan creates the new repository (and its ruleset, if chosen) and touches nothing else. If it shows any other change or any destroy, stop and tell the user before asking for anything.

Ask: "Approve this plan and merge the infrastructure pull request?"

## 5. Merge and apply

After approval:

1. Merge the pull request.
2. Run the apply workflow from the default branch for this owner's target, with its confirmation input set (for example `gh workflow run terraform-apply.yml -f target=github-<owner> -f confirmed=true`). The user's approval of the plan in step 4 is what that confirmation stands for; if the plan on the default branch differs from the one they approved, show the new plan and ask again.
3. Watch the run to the end (`gh run watch`). On failure, read the log, fix the cause through a new pull request, and repeat from step 4.
4. Verify with `gh repo view <owner>/<name>` that the repository exists with the approved settings.

## 6. Connect the local repository

1. Initialise the repository in the existing project directory, the one that holds `idea/`. Do not create a second folder.
2. Set it up for `gitbutler` and add the new repository as the remote.
3. If the repository is empty, the first commit on the default branch is a minimal one (README and licence) so that all real work can arrive by pull request. Ask for approval before that first push.
4. All further work goes on a branch and lands in step 7 of the skill.

## Other infrastructure

If step 1 chose hosting or a domain that the infrastructure repository also manages (its `vercel` and `dns` stacks), declare those the same way: a pull request, the plan shown, approval, merge, apply. Ask whether to do it now or when the first deploy is needed.

## Never

- Apply a plan the user has not seen.
- Remove or rename another repository's entry.
- Put a token or secret in a var-file, a commit or a pull-request description.
- Run `terraform state` commands or a destroy without the user asking for exactly that.
