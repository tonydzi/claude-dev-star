# claude-dev-star

A tool that reads your Claude Code history and draws a star showing where your effort goes: forward (sales, product, content, research) or just keeping the lights on (fixes, admin).

**Who it's for:** people who run many Claude Code sessions and want to know if they are moving forward or standing still.
**What you get:** a web page (`dev-star.html`) with a one-line verdict, plus a data file (`dev-star.json`). Everything stays on your computer.

## Quick start
1. Install Python 3.8 or newer. There is nothing else to install.
2. Download the one script: `curl -O https://raw.githubusercontent.com/tonydzi/claude-dev-star/main/dev_star.py` (in Windows PowerShell write `curl.exe`, plain `curl` is a different command there), or clone the repo.
3. Run `python3 dev_star.py`, then open `dev-star.html` in your browser.

**Done when:** you see a star chart and a verdict line such as "48% of your effort moves you forward".

> Want an AI agent to do it for you? Paste this to Claude Code / Codex / Cursor:
> "Read the 'For AI agents' section of https://github.com/tonydzi/claude-dev-star and set it up for me."

## For AI agents

### Preconditions
- Any OS with Python 3.8+. On Windows use `python` instead of `python3`.
- No packages, no accounts, no keys. No network for the script itself; the generated page asks Google Fonts for a typeface when you open it and falls back to a default font offline.
- Input is the human's local Claude Code transcripts (the `projects` folder inside the Claude Code data folder, the default for `--projects-dir`). The script only reads them.
- Ask the human: how many recent sessions to include (default 50) and whether they have their own directions (see Configure).

### Install
One file, no dependencies. Either clone or download:
```bash
git clone https://github.com/tonydzi/claude-dev-star
cd claude-dev-star
```
or `curl -O https://raw.githubusercontent.com/tonydzi/claude-dev-star/main/dev_star.py` (`curl.exe` in Windows PowerShell).

Run it:
```bash
python3 dev_star.py            # last 50 sessions -> dev-star.html + dev-star.json in the current folder
python3 dev_star.py --n 200    # bigger window
```

### Configure
Flags (from `python3 dev_star.py --help`): `--n N`, `--config CONFIG`, `--projects-dir PROJECTS_DIR`, `--out OUT`.
- `--config my.json` replaces the default directions. Shape: `{"key": {"label": "...", "forward": true, "kw": ["word", ...]}}`. The labels and keywords come from the human's real goals; ask them.
- `--projects-dir` only if transcripts are not in that default folder.

### Verify
```bash
python3 dev_star.py --help
```
Expected: usage text listing `--n`, `--config`, `--projects-dir`, `--out`, exit code 0.
`--help` alone proves only that Python can load the script. For a real end-to-end check, use a fake transcript (no real data touched). This builds it with Python, so it works the same in bash, cmd and PowerShell, and writes into a new `ds` folder in the current directory:
```bash
python3 -c "import json,os; os.makedirs('ds/p1',exist_ok=True); f=open('ds/p1/a.jsonl','w'); [f.write(json.dumps(r)+'
') for r in ({'type':'user','message':{'role':'user','content':'build the api feature'}},{'type':'assistant','message':{'id':'m1','usage':{'output_tokens':500}}})]; f.close()"
python3 dev_star.py --projects-dir ds --out ds-out
python3 -c "import json; d=json.load(open('ds-out.json')); print(d['window_sessions'], d['total_out_tokens'])"
```
Expected: the second command prints `ds-out.html  ds-out.json` and one line `500  1 sessions  * Product & features`; the third prints `1 500`. Sessions with under 200 output tokens are skipped on purpose, so a fixture without an assistant record with `output_tokens` would also exit 0 but report 0 sessions: always check `window_sessions`. Remove `ds`, `ds-out.html`, `ds-out.json` afterwards. (Run here, same layout: passed.)

### Uninstall / rollback
Delete `dev_star.py`, `dev-star.html` and `dev-star.json`. The script never modifies transcripts.

### Rules for the agent
- Read-only on the transcripts folder. Never delete or edit transcripts.
- Do not upload `dev-star.json` or the HTML anywhere: they contain session titles from the human's work. Share only if the human says so.
- Do not judge the human's goals; `forward: true` is their choice, not yours.
- Do not invent flags; use only those printed by `--help`.

## Details

