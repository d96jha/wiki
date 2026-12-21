
> how do I setup Claude code in vscode so that it only allows whitelisted commands

To lock Claude Code down in VS Code so it only runs whitelisted commands, combine permission rules in a Claude Code settings.json file (allow, ask, deny) with a strict permission mode (default or dontAsk). [1](https://code.claude.com/docs/en/settings), [2](https://code.claude.com/docs/en/permissions), [3](https://claude-for.com/guides/how-do-i-configure-claude-code-permissions)

## 1. Pick the right settings file

Claude Code shares permission rules between the VS Code extension and the CLI via JSON files (higher precedence overrides lower): [1](https://scalably.io/blog/claude-code-settings-json), [2](https://www.morphllm.com/claude-code-vscode)

| File | Scope | Commit to Git? |
|------|-------|----------------|
| .claude/settings.json | Project / team rules | Yes |
|.claude/settings.local.json | Personal per-repo overrides | No (gitignored) |
| ~/.claude/settings.json | All projects on your machine | No |


## 2. Add a command allowlist (and guardrails)

Create or edit .claude/settings.json (or .claude/settings.local.json) with a permissions block: [1](https://code.claude.com/docs/en/settings), [2](https://scalably.io/blog/claude-code-settings-json)
```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "permissions": {
    "defaultMode": "default",
    "allow": [
      "Bash(npm run lint)",
      "Bash(npm test *)",
      "Bash(git status)",
      "Bash(git diff *)"
    ],
    "ask": [
      "Bash(git commit *)"
    ],
    "deny": [
      "Bash(git push *)",
      "Bash(rm -rf *)",
      "Bash(sudo *)",
      "Read(./.env)",
      "Read(./.env.*)"
    ]
  }
}
```
Använd koden med försiktighet.

A few syntax details that trip people up:
* Evaluation order is fixed: deny → ask → allow (a narrow allow won't punch through a broader deny).
* Mind the space before *: `Bash(git diff *)` matches git diff arguments, whereas Bash(git diff*) can match unrelated command prefixes without a word boundary.
* Compound commands: Operators like &&, ||, ;, and | are split—every subcommand generally needs to be allowed or it will prompt/block. [1](https://code.claude.com/docs/en/permissions), [2](https://codingnomads.com/claude-code-permission-modes-rules-evaluation), [3](https://claudefolio.com/blog/claude-code-permission-rules-allow-and-deny-syntax)

## 3. Enforce "only whitelisted commands" in VS Code

* Prompt for anything outside the list (recommended): Keep defaultMode as "default" (Manual) or switch the mode selector in the Claude Code panel. Whitelisted commands run without prompting; unlisted ones ask.
* Hard-block unlisted commands (no prompts): Set defaultMode to "dontAsk" so calls that aren't pre-approved are auto-denied instead of prompting.
* Block bypassPermissions: If you want to prevent accidental "YOLO" sessions in VS Code, set "disableBypassPermissionsMode": "disable" under permissions (ideally in managed/org settings if available). [1](https://code.claude.com/docs/en/permissions), [2](https://robcressy.com/blog/claude-code-auto-mode-vs-code), [3](https://claude-for.com/guides/how-do-i-configure-claude-code-permissions)

## 4. Reload & verify

Restart your VS Code Claude Code session after editing settings.json. If you also have the CLI installed, you can run claude doctor in the integrated terminal to catch malformed rules or skipped settings. [1](https://code.claude.com/docs/en/settings), [2](https://www.morphllm.com/claude-code-vscode), [3](https://robcressy.com/blog/claude-code-auto-mode-vs-code), [4](https://claudefolio.com/blog/claude-code-permission-rules-allow-and-deny-syntax)

## Important security caveat

Bash allowlists match command text, not a true OS security boundary—wrappers, paths, or shell constructs (like command substitution) can still complicate enforcement. For untrusted repos or strict compliance, pair allowlists with OS/container sandboxing and/or a PreToolUse hook. For full syntax details, see the Claude Code Configure permissions docs. [1](https://code.claude.com/docs/en/permissions), [2](https://code.claude.com/docs/en/agent-sdk/permissions), [3](https://claude-for.com/guides/how-do-i-configure-claude-code-permissions), [4](https://mfyz.com/claude-code-allowlist-command-substitution-bypass/)

If you share your:
* OS and shell (macOS/Linux/WSL bash/zsh vs. Windows PowerShell)
* Strictness goal (prompt on unlisted commands vs. hard-deny with zero prompts)
* Main dev commands (e.g., pnpm, pytest, cargo, docker)
I can write a ready-to-paste .claude/settings.json tailored to your workflow.

-----
> PreToolUse hook

A PreToolUse hook lets you run your own script right before Claude Code executes any shell command, giving you deterministic validation (regex/AST parsing, flag inspection, subcommand checks) that static permissions.allow rules can't express. [1](https://code.claude.com/docs/en/permissions), [2](https://claudefa.st/blog/tools/hooks/hooks-guide)

## 1. Register the hook in .claude/settings.json

Add a hooks.PreToolUse block matching Bash (and PowerShell if you're on Windows): [1](https://scalably.io/blog/claude-code-hooks-guide), [2](https://dev.to/puritanic/guarding-a-claude-code-skills-inline-shell-commands-with-hooks-4ic8)
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "python3 \"$CLAUDE_PROJECT_DIR/.claude/hooks/allowlist.py\"",
            "timeout": 10,
            "onFailure": "block"
          }
        ]
      }
    ]
  }
}
```
Använd koden med försiktighet.

* "onFailure": "block" (supported in Claude Code v2.1.295+): Ensures a script crash, missing interpreter, or timeout fails closed instead of letting the command run. [1](https://www.formal.ai/blog/claude-code-hooks-security/), [2](https://besk.tech/articles/claude-code-hooks)

## 2. Write the allowlist validator script

Claude Code pipes a JSON payload into your script's stdin with tool_input.command. Your script outputs a structured hookSpecificOutput JSON decision (allow, ask, or deny). [1](https://code.claude.com/docs/en/hooks), [2](https://scalably.io/blog/claude-code-hooks-guide), [3](https://www.certsafari.com/anthropic/claude-developer-foundations/learn/blocking-destructive-tool-calls-with-pretooluse-decisions)

Save this to .claude/hooks/allowlist.py:
```python
#!/usr/bin/env python3
import json
import re
import sys

# Strict regex patterns for allowed commands (full-string match)
ALLOWED_PATTERNS = [
    r"^git\s+(status|diff|log)(\s+[\w./-]+)*$",
    r"^npm\s+run\s+(lint|test|build)$",
    r"^pytest(\s+[\w./-]+)*$",
]

# Reject shell chaining, redirection, or subshells outright
FORBIDDEN_OPERATORS = re.compile(r"[;&|`$<>]|\$\(")

def respond(decision: str, reason: str):
    print(json.dumps({
        "hookSpecificOutput": {
            "hookEventName": "PreToolUse",
            "permissionDecision": decision,
            "permissionDecisionReason": reason,
        }
    }))
    sys.exit(0)

def main():
    try:
        payload = json.load(sys.stdin)
    except Exception:
        respond("deny", "Hook failed to parse tool input JSON.")

    cmd = (payload.get("tool_input") or {}).get("command", "").strip()
    if not cmd:
        respond("deny", "Empty shell command blocked.")

    if FORBIDDEN_OPERATORS.search(cmd):
        respond("deny", f"Shell chaining/redirection is not allowed: {cmd}")

    if any(re.match(pattern, cmd) for pattern in ALLOWED_PATTERNS):
        respond("allow", "Matched project command allowlist.")

    # Use "deny" for hard-blocking, or "ask" to fall back to a VS Code prompt
    respond("deny", f"Command not on allowlist: {cmd}")

if __name__ == "__main__":
    main()
```
Använd koden med försiktighet.

## 3. Key behaviors & caveats to keep in mind

* Decision options: Returning "allow" skips the interactive prompt, "deny" blocks the call and feeds permissionDecisionReason back to Claude so it can adjust, and "ask" hands control to the standard VS Code permission prompt. [1](https://academy.claude.com/courses/claude-code-in-action/hooks), [2](https://www.certsafari.com/anthropic/claude-developer-foundations/learn/blocking-destructive-tool-calls-with-pretooluse-decisions)
* Watch out for permissions.deny: Static deny rules in settings.json still take precedence over a hook returning "allow", so make sure your static rules don't conflict with what your script approves.
* Lock down hook edits: Because a hook runs with your user permissions, add Edit(.claude/**) and Write(.claude/**) (plus Bash(*chmod*)) to permissions.deny so Claude can't modify or disable its own guard script. [1](https://www.formal.ai/blog/claude-code-hooks-security/)
* Verify in VS Code: Reload your Claude Code session (or run /hooks in the prompt box) to confirm the hook is active, then ask Claude to run an unlisted command like ls -la to verify it gets blocked. [1](https://code.claude.com/docs/en/hooks-guide), [2](https://emphasoft.com/blog/claude-code-hooks/)

See the Claude Code Hooks reference for the full input schema and extra fields like updatedInput. [1](https://code.claude.com/docs/en/agent-sdk/hooks), [2](https://code.claude.com/docs/en/hooks)

If you'd like to refine this script, let me know:
* Fallback behavior (hard-deny unlisted commands vs. ask you in VS Code)
* Exact commands & arguments you want whitelisted (e.g., specific git, docker, or package manager subcommands)
* Environment (whether you're on Windows PowerShell or macOS/Linux/WSL)

