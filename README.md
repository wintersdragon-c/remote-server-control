# remote-server-control

Codex/agent skill for safe remote GPU server operations in an RLVR/GDPO research workflow.

## What It Covers

- Interactive PTY SSH to the remote A800 server
- Server-side environment setup and GPU checks
- Explicit single-file `scp -P` uploads with target verification
- Directory/batch upload discipline with `rsync --dry-run`
- Plan gates before risky research or baseline-affecting work
- Server-side smoke-test requirements before claiming a chain is usable

## Install

Copy the skill directory into an agent skills directory:

```bash
mkdir -p ~/.agents/skills/remote-server-control
cp skills/remote-server-control/SKILL.md ~/.agents/skills/remote-server-control/SKILL.md
```

## Source

The main skill file is:

```text
skills/remote-server-control/SKILL.md
```

## License

MIT
