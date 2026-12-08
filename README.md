# required-checks-demo

Tests whether a branch ruleset that requires each CI job by name blocks merges correctly when not every job runs on every pull request.

## Setup

`main` has one ruleset. It requires a pull request and these status checks: `changes`, `job-a`, `job-b`, `job-c`, `job-d`. Nobody can bypass it.

| Workflow | Job | Runs when |
| --- | --- | --- |
| `ci.yml` | `changes` | Every pull request. Detects which areas changed. |
| `ci.yml` | `job-a` | `a/` changed (job-level `if:`) |
| `ci.yml` | `job-b` | `job-a` succeeded (`needs: job-a`) |
| `ci.yml` | `job-c` | `c/` changed (job-level `if:`) |
| `path-filtered.yml` | `job-d` | `d/` changed (workflow-level `on.pull_request.paths`) |

Each job passes when its area's `status` file contains `pass`, and fails otherwise.

## Scenarios

Each scenario is an open pull request. None is meant to be merged.
