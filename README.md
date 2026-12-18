# aStack-deep-research

<img width="2688" height="1512" alt="deep-research" src="https://github.com/user-attachments/assets/8771cdd7-619b-45ad-a39b-518ddcd677d4" />


A [Claude Code](https://claude.com/claude-code) skill for deep, multi-source web research that ends in a cited markdown report.

When you ask an LLM to do research or even deep research, it looks only where you would have looked at but faster.
This repo makes Claude do extensive research and come back with actual results backed by citations.

A **Sonnet** lead scopes the question and writes the report. **Haiku** sub-researchers do the searching and reading, in parallel waves. You choose how deep it goes.

Can be used on other harnesses and different models as well.

If you want the skill to work on Codex for example,
ask Codex to clone the repo and swap models

Sonnet -> Terra

Haiku -> Luna

For models like DSV4.1 Flash and GLM 5.3 Flash ask your harness to make the lead and sub-researchers use the same model.

## How it works

```mermaid
flowchart TD
    A["/deep-research topic"] --> B["Sonnet lead: split into sub-questions"]
    B --> C["Wave of Haiku researchers, in parallel"]
    C --> D{"Gaps, contradictions or new leads?"}
    D -- "yes, and under the wave cap" --> C
    D -- "no, or cap reached" --> E["Cited report in research/"]
```

- Each researcher searches from several angles, including a critical one, and opens the pages it cites.
- After each wave the lead looks for thin answers, contradictions, single-source claims and new leads, and sends the next wave at those.
- Claims that rest on one source are marked as such, and disagreements between sources are reported, not settled quietly.
- If a report on the topic already exists, the run updates it.

These are instructions to the models, not guarantees. Check the sources before you rely on a claim.

## Requirements

- Claude Code with access to Sonnet and Haiku, and with web search and web fetch available.
- Subagents that can start their own subagents (the lead starts the researchers).
- Optional: the `scrapling` CLI or an `agent-reach` skill, used for blocked pages if you already have them.

## Install

macOS, Linux or Git Bash:

```bash
git clone https://github.com/Anasou7/deep-research.git
cd deep-research
mkdir -p ~/.claude/skills ~/.claude/agents
cp -r skills/deep-research ~/.claude/skills/
cp agents/deep-research-*.md ~/.claude/agents/
```

Windows PowerShell:

```powershell
git clone https://github.com/Anasou7/deep-research.git
cd deep-research
New-Item -ItemType Directory -Force "$HOME\.claude\skills", "$HOME\.claude\agents" | Out-Null
Copy-Item -Recurse -Force skills\deep-research "$HOME\.claude\skills\"
Copy-Item -Force agents\deep-research-*.md "$HOME\.claude\agents\"
```

Then start a new Claude Code session.

## Use

```
/deep-research <topic or question>
/deep-research --depth deep <topic>
/deep-research --waves 6 --agents 12 <topic>
```

Type the slash command to be sure you get this skill and not a built-in one with a similar name.

## Depth

| Setting | Waves | Haiku researchers per wave |
|---|---|---|
| `--depth quick` | 1 | 6 |
| `--depth standard` (default) | 3 | 8 |
| `--depth deep` | 5 | 10 |
| `--depth max` | 8 | 16 |
| `--waves N` / `--agents N` | 1-10 | 1-16 |

`--waves` and `--agents` override a preset. Both are caps, not quotas:

- Up to 3 waves, the run stops when a wave adds nothing material.
- From 4 waves, a dry wave first triggers one wider wave (adjacent questions, the strongest opposing view, recent changes, primary data). The run stops if that is dry too.

Cost grows with depth: `max` can start up to 128 researchers.

## Output

The report is saved to `research/<Topic>.md` in the folder your session is open in: a short answer, findings with numbered citations, disagreements, open questions, how the run went and the source list.

## Files

| File | Role |
|---|---|
| `skills/deep-research/SKILL.md` | The method and depth settings |
| `agents/deep-research-lead.md` | The Sonnet lead |
| `agents/deep-research-wave.md` | The Haiku researcher |

The `sonnet` and `haiku` aliases in the agent files follow the newest version your provider maps them to. Change the `model:` line to pin one.
