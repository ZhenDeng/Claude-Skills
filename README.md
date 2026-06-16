# Claude Skills

Personal [Claude Code](https://claude.com/claude-code) skills, kept here so they can be synced across machines.

## Skills

### `coding-job`
End-to-end orchestrator for a coding job. Runs a disciplined cycle:

**Setup → Spec → Design → Develop → Review → (loop until done) → Verify → Sync spec → PR → (archive)**

It delegates each phase to existing skills (OpenSpec, frontend-design, superpowers, gstack) and enforces a loop gate (tasks done + reviews clean + tests green) before shipping.

## Install on a new machine

1. **Install the plugins this skill orchestrates first** (the skill only chains them — it won't work without them):
   - **OpenSpec** — `openspec-propose`, `openspec-sync-specs`, `openspec-apply-change`, `openspec-archive-change`
   - **frontend-design** — `frontend-design`
   - **superpowers** — `test-driven-development`, `subagent-driven-development`, `using-git-worktrees`, `verification-before-completion`
   - **gstack** — `/review`, `/qa`, `/ios-qa`, `/ios-design-review`
   - `create-pr`

2. **Copy the skill(s) into your skills directory:**
   ```bash
   git clone https://github.com/ZhenDeng/Claude-Skills.git
   cp -R Claude-Skills/coding-job ~/.claude/skills/
   ```

3. **Restart Claude Code.** Skills load at session start, after which `/coding-job` is available.
