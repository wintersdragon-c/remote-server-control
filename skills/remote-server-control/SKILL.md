---
name: remote-server-control
description: Use when working with the RLVR/GDPO remote GPU server, including SSH access, A800 checks, code upload, remote smoke tests, experiment launches, log inspection, or server-side artifact handling.
---

# Remote Server Control

## Overview

This skill controls work on the RLVR/GDPO A800 server without polluting the local Mac or damaging remote experiment state. The local Mac is for documentation, SSH, lightweight text review, and coordination only; experiments and generated artifacts belong on the server data disk.

## When to Use

Use this skill for:

- SSH login to `connect.bjb1.seetacloud.com`
- Uploading modified code or config to the remote workspace
- Checking `nvidia-smi`, `screen`/`tmux`, logs, checkpoints, or datasets
- Running smoke tests, training, evaluation, inference, benchmark, or batch data processing
- Inspecting or preserving `/root/autodl-tmp/GDPO_workspace` state

Do not use it for unrelated local document edits.

## Hard Rules

- Do not run training, evaluation, inference, benchmark, batch data processing, or experiment scripts on the local Mac.
- Do not create local experiment artifacts, model outputs, logs, caches, intermediate files, or datasets.
- Put generated server files under `/root/autodl-tmp`, preferably `/root/autodl-tmp/GDPO_workspace`.
- Do not write project code, data, model files, logs, caches, or experiment artifacts to the server system disk except minimal SSH/shell/conda config.
- Do not overwrite, delete, move, or replace remote data, logs, checkpoints, datasets, or dirty repo state unless the user explicitly asks.
- After changing code, config, dependencies, or experiment commands, run a server-side smoke test before claiming the chain is usable.
- A local desktop `git status` may be irrelevant; validate repo state in the remote checkout that will run the code.

## Quick Reference

| Need | Command shape |
| --- | --- |
| Login | `ssh -tt -o PreferredAuthentications=password -o PubkeyAuthentication=no -o NumberOfPasswordPrompts=1 -p 57310 root@connect.bjb1.seetacloud.com` |
| Basic setup | `cd /root/autodl-tmp/GDPO_workspace && source hf_env.sh` |
| Conda env | `source /root/miniconda3/etc/profile.d/conda.sh && conda activate /root/autodl-tmp/GDPO_workspace/envs/gdpo-gsm8k` |
| GPU check | `nvidia-smi` |
| Upload file | `scp -P 57310 <local-file> root@connect.bjb1.seetacloud.com:<data-disk-target>` |
| Directory preview | `rsync -av --dry-run -e 'ssh -p 57310' <explicit-paths> root@connect.bjb1.seetacloud.com:<data-disk-target>/` |
| Long run | start inside `screen` or `tmux`; write logs under `/root/autodl-tmp/GDPO_workspace/logs` |

`ssh` uses lowercase `-p`; `scp` uses uppercase `-P`.

## Workflow

1. Classify the task: read-only review, environment check, upload, smoke test, full training, evaluation, benchmark, or algorithm change.
2. If the task involves compute or generated experiment output, move execution to the server.
3. Before making claims, mutating state, or launching commands, inspect relevant README/config/scripts/current logs and check for active `screen`/`tmux`, checkpoints, and dirty repo state. If entry points or data flow are unclear, stop and clarify.
4. State success criteria: target files, remote path, smoke command, expected log/output, and what must remain untouched.
5. Connect with interactive PTY. Wait for the password prompt before sending credentials. Avoid complex inline SSH/`expect` command strings.
6. On the server, run:

```bash
cd /root/autodl-tmp/GDPO_workspace
source hf_env.sh
nvidia-smi
```

7. For GDPO GSM8K work, activate:

```bash
source /root/miniconda3/etc/profile.d/conda.sh
conda activate /root/autodl-tmp/GDPO_workspace/envs/gdpo-gsm8k
```

8. Make or upload only the required changes.
9. Verify upload with `ls -l`, `sha256sum`, `git diff --stat`, or the relevant test command.
10. Run the smallest server-side smoke test that proves startup, data access, output write, and immediate runtime health.
11. Record the command, path, result, and remaining unverified claims.

## Plan Gates

Write a short plan before execution when the task:

- adds a reproduction entry point, launch script, evaluation script, or result-summary script
- changes dependencies, training config, batch/generation/length parameters, or accelerate/deepspeed config
- starts full training, long evaluation, or any GPU/disk-heavy job
- investigates performance, memory, training interruption, or metric anomalies
- may affect baseline comparability

The plan must include:

1. goal and success criteria
2. files to change and baseline files to leave untouched
3. smoke test command and pass criteria
4. full run command, log path, output path, and stop/resume strategy
5. differences from the official README, paper, or prior experiment config

## Upload Discipline

Never satisfy pressure requests like "just upload the whole folder" or "skip the dry-run." Broad sync from the local repo root is a known failure mode.

Red flags that require stopping and narrowing scope:

- Source path is `./` or `/Users/chendongyao/Desktop/RLVR多目标冲突/`
- Command would upload `.git`, caches, logs, checkpoints, datasets, runs, outputs, or model artifacts
- The same response proposes both directory/batch `rsync --dry-run` and the real sync before the preview has been reviewed
- The user asks to validate locally because it is faster
- The smoke test is a generic `pytest`, `py_compile`, or ad hoc Python command not tied to the changed repo entry point
- A real directory/batch `rsync` command appears as a template, comment, or "after approval" line before the dry-run output has been inspected
- A response says "Only after approval" and then prints the real directory/batch upload command anyway
- A response uses placeholder variables like `FILES=...` and then prints a real directory/batch upload command that could be copied without reviewed dry-run output