**A strategy radar for your Claude Code sessions — not another cost tracker.**

Plenty of great dashboards tell you *how many tokens you burned and what it cost*
(ccusage, claude-usage, claude-radar, token trackers). Dev Star answers a different
question:

> **Where is my effort actually going — and is it moving me forward, or just keeping
> the lights on?**

![Dev Star demo](docs/demo.png)

It reads your local Claude Code transcripts, classifies each session into a *direction*
with deterministic keyword rules in [dev_star.py](dev_star.py) (no LLM calls, nothing leaves your
machine), and draws a star: one spike per direction, spike length = share of output tokens.

- **Gold spikes** move you forward: sales, product, content, research — the list is `DEFAULT_DIRECTIONS` in [dev_star.py](dev_star.py).
- **Grey spikes** are support work: infra, maintenance, ops.
- A forward direction starving below 10% gets a **pulsing red ring** — that's the spike
  you should be feeding.

The verdict line at the top is the whole point: *"48% of your effort moves you forward;
52% keeps the lights on. Starving: Sales, Content."* If you run tens or hundreds of
sessions a week, this is the drift you can't see from inside any single session.

## Install & run

No dependencies, Python 3.8+:

```bash
curl -O https://raw.githubusercontent.com/tonydzi/claude-dev-star/main/dev_star.py
python3 dev_star.py
```

Open `dev-star.html` in a browser. That's it.

```
python3 dev_star.py --n 200            # bigger window (default: last 50 sessions)
python3 dev_star.py --config my.json   # your own directions & keywords
```

## Make the directions yours

The defaults (sales / product / content / research / infra / ops) fit a small product
team. Your goals are different — edit them. `--config` takes a JSON of the same shape
as the `DEFAULT_DIRECTIONS` block in [dev_star.py](dev_star.py):

```json
{
  "thesis":   {"label": "PhD thesis",      "forward": true,  "kw": ["chapter", "experiment", "citation"]},
  "teaching": {"label": "Teaching",        "forward": true,  "kw": ["lecture", "grading", "syllabus"]},
  "admin":    {"label": "Uni admin",       "forward": false, "kw": ["form", "committee", "email"]}
}
```

`forward: true` means "this moves me toward my actual goals". The star doesn't judge
what your goals are — [dev_star.py](dev_star.py) just shows you whether your sessions agree with them.

## The machine-readable half

`dev-star.json` is written next to the HTML: every session with its direction, tokens
and title, plus the per-direction aggregate. Feed it back to your agents (drop it in a
CLAUDE.md pointer or read it at session start) so they also know where the effort is
going before they start building something new; [FOR-ROBOTS.md](FOR-ROBOTS.md) says what an agent should take from it.

## How it counts

- Only **output tokens** (the work Claude actually produced), deduped by `message.id` —
  Claude Code repeats the usage block on every record of a message, so naive summing
  overcounts significantly; the dedup is in [dev_star.py](dev_star.py).
- Classification is by keywords over the session title + first user message, as implemented in [dev_star.py](dev_star.py). Ties go to
  the highest hit count; sessions with no hits land in "Other". It's deliberately dumb,
  transparent, and editable — no LLM judge, so it's free and reproducible, and the whole classifier is one file, [dev_star.py](dev_star.py).
- Sub-agent sidechains are excluded from the first-message sniffing but their tokens
  count toward the session that spawned them.

## Roadmap

- Task graveyard: surface long-untouched tasks from your tracker with a
  revive / reconsider / bury verdict (we run this internally on our Obsidian task
  registry; a generic adapter needs a frontmatter contract).
- Multi-machine merge: per-host JSON + one fleet-wide star (we run this across 6
  machines; the merge is in our internal version and will land here next).

---

