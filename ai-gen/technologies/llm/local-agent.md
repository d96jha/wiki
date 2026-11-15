Building your own local coding agent is much simpler than it sounds:
* at its core, a coding agent is just a while-loop in Python or TypeScript that sends a task to a local LLM, lets the model call file/terminal tools, feeds the output back, and repeats until the task is done. [1](https://www.youtube.com/watch?v=zV4i7Re1obA), [2](https://www.youtube.com/watch?v=QER-0DaC-Gk)

## 1. Set Up the Local Model Runtime (For a 32 GB Mac)

* Pick Your Inference Engine. Install Ollama or LM Studio (or mlx-lm for maximum Apple Silicon speed) to expose an OpenAI-compatible local API on localhost.
* Download an Agentic Coding Model. You need a model trained specifically for reliable tool-calling and long context. For a 32 GB Mac, top open-weight picks include Qwen3.6-35B-A3B (fast Mixture-of-Experts model recommended for 32 GB Macs by Towards AI), Devstral Small 2 (24B), or Qwen3.6-27B. [1](https://www.matterai.so/guides/top-5-open-source-coding-models-for-mac-2026), [2](https://vdf.ai/blog/best-local-llm-for-coding/), [3](https://originshq.com/feeds/best-local-llm-for-coding/)

## 2. Build the 4 Core Tools (The "Harness")

An LLM cannot touch your hard drive on its own—your script acts as the "harness" that executes four essential functions on its behalf: [1](https://github.com/decodingai-magazine/building-a-coding-agent-from-scratch-course), [2](https://www.youtube.com/watch?v=QER-0DaC-Gk)
* `read_file(path, start_line, end_line)` Lets the agent inspect specific sections of your codebase without blowing up its context window.
* `search_code(query)` Runs ripgrep (rg) or grep so the agent can find function definitions and imports across a repository.
* `edit_file(path, old_text, new_text)` Replaces targeted blocks of code instead of rewriting whole files from scratch (which saves tokens and prevents accidental deletions).
* `run_command(cmd)` Runs terminal commands like pytest, npm test, or git diff so the agent can verify its own changes. [1](https://www.jetbrains.com/pages/ai-agents/building/coding-agents/), [2](https://github.com/decodingai-magazine/building-a-coding-agent-from-scratch-course), [3](https://www.youtube.com/watch?v=kU8Tg1_PYJE)

## 3. Wire Up the Minimal Agent Loop in Python

Using the standard openai Python SDK pointed at your local Ollama server, a working prototype takes about 60 lines of code:
```python
import json, subprocess
from openai import OpenAI

client = OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")

tools = [
    {
        "type": "function",
        "function": {
            "name": "read_file",
            "description": "Read contents of a file at the given path.",
            "parameters": {
                "type": "object",
                "properties": {"path": {"type": "string"}},
                "required": ["path"],
            },
        },
    },
    {
        "type": "function",
        "function": {
            "name": "run_command",
            "description": "Run a shell command in the project directory.",
            "parameters": {
                "type": "object",
                "properties": {"cmd": {"type": "string"}},
                "required": ["cmd"],
            },
        },
    },
]

def execute_tool(name, args):
    if name == "read_file":
        with open(args["path"], "r") as f:
            return f.read()[:15000]  # Cap output to protect context window
    if name == "run_command":
        # Pause for human approval before running shell commands
        confirm = input(f"\n[Approve command? y/n]: {args['cmd']} -> ")
        if confirm.lower() != "y":
            return "User denied command execution."
        res = subprocess.run(args["cmd"], shell=True, capture_output=True, text=True, timeout=30)
        return f"STDOUT:\n{res.stdout}\nSTDERR:\n{res.stderr}"

def run_agent(task):
    messages = [
        {"role": "system", "content": "You are a coding agent. Inspect files, make edits, and run tests to verify your work."},
        {"role": "user", "content": task},
    ]
    for _ in range(15):  # Max loop guard to prevent infinite loops
        resp = client.chat.completions.create(model="qwen3.6:35b-a3b", messages=messages, tools=tools)
        msg = resp.choices[0].message
        messages.append(msg)

        if not msg.tool_calls:
            print("\nDone:\n", msg.content)
            break

        for call in msg.tool_calls:
            args = json.loads(call.function.arguments)
            output = execute_tool(call.function.name, args)
            messages.append({"role": "tool", "tool_call_id": call.id, "content": str(output)})

run_agent("Find why tests in tests/test_math.py are failing and fix the bug.")
```

Använd koden med försiktighet.

## 4. Add Essential Guardrails & Context

As highlighted in JetBrains' Autonomous Coding Agent Guide, raw loops fail without a few practical guardrails:
* Project Rules File. Automatically read an AGENTS.md or CLAUDE.md file in your repo root and append it to the system prompt so the agent knows your test commands, style rules, and folder structure. [1](https://www.youtube.com/watch?v=QER-0DaC-Gk)
* Human-in-the-Loop Approvals. Always require confirmation (or run inside a Docker container / Git branch) before letting a local model execute destructive shell commands or git push. [1](https://www.jetbrains.com/pages/ai-agents/building/coding-agents/)
* Context Trimming. Truncate massive command logs and file reads so the conversation history stays within your model's fast KV-cache window (typically 16K–32K tokens on a 32 GB Mac). [1](https://towardsdatascience.com/i-built-a-tool-calling-agent-in-python-heres-how-i-debugged-it/), [2](https://vdf.ai/blog/best-local-llm-for-coding/)
* Framework Alternative. Once you understand the raw loop, you can graduate to open-source agent frameworks like PydanticAI, LangGraph, or inspect open-source terminal agents like Aider and OpenCode to copy their file-diff prompts. [1](https://www.freecodecamp.org/news/how-to-build-your-own-local-ai-agent-with-tool-calling-and-memory/), [2](https://github.com/decodingai-magazine/building-a-coding-agent-from-scratch-course), [3](https://blog.redlinesoft.net/posts/build-custom-autonomous-coding-agent-from-scratch/)

Would you like to:
* Expand this into a complete multi-file CLI agent (with safe diff patching and AGENTS.md support)?
* Connect a local model to an existing open-source harness like OpenCode, Cline, or Aider instead of coding the loop from scratch?