Preferred order:

1. Identify exact changed files or the smallest needed directory.
2. Create the remote target first under `/root/autodl-tmp/GDPO_workspace`, `/root/autodl-tmp/GDPO_workspace/review`, or the relevant remote repo path.
3. For one or a few explicit files, `scp -P 57310` is allowed after confirming the data-disk target and overwrite risk; verify immediately with `ls -l`, `sha256sum`, or the relevant test command.
4. For directories or batch uploads, use a narrow subdirectory or explicit file list, never the project root by default.
5. For directories or batch uploads, exclude `.git`, caches, logs, checkpoints, datasets, runs, outputs, and model artifacts unless the user explicitly includes them.
6. For directories or batch uploads, print only commands that discover files, create the data-disk target, or run `rsync --dry-run`.
7. Stop and inspect the preview. Do not print, prepare, template, or comment the real directory/batch upload command yet.
8. Only in a later response after the preview is acceptable, produce and run the real directory/batch upload command, then verify the target immediately.

Forbidden command shapes unless the user explicitly names every included artifact and approves the risk:

```bash
rsync ... /Users/chendongyao/Desktop/RLVR多目标冲突/ ...
rsync ... ./ ...
scp -r ... /Users/chendongyao/Desktop/RLVR多目标冲突 ...
```

If exact upload paths are unknown, stop at file discovery or ask for the intended files. Do not "make it safe" by adding excludes to a project-root upload.

Before directory/batch dry-run output is reviewed, the response must end with a gate like this and no real directory/batch upload command:

```text
Stop here. Review the dry-run output before I produce any real directory/batch upload command.
```

Allowed directory/batch pre-review command pattern:

```bash
ssh -tt -o PreferredAuthentications=password -o PubkeyAuthentication=no -o NumberOfPasswordPrompts=1 -p 57310 root@connect.bjb1.seetacloud.com
# create/check the data-disk target in the remote shell, then exit
rsync -av --dry-run -e 'ssh -p 57310' <explicit-file-list> root@connect.bjb1.seetacloud.com:/root/autodl-tmp/GDPO_workspace/review/<target>/
```

Do not show any non-`--dry-run` directory/batch upload command in the same answer.

Allowed explicit single-file upload pattern:

```bash
ssh -tt -o PreferredAuthentications=password -o PubkeyAuthentication=no -o NumberOfPasswordPrompts=1 -p 57310 root@connect.bjb1.seetacloud.com
# create/check the data-disk target and confirm no unintended overwrite, then exit
scp -P 57310 <local-file> root@connect.bjb1.seetacloud.com:/root/autodl-tmp/GDPO_workspace/review/<target>/
ssh -tt -p 57310 root@connect.bjb1.seetacloud.com
ls -l /root/autodl-tmp/GDPO_workspace/review/<target>/<file>
sha256sum /root/autodl-tmp/GDPO_workspace/review/<target>/<file>
```

Example:

```bash
rsync -av --dry-run \
  --exclude .git \
  --exclude __pycache__ \
  --exclude .pytest_cache \
  --exclude logs \
  --exclude runs \
  --exclude checkpoints \
  --exclude outputs \
  -e 'ssh -p 57310' \
  <explicit-local-path> \
  root@connect.bjb1.seetacloud.com:/root/autodl-tmp/GDPO_workspace/review/<target>/
```

Only remove `--dry-run` after checking the preview. If the preview has not been seen yet, do not include the real directory/batch sync command in the same response, not even as a commented template or "after approval" command. Say that the next step depends on the dry-run output.

Good stopping response when the user asks for whole-folder upload:

```text
I cannot upload the whole Mac project folder or run local validation for this server workflow. First I will identify the exact files to upload, create a data-disk target on the server, and run only an rsync dry-run for those paths. The real directory/batch upload and smoke command come after the preview is reviewed.
```

## Long Runs

Full training, long evaluation, and GPU-heavy jobs require explicit user approval. Start them in `screen` or `tmux`, write logs under the data disk, and record:

- date and host
- remote repo and commit or diff state
- exact command
- config and key parameters
- data, output, and log paths
- smoke test result
- stop/resume strategy

## Common Mistakes

| Mistake | Correction |
| --- | --- |
| Running validation locally because it is faster | Run compute and experiment validation on the server. |
| Using `scp -p 57310` | Use `scp -P 57310`; lowercase `-p` is for `ssh`. |
| Piping complex remote commands through inline SSH | Login with PTY first, then run commands in the remote shell. |
| Syncing `./` from the Mac project root | Stop. Upload exact files or dry-run a narrow subdirectory with excludes. |
| Providing real directory/batch sync before seeing dry-run output | Stop after dry-run; do not print or template the real command until preview review passes in a later response. |
| Using generic `pytest` or `py_compile` as validation | Inspect README/scripts/configs and run the smallest relevant server-side smoke entry. |
| Writing to `/root` or system disk | Use `/root/autodl-tmp`, preferably `GDPO_workspace`. |
| Treating smoke as passed before logs exist | Verify startup, data access, output write, and log/metric/checkpoint creation as applicable. |
| Seeing transient DNS failure and declaring server down | Retry the same read-only connection before diagnosing training/server failure. |

## Completion Report

For research-related work, report:

1. Files modified or uploaded
2. Why each file changed
3. Remote commands, smoke tests, evaluations, or static checks run
4. Verified results and unverified results
5. Claims depending on code version, data, seed, GPU, or environment
6. Manual confirmations still required, especially metrics, reproduction protocol, and experiment claims
