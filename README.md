# Elizabeth 453857 Runners pool

This independent repository contributes **one** standard Ubuntu 24.04 GitHub-hosted machine to my Runners fleet. It is a standalone copy, not a fork. The workflow checks out this repository and uses no other account's repository or credentials.

## Schedule and replacement

- Workflow: `.github/workflows/agent.yml` (Linux fleet agent 1).
- Hourly trigger: **7 minutes past each hour, UTC** (`7 * * * *`).
- Pool tag: `github-linux-elizabeth-453857`.
- Repository-scoped concurrency group: `runners-single-agent`.
- One active job, with one pending replacement. New triggers replace the older pending request without cancelling the active worker.
- Scheduled leases last 345 minutes and end before the 360-minute job timeout. The first manual lease can be shorter to stagger renewals against the fleet.

The agent advertises its remaining lifetime to the control plane and requests `/api/drain` when the lease ends or the job is cancelled. Runtime storage is ephemeral; persistent application data belongs in external storage.

GitHub schedules are best effort: events can be delayed or dropped, and schedules in public repositories disable after 60 days without repository activity. This is not an uninterrupted-hosting guarantee.

## Configuration

Set the repository Actions variable `CONTROL_URL` to the existing HTTPS control-plane origin and the repository Actions secret `JOIN_TOKEN` to the fleet join credential. Do not commit the credential.

The native agent bundle is downloaded from that control plane and verified with its SHA-256 digest. The agent environment excludes GitHub job credentials, and checkout does not persist credentials.

Use **Actions → Linux fleet agent 1 → Run workflow** for an immediate run. Optional `runtime_minutes` accepts 30–345 minutes. Disable the workflow to stop replacements, then cancel the active run to stop this machine.

## Checks

```sh
python3 -m unittest discover -s tests -v
```

The bootstrap and its tests were copied from `eowynrohan572621/runners-linux-agent` at source revision `2a5f1641372a2a13b17a3574acf262fb92882769`. This repository has its own history and workflow schedule.
