---
layout: post
title: "SWE-agent: The Harness Matters as Much as the Model"
date: 2026-12-06 00:00:00
description: Notes on the SWE-agent harness (Yang et al., 2024) and which interface changes moved the SWE-bench score.
tags: coding-agents swe-agent harness
categories: coding-agents
related_posts: false
---

Summary of the SWE-agent harness (Yang et al., 2024, [arXiv 2405.15793](https://arxiv.org/abs/2405.15793)).

The authors did not change the model (GPT-4 Turbo). They changed only the interface between the model and the computer. They call it the **Agent-Computer Interface (ACI)**. With this change, the score on SWE-bench Lite went from 11.0% (shell only) to 18.0% resolved.

## 1. The harness

The agent runs a loop. At each step, the model writes a thought and one command (ReAct style). The harness runs the command in a Docker container and sends back the output. The loop stops when the agent submits a patch. The budget is $4 for each task. If a run goes over the budget, the harness submits the current edits automatically.

The harness has 5 parts:

1. **Search tools:** `find_file`, `search_file`, `search_dir`.
2. **File viewer:** `open`, `goto`, `scroll_up`, `scroll_down`.
3. **File editor:** one `edit` command with a lint check.
4. **Context manager:** it controls which history the model sees.
5. **Prompt:** system prompt, one example run (demonstration), and the task.

The agent can also use normal shell commands, for example `python reproduce.py`.

### The tools

| Tool | Group | What it does |
|---|---|---|
| `find_file` | Search | Finds files by name in the repo. Use it when the agent knows a file name but not where it is. |
| `search_file` | Search | Searches for a string inside one file and lists the matching lines. |
| `search_dir` | Search | Searches for a string across all files in a directory. It returns only file names and match counts, not the matching lines. |
| `open` | Viewer | Opens a file and shows a window of 100 lines, with line numbers, the file path, the total line count, and how many lines are above and below. |
| `goto` | Viewer | Moves the window to a given line number. |
| `scroll_up` / `scroll_down` | Viewer | Moves the window up or down by one window. |
| `create` | Editor | Creates a new file, for example a script that reproduces the bug. |
| `edit` | Editor | Replaces a range of lines (`start:end`) with new text. flake8 runs after the edit. If it finds a syntax, indentation, or undefined-name error, the edit is rejected and the agent sees the error, the bad result, and the original code. |
| `submit` | Control | Ends the run and submits the current edits as the patch. The harness also does this automatically when the $4 budget runs out. |
| shell commands | Shell | Normal commands such as `python reproduce.py`, to run code and tests. |

A typical flow: `create reproduce.py` and run it to see the bug, `search_dir` to find the relevant file, `open` and `goto` to read the code, `edit` to change it, run the script again, then `submit`.

The paper gives 4 design rules for the ACI (§2):

- Actions must be simple and easy for agents to understand.
- Actions must be compact and efficient.
- Feedback must be informative but concise.
- Guardrails must stop errors from spreading and help the agent recover fast.

## 2. Important changes and their impact

All numbers are from the ablation table (Table 3): SWE-bench Lite, GPT-4 Turbo. The full SWE-agent gets 18.0%.

| Ablation type | Variant tested | Resolved | Impact vs. full (18.0%) |
|---|---|---|---|
| Edit | No edit command | 10.3% | −7.7 |
| Edit | Edit without lint check | 15.0% | −3.0 |
| Search | Iterative search (one match at a time) | 12.0% | −6.0 |
| Search | No search tool | 15.7% | −2.3 |
| File viewer | Full file shown | 12.7% | −5.3 |
| File viewer | 30-line window | 14.3% | −3.7 |
| Context | Full history (no collapsing) | 15.0% | −3.0 |
| Prompt | No example run | 16.3% | −1.7 |
| Feedback | Empty-output message | n/a | no separate ablation in the paper |

Details for each change:

**a) Edit command with a lint check**

- Change: one `edit start:end` command replaces a range of lines. Then flake8 runs. If the edit causes a syntax, indentation, or undefined-name error, the harness rejects the edit. The agent sees the error, the bad result, and the original code.
- Impact: no edit command gives 10.3% (−7.7). Edit without the lint check gives 15.0% (−3.0).
- This is the largest single gain.

**b) Short search results**

- Change: `search_dir` shows only file names and match counts. For all three search commands (`find_file`, `search_file`, `search_dir`), the limit is 50 results. If there are more, the harness shows no results and tells the agent to write a narrower query.
- Impact: no search tool gives 15.7% (−2.3). Iterative search (one match at a time, like an IDE) gives 12.0% (−6.0).
- A bad tool is worse than no tool. The paper says that iterative search can use all of the cost budget or the context window.

**c) File viewer with a 100-line window**

- Change: the viewer shows 100 lines with line numbers, the file path, the total number of lines, and the number of lines above and below the window.
- Impact: a 30-line window gives 14.3% (−3.7). The full file gives 12.7% (−5.3).
- Too little context and too much context both make the agent worse.

**d) Short history (context management)**

- Change: the harness keeps the last 5 outputs in full. It collapses each older output to one line.
- When the model gives a malformed output, the harness asks again. It keeps only the first error message and removes all the others from the context.
- Impact: full history gives 15.0% (−3.0).

**e) Clear feedback**

- Change: if a command gives no output, the harness says "Your command ran successfully and did not produce any output." Without this message, the model can think that the command failed.
- The paper gives no separate ablation number for this change.

**f) Example run in the prompt**

- Change: one full example run is in the prompt.
- Impact: without it, 16.3% (−1.7).
