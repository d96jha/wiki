
> I want to use a local agent

If you want a fully local agent that runs on your own hardware via Ollama,
I recommend starting with Goose for general tasks or Cline / OpenCode for coding,
as they handle local models and tool-calling much more reliably than Claude Code.

## Best Local Agent Options (Paired with Ollama)


| Agent | Best For | Interface | Why It Works Well Locally |
|-------|----------|-----------|---------------------------|
| Goose | General tasks, research, & desktop automation | Desktop App & CLI | Supports MCP (Model Context Protocol) extensions and performs cleanly even on smaller local models. |
| Cline | Coding with human-in-the-loop review | VS Code Extension & Desktop | Separates Plan and Act modes, asking for approval before editing files or running terminal commands. |
| OpenCode | Fast, terminal-native coding | CLI | Open-source alternative to Claude Code built specifically to work smoothly with local model endpoints. |
| OpenHands | Autonomous, multi-step software tasks | Web UI (Docker) | Gives the agent an isolated sandbox, browser, and terminal to work independently on larger tasks. |
| OpenClaw | Always-on personal assistant | Cross-app / Background | Connects to local apps, browsers, and messaging tools for long-running personal workflows. |


## Quick Start: Running Goose or OpenCode with Ollama

1. Pull a tool-capable local model. Local agents rely heavily on function calling. Pull a strong model that fits your RAM/VRAM:
   * 16 GB RAM: ollama pull gpt-oss:20b or ollama pull devstral-small-2
   * 32 GB+ RAM / 24 GB VRAM: ollama pull qwen3.8:27b or ollama pull qwen3-coder:30b
2. Increase the context window. Agents send large system prompts and file contents. In Ollama's settings (or via `OLLAMA_CONTEXT_LENGTH=32768`), bump the context length up from the default 4K/8K so the agent doesn't forget instructions mid-task.
3. Connect the agent. Point your chosen agent's provider settings to Ollama (`http://localhost:11434`) and select the model you pulled.

To give you exact install commands and the best model configuration, let me know:
* Primary use case (coding, personal automation/desktop tasks, or web research)
* Preferred interface (terminal CLI, VS Code, or a standalone desktop app)
* Hardware specs (OS and RAM/GPU VRAM)

----
Follow up:
> coding, terminal and M6 mini with 32Gb

With an M6 Mac mini (32 GB unified memory), your best terminal setup is
OpenCode paired with Qwen 3.8 27B or Inkling 2 Mini via Ollama.

