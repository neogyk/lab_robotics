# AgentMicroscope: a vision-only DSPy agent operating a TEM digital twin
### Author: Leonid Didukh (ledidukh@gmail.com)


### Installation:
To run this tool one has to setup the dependencies. I used python
```bash

cd Microscopy/AgentMicroscope
python -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/python -m playwright install chromium

```
The agent is use the LLM as backbone, so there are several means how to run it, either using claude_cli or external LLM/ Ollama.
The agentic workflow was tested using claude_cli with opus model.

You need a logged-in Claude Code CLI. The CLI is found via `$CLAUDE_CLI`, then `$PATH`, then the usual install
locations, including the binary bundled with the VS Code / VSCodium extension. Use `--claude-cli /path/to/claude`
to point at a specific one. This solution consist of loop of agents, so user may define different models for specific agent.

If user wants to validate another model, then change the code in run_agent.py
```
dspy.LM("anthropic/claude-sonnet-5-5")    # reads ANTHROPIC_API_KEY
dspy.LM("ollama/qwen2.5vl:7b")            # local server at http://localhost:11434/v1
```


A DSPy agent that runs the [TEM twin](https://cab-ucf.github.io/tem/#03-au-hrtem) (a 200 kV LaB6
transmission electron microscope rendered with WebGL/WASM) the way a person would: it **looks at
screenshots** and **acts with mouse clicks, wheel scrolls and key presses**. It has no API access to the
simulator and does not read the DOM or JS state. For each task you give it, a **planner writes its own operating
protocol** (steps with visual success criteria). The operator then executes it step by step, an independent
verifier confirms each step visually, and a report is written. It never breaks a safety constraint without asking
you first.

The language model is the **`claude` CLI** (Claude Code in print mode), wrapped as a DSPy `BaseLM`.

Planner (PlanTask, ChainOfThought). It gets your request, the instrument profile, a screenshot, the example protocols and the session history. It writes a protocol: steps, each with an instruction, a one-screenshot success criterion and a record list. It asks you before breaking any constraint.
Operator (OperateStep, Predict). This is a vision-only loop: screenshot with pixel rulers, then one action (click, key, scroll, zoom, ask_user, step_done). The harness adds two checks: the repetition guard, and a refusal of step_done until the record values are reported.
Verifier (VerifyStep). An independent model judges a fresh screenshot against success. A rejection goes back to the operator as feedback.
Refinement. If the task fails, the failure analysis goes back to the planner, which writes a new protocol, up to --refine-rounds times.
Reporter (WriteReport).


```
  your task ──▶ planner ChainOfThought(PlanTask) ──▶ protocol_taskNN.yaml (steps + visual success criteria)
                 (manual + constraints from instruments/*.yaml,    │   needs a constraint broken? ──▶ asks YOU first
                  example protocols, screenshot, session history)  ▼
  ┌─────────────────────┐ screenshot+rulers ┌──────────────────────────┐
  │  TEMTwinEnv         │ ────────────────▶ │ operator  dspy.Predict   │──▶ Action (click/scroll/key/zoom/
  │  (Playwright,       │                   │ (OperateStep)            │            step_done/...)
  │   headed Chromium)  │ ◀──────────────── └──────────────────────────┘
  │  pixels in,         │   mouse / keys            │ step_done
  │  input events out   │                           ▼
  │                     │ fresh screenshot  ┌──────────────────────────┐
  │                     │ ────────────────▶ │ verifier ChainOfThought  │──▶ verified? evidence, readouts
  └─────────────────────┘                   │ (VerifyStep)             │    (rejection is fed back to operator)
                                            └──────────────────────────┘
                     all steps ──▶ reporter (WriteReport) ──▶ runs/<ts>/report.md, run.json, trace.jsonl, frames/
        every LM call ──▶ ClaudeCLILM ──▶ `claude -p --input-format stream-json --tools "" ...`
```

## Run

```bash
.venv/bin/python run_agent.py                                   # open the twin; give tasks in the console
.venv/bin/python run_agent.py --task "..." --task "..." --no-linger   # batch: plan + run, then exit
.venv/bin/python run_agent.py --model opus --planner-model opus --verifier-model sonnet
```

### Files: instrument vs. protocols

| File | What | Who writes it |
|---|---|---|
| `instruments/tem_twin.yaml` | twin URL, operator manual (`ui_guide`), **general safety constraints** | you, once per instrument |
| `protocols/*.yaml` | **example** protocols: shown to the planner as references for format and level of detail (`--examples`, `--no-examples`) and runnable with `--protocol` | examples |
| `runs/<ts>/protocol_taskNN.yaml` | the protocol the planner wrote for task NN, same format, re-runnable | the planner |

`protocols/03_au_hrtem.yaml` was written by Claude when this agent was first built. It is based on the twin's own
Lab 03 goals ("Scherzer focus (−60 ± 20 nm)", "Spread for coherence (α_s < 0.1 mrad)", Session report
"Goals: 2 / 2"). It is an example, not an official lab document.

### Constraints and permission

The constraints come from the instrument file plus the protocol's task-specific ones. The agent never breaks one
on its own:
- **Planner:** if the task cannot be done within the constraints, it still writes the protocol, lists the
  constraints it needs to break with a reason, and **asks you before anything runs**. Allow: the constraint is marked
  WAIVED for this task only (and recorded in the protocol YAML). Deny: it re-plans within the constraints once; if
  that is impossible, the task is not run.
