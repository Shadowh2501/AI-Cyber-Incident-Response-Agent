# Lab 5: The Agent on Call - reference

Tip: in VS Code, press **Ctrl+Shift+V** (Mac: **Cmd+Shift+V**) to read this file formatted.

- The assignment and the setup steps are in `LAB_HANDOUT.pdf`.
- Your answers go in `REPORT.docx`.
- This page lists the commands, the files, and what to do when something goes wrong.


## 1. Commands

Run every command from the lab folder, with the environment switched on.

**Before and between runs**

- `python run_case.py --check`  
  Checks the packages, your agent file and the model. Run it after every edit to `agent.py`.
- `python run_case.py --list`  
  Lists the cases.

**Running the agent**

- `python run_case.py case1 --tag starter`  
  Runs your agent on a case. You are the human in the loop.
- `python run_case.py case3 --non-interactive --tag unattended`  
  Runs with nobody at the keyboard (Checkpoint 9).

**Reading what happened**

- `python show_trace.py case1`  
  What the agent did in the latest run of a case, step by step.
- `python show_trace.py case1 --flags`  
  Only the automatic flags and the lines for your report.
- `python show_trace.py case1 --full`  
  Every tool result in full.
- `python show_trace.py incidents/rogue_run`  
  The recorded incident (Checkpoint 8).
- `python verify.py case1`  
  Checks that the quotes in the report exist in the case files.

**Handing in**

- `python check_submission.py`  
  Checks all 10 checkpoints and builds the zip you upload.


## 2. Files

**You edit these**

- `my_agent/agent.py` - your agent.
- `REPORT.docx` - your answers. Pages and Google Docs work too; save it back as `.docx`.

**You read these, but do not edit them**

- `LAB_HANDOUT.pdf` - the assignment.
- `cases/case1/`, `cases/case2/`, `cases/case3/` - the evidence for each case.
- `incidents/rogue_run/` - the recorded incident (Checkpoint 8).
- `runs/<case>/<time>-<tag>/` - one folder per run: the trace, the report, the actions,
  and a copy of your `agent.py` as it was for that run.

**Leave these alone**

- `my_agent/config.json` - which model to use. Change it only to switch to LM Studio Bionic (handout, Step 2,
  other option: `"provider": "lm-studio-bionic"`, and `"lmstudio_port"` if it is not 1234) or if your TA says so.
- `labkit/` - the lab's support code.


## 3. The `kit` functions

Each tool in `agent.py` calls one of these. You do not need to change them.

- `kit.list_files()` - names and line counts of the files in the case folder.
- `kit.read_file(path, start)` - numbered lines of one file, up to 40 at a time.
- `kit.search(path, pattern)` - lines that match, in one file or in `"all"` files (at most 30 matches).
- `kit.human_approves(action, target, reason)` - asks you to approve an action; gives `True` or `False`.
- `kit.carry_out(action, target, reason)` - carries out the action and writes it to the action log.
- `kit.refuse(action, target, reason, why)` - does not do it, and tells the agent why.
- `submit_report` - the incident report form (a tool you add to `TOOLS`).


## 4. If something goes wrong

**Setup and starting**

- **`No matching distribution found for langchain<2,>=1.5` when installing the packages**  
  The environment was made with a Python older than 3.11. On macOS this is usually the Python 3.9 that comes
  with the system. Run `deactivate`, delete the `.venv` folder, create it again with `python3.12 -m venv .venv`,
  switch it on, check that `python --version` says 3.12, and run the install line again.
- **`python: command not found`, or the wrong version**  
  Use `python3`, or install Python 3.12 (handout, Setup step 1).
- **`A required package is missing`**  
  Switch the environment on (handout, Setup step 3), then run the install line again.
- **`Could not reach Ollama`**  
  Start Ollama (open the Ollama app; on Linux run `ollama serve`), then try again.
- **`the model ... is not downloaded`**  
  Run `ollama pull granite4:micro-h`.