Because the base M6 has 170 GB/s memory bandwidth, Mixture-of-Experts (MoE) models
or compact dense models give you the best balance of fast token generation and headroom for a 64K context window.
[1](https://modelfit.io/blog/best-llm-mac-mini-m6-32gb/)

## 1. Best Models for M6 32 GB

Pick one of these two depending on whether you want raw coding depth or faster agent loops:
* qwen3.8:27b (~17–18 GB): The strongest overall dense model that fits comfortably on 32 GB. It excels at multi-file edits and complex tool-calling while leaving ~14 GB for macOS and your KV context cache. [1](https://www.agenticwire.news/article/best-ollama-model-for-coding), [2](https://modelfit.io/blog/best-llm-mac-mini-m6-32gb/), [3](https://medium.com/data-science-collective/the-local-llm-cheat-sheet-for-2027-which-model-file-and-app-for-your-mac-or-gpu-642c7a25d67d)
* inkling-2-mini (26B total / 5.4B active): A fast MoE-style looped model built specifically for agentic coding and terminal use. Because only 5.4B parameters are active per token, tool loops feel noticeably snappier on the M6. [1](https://ollama.com/library/inkling-2-mini)
* qwen3.6:35b-a3b (~20 GB): Another great MoE alternative with only 3B active parameters per token, offering fast prompt prefill when reading large codebases. [1](https://saintlypioneer.medium.com/best-local-llms-for-coding-on-your-mac-in-november-2026-16gb-to-128gb-picks-68625d99becd), [2](https://llmcheck.net/best-llm/mac-mini-m6-32gb/), [3](https://ollamaherd.com/guides/apple-silicon-models)

## 2. Terminal Setup Commands

1. Install OpenCode via Homebrew or the official install script:
   ```bash
   curl -fsSL https://opencode.ai/install | bash
   ```
   (Använd koden med försiktighet.)
2. Set Ollama's context length to 64K (OpenCode requires at least 64K to handle system prompts and repo context without dropping instructions):
   ```bash
   launchctl setenv OLLAMA_CONTEXT_LENGTH 65536
   ```
   (Använd koden med försiktighet.)
   (Restart the Ollama app after running this so the environment variable takes effect).
3. Pull your model and launch OpenCode directly from your project directory: [1](https://docs.ollama.com/integrations/opencode)
   ```bash
   ollama pull qwen3.8:27b
   cd /path/to/your/project
   ollama launch opencode --model qwen3.8:27b
   ```
   (Använd koden med försiktighet.)

## M6 32 GB Performance Tips

* Keep the model warm. Set OLLAMA_KEEP_ALIVE=30m so the 18 GB model doesn't unload between terminal runs and force a cold reload.
* Watch your memory ceiling. Close heavy browser tabs or Docker containers while coding; a 27B model + 64K context uses roughly 22–24 GB of your 32 GB unified memory.
* Enable Flash Attention. Toggle Flash Attention on in Ollama's settings (or set `OLLAMA_FLASH_ATTENTION=1`) to cut memory usage on long code context windows. [1](https://haimaker.ai/blog/ollama-opencode-setup/), [2](https://modelfit.io/blog/best-llm-mac-mini-m6-32gb/), [3](https://medium.com/data-science-collective/the-local-llm-cheat-sheet-for-2027-which-model-file-and-app-for-your-mac-or-gpu-642c7a25d67d)

Would you like help setting up:
* MCP servers (e.g., GitHub, PostgreSQL, or web search) inside OpenCode
* A dual-model setup (pairing a tiny fast model for autocomplete with your 27B agent)
* Strict privacy/offline locks so nothing ever hits Ollama's cloud endpoints?

----
Follow up:
> Strict privacy/offline locks so nothing ever hits Ollama's cloud endpoints?

To lock down both Ollama and OpenCode on your M6 Mac mini so zero code, prompts, or metadata ever leave your machine, apply these three layers of protection:

## 1. Lock Down Ollama (OLLAMA_NO_CLOUD=1)

Ollama includes a built-in cloud/web-search killswitch (`OLLAMA_NO_CLOUD`). Setting this disables all `:cloud` model routing and hosted web search tools. [1](https://jazz.security/dlp-explained/dlp-basics/how-to-use-ai-without-sending-data-to-the-cloud/), [2](https://github.com/Pnwcomputers/ULTIMATE-CYBERSECURITY-MASTER-GUIDE/blob/main/AI/offline-llm.md), [3](https://openveil.app/blog/does-ollama-local-only-mode-block-model-downloads-and-update-checks), [4](https://blog.echomelon.com/ollama-offline-roleplay-local-and-cloud)
1. Set the environment variable for the macOS app and bind Ollama strictly to localhost (127.0.0.1) so nothing on your local network can reach it either: [1](https://docs.ollama.com/faq)
   ```bash
   launchctl setenv OLLAMA_NO_CLOUD 1
   launchctl setenv OLLAMA_HOST "127.0.0.1:11434"
   ```
   (Använd koden med försiktighet.)
2. Restart the Ollama app, then verify the lock in your server logs:bash
grep "Ollama cloud disabled" ~/.ollama/logs/server.log
Använd koden med försiktighet.
You should see Ollama cloud disabled: true. (Note: This blocks cloud inference and web search, though ollama pull and app update checks still use the network unless blocked by a firewall). [1](https://www.betterclaw.io/tools/agent-error-decoder/ollama-cloud-disabled), [2](https://docs.ollama.com/faq), [3](https://openveil.app/blog/does-ollama-local-only-mode-block-model-downloads-and-update-checks)

## 2. Lock Down OpenCode

By default, OpenCode checks for updates, fetches model metadata (models.dev), and allows session sharing. Create or edit `~/.config/opencode/opencode.json` to restrict it strictly to your local Ollama provider: [1](https://github.com/anomalyco/opencode/issues/16117), [2](https://vdf.ai/blog/opencode-local-llm-setup/)
```json
{
  "$schema": "https://opencode.ai",
  "autoupdate": false,
  "share": "disabled",
  "enabled_providers": ["ollama"],
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "options": {
        "baseURL": "http://127.0.0"
      },
      "models": {
        "qwen3.8:27b": {
          "name": "Qwen 3.8 27B (Local)"
        }
      }
    }
  }
}
```
(Använd koden med försiktighet.)
* `enabled_providers: ["ollama"]` prevents OpenCode from falling back to any external API keys in your shell environment.
* `share: "disabled"` removes the ability to accidentally upload a session transcript via `/share`. [1](https://vdf.ai/blog/opencode-local-llm-setup/)

## 3. OS-Level Egress Block (Optional Hard Air-Gap)

If you work on proprietary or regulated codebases and want mathematical certainty that neither binary can make outbound calls (even for update checks or telemetry):
* Application Firewall (LuLu — free & open-source for macOS): Install LuLu, pull your models first, and create a Block rule for both ollama and opencode for all outbound connections outside 127.0.0.1.
* Quick Verification Test: Turn off Wi-Fi / unplug Ethernet on your Mac mini and run a coding prompt in OpenCode. If it responds cleanly without hanging or throwing network errors, your loop is 100% self-contained. [1](https://www.inkeybit.com/blog/ollama-for-privacy-guide), [2](https://blog.echomelon.com/ollama-offline-roleplay-local-and-cloud)
Would you like to:
* Set up local-only MCP servers (like filesystem, Git, or local SQLite) that work offline inside OpenCode
* Configure a project-specific AGENTS.md file so your local model follows your exact coding conventions?

-----
Follow up:
> Set up local-only MCP servers (like filesystem, Git, or local SQLite) that work offline inside OpenCode

To run MCP servers completely offline in OpenCode, pre-cache the packages locally first instead of letting npx -y or uvx hit npm/PyPI every time you start a session. [1](https://opencode.ai/docs/mcp-servers/), [2](https://www.arcade.dev/blog/opencode-mcp-integration/)

(Note: OpenCode already includes built-in file read/write and bash tools, so adding extra MCP servers consumes extra context window tokens. Only enable the specific servers you actively need). [1](https://opencode.ai/docs/mcp-servers/)

## 1. Pre-Install the MCP Packages (While Online)

Install the official/community packages globally on your Mac mini so they run directly from disk with zero network lookups:
```bash
# 1. Install Node-based Filesystem & SQLite MCP servers globally
npm install -g @modelcontextprotocol/server-filesystem mcp-sqlite-server

# 2. Install Python-based Git MCP server via uv (install uv with `brew install uv` if needed)
uv tool install mcp-server-git
```
(Använd koden med försiktighet.)

Verify where the binaries live so you can hardcode their exact local paths:
```bash
which mcp-server-filesystem mcp-sqlite-server mcp-server-git
```
(Använd koden med försiktighet.)

(On Apple Silicon macOS with Homebrew, these typically resolve to `/opt/homebrew/bin/...` or `~/.local/bin/...`).

## 2. Configure Local MCP Servers in OpenCode

Add the mcp block to your existing `~/.config/opencode/opencode.json` (or create a project-level `opencode.json` in your repo root so SQLite/Filesystem paths stay scoped to that project). [1](https://opencode.ai/docs/mcp-servers/), [2](https://www.opencode.asia/config/)
Using the direct binary paths guarantees zero network calls at startup:
```json
{
  "$schema": "https://opencode.ai/config.json",
  "autoupdate": false,
  "share": "disabled",
  "enabled_providers": ["ollama"],
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "options": {
        "baseURL": "http://127.0.0"
      },
      "models": {
        "qwen3.8:27b": {
          "name": "Qwen 3.8 27B (Local)"
        }
      }
    }
  },
  "mcp": {
    "servers": {
      "filesystem": {
        "type": "local",
        "command": [
          "mcp-server-filesystem",
          "/Users/YOUR_USERNAME/Projects"
        ],
        "disabled": false
      },
      "git": {
        "type": "local",
        "command": [
          "mcp-server-git",
          "--repository",
          "."
        ],
        "disabled": false
      },
      "sqlite": {
        "type": "local",
        "command": [
          "mcp-sqlite-server",
          "./local.db"
        ],
        "disabled": false
      }
    }
  }
}
```
(Använd koden med försiktighet.)

Replace `/Users/YOUR_USERNAME/Projects` and `./local.db` with your actual directory and database paths. [1](https://mcp.programnotes.cn/docs/quickstart), [2](https://mcp.so/servers/mcp-sqlite)

## 3. Verify Offline Operation

1. Disconnect Wi-Fi / Ethernet on your Mac mini.
2. Launch opencode inside your project directory and run `/mcps` inside the prompt.
3. Confirm all three servers (filesystem, git, sqlite) show as connected. If you ever want to save context tokens on a session that doesn't need SQLite or Git, type `/mcps` and press Spacebar to toggle individual servers off on the fly. [1](https://opencode.ai/docs/mcp-servers/), [2](https://www.youtube.com/watch?v=uZGDO0L-Dr4), [3](https://blog.wenhaofree.com/en/posts/articles/opencode-mcp-configuration-guide/)

Would you like to:
* Create a project-specific `AGENTS.md` file so your local model follows your exact coding conventions and knows when to use these MCP tools
* Set up tool permissions in `opencode.json` so OpenCode asks for confirmation before running destructive Git or SQLite write commands?


----
follow up:
> I want to write a script that limits what commands an agent is allowed to run. the script is of course both write protected and off-limits

To truly prevent an AI agent from running unauthorized commands—and keep it from modifying or inspecting your guardrails—you need two layers: a deterministic allowlist script that validates commands, and macOS OS-level permissions that lock the agent out of editing that script.

(Note: Because an agent runs under your macOS user account by default, if you can edit a file, the agent can technically edit it too unless you lock it behind root ownership or sandbox-exec).

## Layer 1: Combine OpenCode's Built-in Permissions with a Shell Wrapper

First, lock down OpenCode's native permission rules in ~/.config/opencode/opencode.json so it blocks external file access (external_directory) and routes shell commands cleanly:
```json
{
  "permission": {
    "external_directory": "deny",
    "bash": {
      "*": "ask",
      "git status*": "allow",
      "git diff*": "allow",
      "npm test*": "allow",
      "pytest*": "allow"
    }
  }
}
```
(Använd koden med försiktighet.)

If you want a hard programmatic allowlist (instead of relying on OpenCode's prompts or glob matching), create a restricted shell wrapper at /usr/local/bin/agent-sh:
```bash
#!/bin/zsh
# /usr/local/bin/agent-sh
# Strict allowlist wrapper for local AI agents

set -euo pipefail

# OpenCode / agents invoke custom shells with: <shell> -c "<command>"
if [[ "${1:-}" != "-c" ]] || [[ -z "${2:-}" ]]; then
  echo "BLOCKED: Interactive shells or missing -c flag not permitted." >&2
  exit 126
fi

CMD="$2"

# 1. Block command chaining, subshells, and redirection tricks
if [[ "$CMD" =~ (\;|\&\&|\|\||\$\(|\`|\>|\<) ]]; then
  echo "BLOCKED: Shell chaining, subshells, or redirections are forbidden." >&2
  exit 126
fi

# 2. Extract the base executable (first word)
BASE_BIN="${CMD%% *}"

# 3. Strict Allowlist of permitted commands
case "$BASE_BIN" in
  git|npm|npx|pytest|python3|uv|ls|cat|rg|grep|mkdir|cp|mv)
    ;;
  *)
    echo "BLOCKED: Command '$BASE_BIN' is not on the agent allowlist." >&2
    exit 126
    ;;
esac

# 4. Block dangerous subcommands on allowed binaries (e.g., git push, rm -rf)
if [[ "$CMD" =~ ^git[[:space:]]+(push|reset[[:space:]]+--hard|clean|remote) ]]; then
  echo "BLOCKED: Destructive or network git subcommand forbidden." >&2
  exit 126
fi

# 5. Execute safely inside a restricted subshell
exec /bin/zsh -c "$CMD"
```
(Använd koden med försiktighet.)

Launch OpenCode with this wrapper enforced as its shell:
```bash
SHELL=/usr/local/bin/agent-sh opencode
```
(Använd koden med försiktighet.)

## Layer 2: Make the Script Write-Protected & "Off-Limits" on macOS

To stop a hallucinating or prompt-injected agent from overwriting `/usr/local/bin/agent-sh` (or reading it to find bypasses):
1. Transfer ownership to root and strip read/write permissions from your user:
   ```bash
   sudo chown root:wheel /usr/local/bin/agent-sh
   sudo chmod 711 /usr/local/bin/agent-sh
   ```
   (Använd koden med försiktighet.)
   > 711 (`rwx--x--x`) is the trick here: your user (and the agent) can execute (x) the script, cannot modify (w) it without sudo, and cannot read (r) its source code (`cat /usr/local/bin/agent-sh` returns Permission denied).
2. Add the macOS Immutable Flag (uchg / schg) for extra safety:
   ```bash
   sudo chflags schg /usr/local/bin/agent-sh
   ```
   (Använd koden med försiktighet.)
   With `schg` (system immutable) enabled, not even root can modify or delete the file until you explicitly unlock it (`sudo chflags noschg /usr/local/bin/agent-sh`).
3. Keep `opencode.json` protected too:
   ```bash
   sudo chown root:wheel ~/.config/opencode/opencode.json
   sudo chmod 644 ~/.config/opencode/opencode.json
   ```
   (Använd koden med försiktighet.)
   This lets OpenCode read its own config at startup while preventing the agent from editing opencode.json to loosen its own permissions.

## Optional Layer 3: Kernel-Level Directory Jail (sandbox-exec)

Even with a command allowlist, an allowed tool like python3 or pytest could still run `open('/Users/you/.ssh/id_rsa')`. On macOS, you can wrap OpenCode inside Apple's built-in sandbox-exec so the kernel blocks file reads/writes outside your current project folder:
```bash
sandbox-exec -p '
(version 1)
(allow default)
(deny file-write* (subpath "/Users/YOUR_USERNAME"))
(allow file-write* (subpath "'"$(pwd)"'"))
(allow file-write* (subpath "/Users/YOUR_USERNAME/.local/share/opencode"))
(deny file-read* (subpath "/Users/YOUR_USERNAME/.ssh"))
' SHELL=/usr/local/bin/agent-sh opencode
```
(Använd koden med försiktighet.)

(Replace `YOUR_USERNAME` with your macOS short username).
Would you like to:
* Tailor the allowlist rules in agent-sh for your specific tech stack (e.g., Rust, Go, Python, Node, or Docker)
* Wrap the sandbox-exec + agent-sh command into a single convenient alias like safe-code in your ~/.zshrc?

----
conclusion: start with opencode, use AI to figure out how
it is implemented and how to adapt it for my needs:
* since it is open source the code should be known to e.g. Google AI