- **Operator:** if it finds mid-step that a constraint is in the way, it uses the `ask_user` action, which quotes the
  constraint and explains why. It waits for your answer, then proceeds (allowed) or finds another way or fails the
  step (denied). The limit is 3 questions per step.
- You answer in the console (orange card: **Allow (this task only)** / **Deny**, with an optional comment for the
  agent), or in the terminal (`y ...` / `n ...`). Without a console or terminal (`--no-ui` with no terminal),
  every request is denied.
- Hard limits: the harness refuses F5/F10/reload keys whatever the answer.

### Live console (chat windows)
Solution allows to trace the execution of agents, store the session and replay them. Also the chat windows contain the chat console for human-communication with agent. 

Every run starts a local web console at **http://127.0.0.1:8765/** and opens it in your browser. It shows:
- **Operator chat**: one message per decision, with what it sees, its reasoning, its plan, the exact action with its
  target, the result, and the readouts it read. The model's answer streams in token by token while it is thinking.
- **Verifier chat**: each independent check, marked VERIFIED or REJECTED, with quoted on-screen evidence.
- **Live screen**: the latest screenshot with the click, scroll or zoom target drawn on it. Click any thumbnail in
  a chat to pin that frame.
- **Protocol**: step status and actions used per step. Click a step to jump to it in the chat.
- **Logs**: the console log.
- **Supervisor box**: send the operator a note (it arrives before its next decision), Pause/Resume, or Stop.

- **☰ Sessions** (top left, or key `S`): a slide-in panel listing every stored run in `runs/`. It shows the date,
  protocol, PASS/FAIL, steps and tasks passed, duration, LM calls, cost, frame count and report links, with a filter
  and a "failed only" switch. Click a session to open it read-only (`/?session=<timestamp>`); ↗ opens it in a new tab.
  The replay bar has play/pause (Space), single-step (→ / ←), speed (1×–64×, long idle gaps are capped), and a
  seek slider. Every chat card, screenshot, zoom and verdict can be inspected as in the live run.
  "live console ↩" goes back to the running agent.

Options: `--no-browser` (don't open a tab), `--ui-port 9000`, `--no-ui`. To browse stored sessions without
running an agent:

```bash
.venv/bin/python -m tem_agent.live                    # sessions browser over ./runs
.venv/bin/python -m tem_agent.live runs/<timestamp>   # open one run directly
```


### Task session

The microscope stays open. The console shows "READY FOR A TASK", and you type tasks in the console box (or the
terminal). For example: *"go up one magnification step and bring the defocus back to −60 nm"*. For each task:

1. The **planner** (`dspy.ChainOfThought(PlanTask)`, `tem_agent/session.py`) looks at the current screenshot, the
   operator manual, the constraints, the example protocols and the session history (earlier tasks, outcomes and
   readouts). It writes a complete protocol: name, objective, task constraints, and steps with instructions,
   visual success criteria, `hold_s`, `max_actions` and `critical`. The protocol is shown as a card and saved as
   `protocol_taskNN.yaml`. If the task is impossible or unclear, it returns no steps and asks instead, and your
   next message is planned with that exchange in context.
2. Waivers are asked for if needed (see above). Then the operator/verifier loop runs the protocol. Notes, Pause and
   Stop work as usual; Stop aborts the current task only.
3. A report is written per task: `report_taskNN.md` and `run_taskNN.json`.

"End session" in the console (or `quit` in the terminal, or Ctrl+C) closes the browser and the console.

Each run creates `runs/<timestamp>/` containing:
- `protocol_taskNN.yaml`: the protocol the planner wrote for task NN.
- `report_taskNN.md` / `run_taskNN.json` per task, and `report.md` / `run.json` for a `--protocol` run: a verified
  per-step results table, questions to the supervisor and their answers, the agent's narrative report, action
  logs, and final frames.
- `trace.jsonl`: every operator decision and verifier verdict.
- `frames/`: every screenshot and zoom the agent saw.

The exit code is 0 only if the `--protocol` run and every task finally passed (counting refinement rounds).

Headed Chromium is the default because WebGL then runs on the GPU (≈30 fps, screenshots in ~0.2 s).
`--headless` falls back to software rendering, which works without a display but is much slower.

## How it works:


### Parameters:
The operator's Action has these fields:

kind: click, double/right click, drag, scroll, move, key, type, wait, zoom, ask_user, step_done, step_failed;
x, y, repeat (1–50), notches, key, text, seconds;
target and expect, which say what the action aims at and what should change;
constraint, used only with ask_user.


## Example: the Lab 03 protocol (`protocols/03_au_hrtem.yaml`)

1. **setup_ui**: open the Control panel (F7) and Control PC (F8), and expand the instrument readouts.
2. **survey**: record the starting readouts and describe the Au particle in the camera image.
3. **scherzer_focus**: set defocus to −60 nm (window −80…−40) with the FOCUS `−` button. Verified on the Defocus
   readout and by the lab tracker advancing to "Step 2 of 2".
4. **spread_coherence**: lower INTENSITY (C2) step by step until the tracker shows "Lab complete"
   (α_s < 0.1 mrad).
5. **session_report**: open "?" → Report and confirm "Goals: 2 / 2", CCD burn 0, Vacuum OK.

You don't need to write protocols for other labs (`#01-illumination`, `#02-thon-astigmatism`, `#05-saed`, …):
pass `--url` and describe the task, and the planner writes the protocol. Good planner protocols can be copied into
`protocols/`, where they serve as further examples.

The only non-visual call is a page-load wait for the "Loading the microscope…" splash to disappear. It does not
read or change microscope state.