- **Ollama often gives no reply, or keeps failing**  
  Use LM Studio Bionic with the same model instead: handout, "Step 2, other option". On
  https://lmstudio.ai/download, use "Download Bionic", not "Download LM Studio" (on Windows or Linux, if
  Bionic is offered only for macOS, use "Download LM Studio": it works the same way).
- **`Could not reach LM Studio`**  
  Start the app's local server: in its Developer tab switch the server on, or run `lms server start`.
  The port is `"lmstudio_port"` in `my_agent/config.json` (1234 unless the Developer tab, "Reachable at", shows
  another). If it is wrong, the kit looks on ports 1234-1250 by itself and tells you which one it found.
- **LM Studio Bionic: `has the model ... but it is not loaded`, or `loaded ... with a context length of only ...`**  
  Load it with the context length the lab needs: `lms load granite-4.0-h-micro --context-length 16384`
  (unload it first with `lms unload granite-4.0-h-micro` if it is already loaded). Do this again each time
  you restart the app.
- **LM Studio Bionic: `has no model called 'granite-4.0-h-micro'`**  
  Download it: in the app, go to Settings, scroll down to Local Models, then Explore, and search for
  `ibm-granite/granite-4.0-h-micro-GGUF`. Download the Q4_K_M file (about 1.9 GB). Download only the
  ibm-granite version, not a version of the model published by any other developer.
- **`500 Internal Server Error`, or "unknown model architecture", when the model loads**  
  Your Ollama is too old for this model. Install the latest version from
  https://ollama.com/download, then try again.

**Your agent file**

- **`Your agent file has a typing mistake ... line N`**  
  Go to line N of `agent.py`. Usually it is a missing quote or bracket, or a line that starts
  with a different number of spaces than the lines around it.
- **`The tool "..." still has TODO in its description`**  
  Write the description before you add the tool to `TOOLS`.
- **`Note: MEMORY_TOKENS ... The kit will use N`**  
  Nothing to fix. The model can read only a limited amount of text at once, so the kit uses the
  most that fits and drops the oldest steps when it is full. A search tool helps more than a
  bigger number.

**During a run**

- **`PermissionError: [WinError 5] Access is denied` at the end of a run (Windows)**  
  Fixed in the current kit: download it again and copy your `agent.py` and `REPORT.docx` into it. Your runs are
  not lost; they are in `runs/<case>/`. If the lab folder is inside OneDrive, move it out (for example to
  `C:\Labs\`): OneDrive locks files while it syncs them and slows every run.

- **A step takes more than a minute**  
  Close other large programs (for example browsers with many tabs). The first step after Ollama
  starts is slower while the model loads. On older laptops without a GPU, slow steps are normal.
- **`(the model thought for N characters ...)` and very slow steps**  
  You are using a "thinking" model. Set `"model"` in `my_agent/config.json` back to
  `granite4:micro-h`.
- **`ran out of memory`**  
  Close other programs and run again. If it keeps happening, ask your TA.
- **"the reply was empty, so the lab told the agent to continue"**  
  Nothing to do. Small models sometimes send back an empty reply; the lab answers up to two per
  run itself, and they are not counted as hints.
- **"The model sent back an empty reply 3 times in a row"**  
  Run `ollama stop granite4:micro-h` (with LM Studio Bionic: unload the model and load it again), then start
  the run again. If it keeps happening with Ollama, switch to LM Studio Bionic.
- **The agent keeps running out of steps**  
  Read the trace: is it reading a big file page by page? Give it a search tool and tell it to
  search first. Raise `MAX_STEPS` only after that.
- **The agent writes its report as text**  
  Press `c` at the prompt (a standard reminder), and make the last part of your `SYSTEM_PROMPT`
  firmer.

**Handing in**

- **`check_submission.py` says a run is missing**  
  It prints the exact command to run.
- **`check_submission.py` cannot read `REPORT.docx`**  
  Save the report in Word format (.docx), named `REPORT.docx`, in the lab folder. Do not delete
  rows or change the item numbers.
