# Nimzo evaluation action

Evaluates the Terraform folders a pull request changes against the policies of their Nimzo stacks, and reports the verdict on the pull request.

For each folder of the pull request that holds a changed `*.tf`, `*.tf.json`, `*.tfvars` or `*.tfvars.json` file, the action finds the Nimzo stack imported from this repository at that folder, and evaluates the folder's Terraform files against the policy bundles assigned to the stack. A folder with no Nimzo stack is skipped. The action then reports:

- **The verdict on the job's check**: the action writes it on the check run of the workflow job that runs it, rather than creating a check of its own, and fails the job when the verdict blocks. Mark the job's check as required to block merging (see [Required check](#required-check)).
- **One pull request comment**, updated on every new commit, with one block per changed stack. An evaluated stack opens with a GitHub alert (caution for blocking findings, warning for warnings only, tip when everything passed) that gives the commit checked, the policies and bundles evaluated or how many findings blocked on the previous commit, and a link to its audit in Nimzo. A table lists each finding, blocking first: its policy, linked to Nimzo, its severity, and its file and line. Under it, each finding unfolds into why its policy exists, how to fix it, the rule's message and the offending snippet; blocking findings start unfolded. A stack with no policy to apply, or that could not be evaluated, gets a note: where to assign bundles, or the reason and the link to its audit. Findings that disappeared since an earlier commit are listed as resolved, with the commit that fixed them. A folder with no Nimzo stack gets no block. When the comment would exceed GitHub's size limit, it drops the details, then findings, and points to the job summary, which holds the full verdict. A first run with nothing to report leaves no comment.
- **A review comment on each finding**, when `enable-comments` is `true`, under Files changed: the policy, linked to Nimzo, its severity and resource, why the policy exists, how to fix it, the rule's message, a prompt to copy for an AI assistant, and the fixes Nimzo suggests whose lines the diff shows. A single fix whose lines the diff all shows is a GitHub suggestion on those lines, which **Commit suggestion** applies in one click; otherwise the comment sits on the finding's line, else on the first line of its resource the diff shows, else on the whole file, and shows the fixes as code blocks under their file and lines. A fix the diff does not show is left out. Every new commit updates the comments, moves those whose lines moved, and deletes those of resolved findings. A finding in a file the pull request does not change gets no review comment, since GitHub has nowhere to put it, and the pull request comment still lists it. The findings then get no annotation, whatever `enable-annotations` says. Setting `enable-comments` back to `false` leaves the existing review comments in place. Nimzo evaluates the pull request merged into its base branch, so when the base branch also changed a file, a comment on it can sit a few lines off.
- An annotation on the offending line of each finding, unless `enable-annotations` is `false` or `enable-comments` is `true`, on the job's check: a failure for Critical and High, a warning for Medium, a notice for Low, with the link to the policy in Nimzo. They show in the pull request's Checks tab and on their lines under Files changed. Every finding gets one: the check run takes them 50 per request, without the cap of 10 per level that annotations written from a step have. Errors, skipped folders and findings without a location are annotated from the step. With `enable-annotations: false`, the findings get no annotation, while errors and skipped folders still do; the comment, the job summary and the check's summary are unchanged.
- **The job summary**, on the workflow run's page, with the full verdict.
- The [`verdict` output](#verdict-output), for the workflow's next steps.

The action runs on `pull_request` events only. It fails a pull request that changes more files than GitHub lists (3000), since the folders of the unlisted ones would go unevaluated.

Nimzo records each evaluation on its stack with the pull request number and branch, and the commit evaluated: the workflow's `GITHUB_SHA`, which `actions/checkout` checks out by default on a pull request, the pull request merged into its base branch.

## Usage

```yaml
name: Nimzo

on:
  pull_request:

permissions:
  contents: read
  pull-requests: write
  checks: write
  actions: read
  packages: read

# A newer commit cancels the run of the previous one.
concurrency:
  group: nimzo-${{ github.event.pull_request.number }}
  cancel-in-progress: true

jobs:
  evaluate:
    name: Evaluate policies
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      - uses: nimzo/nimzo-action@main
        with:
          nimzo-token: ${{ secrets.NIMZO_TOKEN }}
```

| Input                | Default               | Description                                                                                                                          |
| -------------------- | --------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `nimzo-token`        | required              | Organization API key (`ak_…`) the Nimzo CLI sends to the governance API, see [Token](#token)                                         |
| `github-token`       | `${{ github.token }}` | Token the action calls GitHub with, see [Permissions](#permissions)                                                                  |
| `nimzo-version`      | `latest`              | Tag of the CLI package to run, or the digest (`sha256:…`) of its manifest                                                            |
| `nimzo-cli-package`  | `nimzo/nimzo-cli`     | Package of `ghcr.io` the CLI is downloaded from, see [Staging](#staging)                                                             |
| `enable-comments`    | `false`               | Writes a review comment on each finding of the changed files, with the fixes Nimzo suggests, instead of annotations                  |
| `enable-annotations` | `true`                | Annotates each finding on its line, unless `enable-comments` is `true`; `false` leaves the findings out of the annotations           |
| `plan-file`          | unset                 | Terraform plan JSON to evaluate instead of the changed folders, written into its stack folder, see [Terraform plan](#terraform-plan) |
| `environment`        | unset                 | Name of the environment of the stack to evaluate, see [Environment](#environment)                                                    |
| `timeout`            | the CLI's (300)       | Seconds the CLI waits for the evaluation of each folder, see [Timeout](#timeout)                                                     |

### Permissions

The `github-token` needs these permissions, set in the workflow's `permissions` block:

- `contents: read`: to read the checked-out code.
- `pull-requests: write`: to list the pull request's changed files, and write the comment and the review comments.
- `checks: write`: to write the verdict, its summary and its annotations on the job's check run.
- `actions: read`: to find the job's check run among the jobs of the workflow run. A private repository needs it; a public one lists its jobs to anyone. Without it, the action says so in the job log and leaves the annotations out, and still reports the verdict everywhere else.
- `packages: read`: to download the Nimzo CLI from GitHub Packages.

### Terraform plan

Set `plan-file` to evaluate a Terraform plan instead of the folders the pull request changes. Write the plan JSON into its stack folder: the action sends the plan with the Terraform files of that folder, so each finding points at its resource block in the code, and a plan with no `.tf` or `.tf.json` file next to it fails the step. A plan outside the workspace, or a missing file, fails the step too. The folder is matched to its Nimzo stack as a changed folder is (see [How folders map to stacks](#how-folders-map-to-stacks)), and only its own files are sent: a resource of a local module in a subfolder points at its `module` block.

```yaml
steps:
  - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
  - uses: hashicorp/setup-terraform@dfe3c3f87815947d99a8997f908cb6525fc44e9e # v4.0.1
    with:
      # The wrapper adds its own lines to the output of a command, which would break the redirected JSON.
      terraform_wrapper: false
  - run: |
      terraform -chdir=infra/prod init -input=false
      terraform -chdir=infra/prod plan -input=false -var-file envs/prod.tfvars -out plan.out
      terraform -chdir=infra/prod show -json plan.out > infra/prod/plan.json
  - uses: nimzo/nimzo-action@main
    with:
      nimzo-token: ${{ secrets.NIMZO_TOKEN }}
      plan-file: infra/prod/plan.json
      environment: prod
```

The policies run on the plan: the values Terraform will apply, including those known only once the variables are read. Each finding shows the value its policy read and, when it comes from a variable, the line of the variables file or of the declaration that sets it. Nimzo suggests no fix for a plan.

### Environment

Set `environment` to the name of an environment of the stack, as Nimzo shows it, such as `prod`, with or without `plan-file`. Its variables file is loaded, and the policy parameters of that environment apply. A stack with no environment of that name is skipped; when every evaluated stack is, the step fails, so a mistyped name cannot pass.

### Timeout

An evaluation ends once Nimzo has suggested the fixes of its findings, which can take up to 15 minutes. The CLI waits 300 seconds for each folder by default, and a folder that takes longer is reported as "Could not evaluate". Set `timeout` to wait longer, such as `900`, and give the job a `timeout-minutes` above it.

### Staging

The CLI binary decides which Nimzo the action calls and links to. The staging build is in the private package `nimzo/nimzo-cli-staging`: Nimzo grants your repository read access to it, and you set `nimzo-cli-package: nimzo/nimzo-cli-staging`.

Staging is only reachable from the Nimzo tailnet. To use it, Nimzo gives you a Tailscale OAuth client: store its client ID and secret as repository secrets, and join the tailnet with the [Tailscale action](https://github.com/tailscale/github-action) before the Nimzo action:

```yaml
- uses: tailscale/github-action@064b10558093f38325e838ddea35486bdc6b1d5c # v4.4.0
  with:
    oauth-client-id: ${{ secrets.TS_OAUTH_CLIENT_ID }}
    oauth-secret: ${{ secrets.TS_OAUTH_SECRET }}
    tags: tag:ci
- uses: nimzo/nimzo-action@main
  with:
    nimzo-token: ${{ secrets.NIMZO_TOKEN }}
    nimzo-cli-package: nimzo/nimzo-cli-staging
```

The job joins the tailnet as an ephemeral machine, and leaves it when the job ends.

### Verdict

The verdict concludes, the worst case first:

| Verdict    | Job      | When                                                                                                                                                                     |
| ---------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| ❌ failure | fails    | A blocking finding, or a folder or policy that could not be evaluated, stated plainly                                                                                    |
| ⚠️ neutral | succeeds | Only findings that do not block, or a folder whose Nimzo stack has no policy to apply: "No policies applied" (no bundle assigned, or no published policy in its bundles) |
| ✅ success | succeeds | No finding, the changed folders have no Nimzo stack, or the pull request changes no Terraform folder                                                                     |

GitHub cannot show a job as neutral, so a neutral verdict leaves the job green: its findings show as warnings in the comment, the annotations and the [`verdict` output](#verdict-output).

Which findings block follows the enforcement mode set in Nimzo for the folder's stack, or else for the organization: Critical and High findings by default, Medium ones too under "Errors and warnings", every finding under "All findings".

"Could not evaluate" names the cause plainly: Nimzo's error message, the reason of a task that failed (such as `POLICY` for a policy that crashed, or `TIMEOUT`), or that the `nimzo-token` is expired or invalid. An error Nimzo did not explain, such as an unreachable host or a proxy's page, shows only "Nimzo could not be reached or sent an unexpected response", and a task that failed for a reason other than `POLICY` or `INVALID_INPUT` shows only "Nimzo could not execute the evaluation" with its reason: re-run the job with debug logging to see the full error in the log. "No policies applied" is the one case that is not red: assign a bundle to the stack in Nimzo to check it.

When the action cannot run at all, such as when the CLI cannot be downloaded, the job fails with the error, which the action also writes on the job's check.

A finding is the same from one commit to the next when its folder, policy, resource and message are the same: moving code to other lines, or rebasing the branch, keeps it. A finding of a folder that could not be evaluated on the latest commit is listed as not re-evaluated, rather than resolved.

### Required check

In the repository's branch protection rule or ruleset, require the status check of the job that runs the action, after it has run once. The check is named after the job: its `name` (**`Evaluate policies`** in [Usage](#usage)), or else its id. Renaming the job renames the check, so update the rule with it. Warnings never block, since a neutral verdict leaves the job green.

### Verdict output

The `verdict` output is the verdict as JSON. Give the action step an `id`, and read the output in a later step through an environment variable:

```yaml
- uses: nimzo/nimzo-action@main
  id: nimzo
  with:
    nimzo-token: ${{ secrets.NIMZO_TOKEN }}

- name: Show the verdict output
  if: always()
  env:
    VERDICT: ${{ steps.nimzo.outputs.verdict }}
  run: echo "$VERDICT" | jq .
```

Never write `${{ steps.nimzo.outputs.verdict }}` inside `run:`: the findings' messages hold quotes that break the shell command, and text from the pull request would run as shell code.

The output looks like this:

```json
{
  "conclusion": "failure",
  "title": "1 blocking finding",
  "folders": [
    {
      "path": "stacks/vpc",
      "outcome": "failed",
      "taskId": "01a15a0a-c94e-7675-8d10-4e0fbacd85f7",
      "message": null,
      "errorCode": null,
      "taskFailureReason": null
    }
  ],
  "findings": [
    {
      "key": "5c2d9a1e7b3f4a60",
      "folder": "stacks/vpc",
      "blocking": true,
      "policyId": "NIMZO_EC2_001",
      "title": "EC2 instance does not require IMDSv2",
      "description": "An aws_instance that does not set metadata_options.http_tokens to \"required\" allows IMDSv1…",
      "severity": "High",
      "remediation": "Add a metadata_options block to the aws_instance resource and set http_tokens = \"required\".",
      "resourceType": "aws_instance",
      "resourceId": "aws_instance.web",
      "message": "EC2 instance 'aws_instance.web' must require IMDSv2 for instance metadata access",
      "file": "stacks/vpc/main.tf",
      "line": 11,
      "value": null,
      "valueFile": null,
      "valueLine": null
    }
  ],
  "staleFindings": [],
  "resolvedFindings": []
}
```

- A folder's `outcome` is `passed`, `warning` (only findings that do not block), `failed`, `skipped` (no Nimzo stack), `no_policies` (no policy applies to its stack) or `error`. For an `error`, `errorCode` is the error code of Nimzo's refusal (such as `GOVERNANCE_BUNDLE_NOT_FOUND` or `GENERIC_UNAUTHORIZED`) and `taskFailureReason` why its task failed (`ZIP`, `INVALID_INPUT`, `POLICY`, `TIMEOUT` or `INTERNAL`).
- A finding's `blocking` says whether it blocks under the enforcement mode Nimzo applied.
- `file` is relative to the repository root; `file` and `line` are `null` when Nimzo reports no location.
- `value` is the value the policy read at the offending attribute, any JSON value, `******` when sensitive, `null` when it read none; `valueFile` and `valueLine` say where it is set when it comes from a variable, and are `null` otherwise.
- A folder's `outcome` is also `skipped` when its stack has no environment with the `environment` input's name, and `taskFailureReason` can be `ENVIRONMENT_FILE_NOT_FOUND` when the environment's variables file was not sent.
- `staleFindings` and `resolvedFindings` hold `{ key, folder, policyId, title, severity, resourceId, blocking, file, line, resolvedIn }`; `resolvedIn` is the commit a resolved finding was first missing from, and `null` for a stale one.

### How folders map to stacks

A folder is matched to the stack imported from `https://github.com/<owner>/<repo>` with that folder as its path. `.` is the repository root. The stack must have been imported with the repository's HTTPS URL.

## Current limits

- The action runs on Linux x64 runners only.
- Pull requests from forks and from Dependabot cannot be evaluated: GitHub gives them no secrets, so `nimzo-token` is empty, and a read-only token, so neither the comment nor the job's check can be written. The job fails and says so.
- `nimzo-version` defaults to `latest`, which every change to the CLI republishes, so a new CLI reaches every workflow at once. To pin a CLI, set it to the manifest digest the `Publish package` run of `nimzo/nimzo-cli` prints.

## Token

The CLI authenticates to the Nimzo API with an organization API key, which acts for the organization as a whole rather than for a user, so it keeps working when people leave. Creating one takes the Admin role:

1. In the Nimzo web app, with the organization active, open **Settings → API keys** and create a key. Give it an expiry that suits your rotation and copy it once: it starts with `ak_` and Nimzo never shows it again.
2. Store the key as a repository secret, such as `NIMZO_TOKEN`, and pass it as `nimzo-token`.

A revoked or expired key fails the next evaluation with "Could not evaluate" and the error code `GENERIC_UNAUTHORIZED`. Revoke a key in the same screen and create a new one to rotate it.