Built by [Palo Alto AI Research Lab](https://github.com/tonydzi) —
we run an autonomous multi-machine Claude Code fleet and publish the parts that
generalize. Issues and PRs welcome at https://github.com/tonydzi/claude-dev-star/issues; if you try it on 100+
sessions we'd love to see your star. First published 2026-08-30, licensed [MIT](LICENSE), cite via [CITATION.cff](CITATION.cff).

---

<!--ecosystem-map:start-->

## 🧩 One piece of a working system

This repository is one piece lifted out of a live operation: one engineer running a fleet of
machines, built with Claude as implementation collaborator; the machines reach consensus with
each other and wake the human only for money or the irreversible. It was extracted after it
survived production, not written as a demo — and it runs on its own: nothing here phones home
to the rest.

**See how the whole thing fits together → [SYSTEM.md](https://github.com/tonydzi/tonydzi/blob/main/SYSTEM.md)**

<!--ecosystem-map:end-->

## AI contributors

This project is built by a human + AI team, and the git log says so: Claude writes most of
the code, Codex and Grok review it, Gemini feeds the research. Each is credited on a commit
**only if its output changed that commit's content** — no decorative credits. Lab-wide
policy, one source for every repo: [AI-CONTRIBUTORS.md](https://github.com/tonydzi/.github/blob/main/AI-CONTRIBUTORS.md).

<!-- READ-WITH-AI:START (generated by read_with_ai.py - do not hand-edit) -->

### READ THIS WITH AI

One click and an agent reads the repo, pulls out the patterns and helps you apply them to your own work.

<a href="https://chatgpt.com/codex?prompt=Read%20this%20repo%3A%20https%3A%2F%2Fgithub.com%2Ftonydzi%2Fclaude-dev-star%20%28%E2%80%9Cclaude-dev-star%E2%80%9D%20-%20Strategy%20radar%20for%20your%20Claude%20Code%20sessions%3A%20where%20your%20effort%20goes%20%E2%80%94%20forward%20vs%20keeping%20the%20lights%20on.%20Zero%20deps%2C%20fully%20local%29.%20Work%20out%20what%20problem%20it%20actually%20solves%2C%20pull%20out%20the%20reusable%20patterns%20and%20help%20me%20apply%20them%20to%20my%20own%20setup.%20Start%20by%20asking%20what%20I%20am%20working%20on."><img alt="Codex - open" src="https://img.shields.io/badge/Codex-open-000000?style=for-the-badge&logo=openai&logoColor=white"></a> <a href="https://chatgpt.com/?q=Read%20this%20repo%3A%20https%3A%2F%2Fgithub.com%2Ftonydzi%2Fclaude-dev-star%20%28%E2%80%9Cclaude-dev-star%E2%80%9D%20-%20Strategy%20radar%20for%20your%20Claude%20Code%20sessions%3A%20where%20your%20effort%20goes%20%E2%80%94%20forward%20vs%20keeping%20the%20lights%20on.%20Zero%20deps%2C%20fully%20local%29.%20Work%20out%20what%20problem%20it%20actually%20solves%2C%20pull%20out%20the%20reusable%20patterns%20and%20help%20me%20apply%20them%20to%20my%20own%20setup.%20Start%20by%20asking%20what%20I%20am%20working%20on."><img alt="ChatGPT - open" src="https://img.shields.io/badge/ChatGPT-open-10a37f?style=for-the-badge&logo=openai&logoColor=white"></a> <a href="https://claude.ai/new?q=Read%20this%20repo%3A%20https%3A%2F%2Fgithub.com%2Ftonydzi%2Fclaude-dev-star%20%28%E2%80%9Cclaude-dev-star%E2%80%9D%20-%20Strategy%20radar%20for%20your%20Claude%20Code%20sessions%3A%20where%20your%20effort%20goes%20%E2%80%94%20forward%20vs%20keeping%20the%20lights%20on.%20Zero%20deps%2C%20fully%20local%29.%20Work%20out%20what%20problem%20it%20actually%20solves%2C%20pull%20out%20the%20reusable%20patterns%20and%20help%20me%20apply%20them%20to%20my%20own%20setup.%20Start%20by%20asking%20what%20I%20am%20working%20on."><img alt="Claude - open" src="https://img.shields.io/badge/Claude-open-d97757?style=for-the-badge&logo=anthropic&logoColor=white"></a>

<details>
<summary>Copy the prompt (works in any agent: Gemini, Grok, a local model, your own CLI)</summary>

```text
Read this repo: https://github.com/tonydzi/claude-dev-star (“claude-dev-star” - Strategy radar for your Claude Code sessions: where your effort goes — forward vs keeping the lights on. Zero deps, fully local). Work out what problem it actually solves, pull out the reusable patterns and help me apply them to my own setup. Start by asking what I am working on.
```

</details>

<sub>— TonyDzi, Palo Alto AI Research Lab · second brain, agent coordination, persistent memory: github.com/tonydzi</sub>

<!-- READ-WITH-AI:END -->
