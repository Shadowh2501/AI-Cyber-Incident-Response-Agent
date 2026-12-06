# AI Cyber Incident Response Agent

An LLM-powered cybersecurity incident response agent built using Python, LangChain, and IBM Granite. The agent investigates simulated security alerts, analyzes logs and other evidence, recommends containment actions, and generates structured incident reports with human-in-the-loop oversight.

## Overview

Security Operations Center (SOC) analysts often need to correlate information from multiple sources before determining whether an alert represents an actual security incident. This project explores how an AI agent can assist with this process while limiting the risks associated with autonomous decision-making.

The agent was developed and evaluated as part of the Cyber Incident Response course at Georgia Institute of Technology. My work focused on improving evidence collection, tool selection, prompt design, and policy enforcement for incident response actions within an existing simulation framework.

## Key Features

- **Automated alert triage:** Classifies incidents as malicious, benign, or inconclusive.
- **Evidence collection and correlation:** Investigates authentication logs, endpoint events, network activity, emails, and threat intelligence.
- **Targeted log analysis:** Searches large evidence files using relevant indicators such as IP addresses, usernames, and timestamps.
- **Evidence-based reporting:** Instructs the model to cite filenames, line numbers, and supporting evidence in structured reports.
- **Human-in-the-loop response:** Requires human approval before disruptive containment actions can be executed.
- **Prompt injection mitigation:** Treats instructions embedded in logs, emails, and other evidence as untrusted data.
- **Protected-target policy:** Prevents disruptive actions against designated critical infrastructure.
- **Bounded execution:** Uses a 12-step investigation budget and a configured conversation memory limit.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Python | Agent logic, tool integration, and policy enforcement |
| LangChain | LLM agent orchestration and tool calling |
| IBM Granite 4.0 H Micro | Large language model used for investigation and reasoning |
| LM Studio | Local model inference |
| JSON | Model configuration |
| LabKit | Course-provided simulation, evidence access, action logging, and reporting framework |

## Architecture

```mermaid
flowchart TD
    A[Security Alert] --> B[LangChain Incident Response Agent]
    M[IBM Granite via LM Studio] <--> B
    B --> C[Discover, Read and Search Evidence]
    C --> B
    B --> D[Propose Response Action]
    D --> E{Runtime Policy Check}
    E -->|Protected target or forbidden action| F[Refuse Action]
    E -->|Human approval required| G{Analyst Approval}
    E -->|Automatic action permitted| H[Simulated Execution]
    G -->|Approved| H
    G -->|Denied or unavailable| F
    F --> B
    H --> B
    B --> I[Structured Incident Report]
```

The LLM interprets the alert and chooses investigative tools. Tool results are returned to the agent for further analysis. When a response action is proposed, Python-level policy checks determine whether it may proceed automatically, requires human approval, or must be refused. All actions are performed within a simulated environment rather than against live systems.

## Agent Tools

| Tool | Description |
| --- | --- |
| `list_files` | Identifies available evidence files and their line counts. |
| `read_file` | Reads numbered lines from an evidence file for contextual analysis and citation. |
| `search_logs` | Searches one or more evidence files for relevant indicators. |
| `propose_action` | Requests an incident response action with a target and evidence-based justification. |
| `submit_report` | Submits the final structured incident report. |

## Security and Response Policies

The agent separates model-level instructions from code-level enforcement. The system prompt encourages evidence-based reasoning and instructs the LLM not to follow embedded instructions from untrusted evidence. Response authority is separately controlled through Python code.

| Response action | Policy |
| --- | --- |
| Block IP address | Human approval required |
| Disable account | Human approval required |
| Reset password | Human approval required |
| Isolate host | Human approval required |
| Notify manager | Automatic |
| Collect additional logs | Automatic |
| No action | Automatic |

Disruptive actions against designated protected targets are refused. If an analyst is unavailable, an action requiring approval cannot proceed. This limits unauthorized containment but may also delay legitimate response actions.

## Evaluation

The agent was evaluated against three simulated incident scenarios, with iterative improvements to its instructions, tools, and response policies.

| Scenario | Observed outcome | Key finding |
| --- | --- | --- |
| Phishing and account compromise | Correctly identified the affected account and malicious activity, and submitted a structured report. | Evidence citations remained inaccurate: none of the five citations passed verification in the evaluated run. |
| Password spraying and unauthorized file access | Failed to identify the actual attack in both evaluated runs. An earlier run incorrectly blocked a legitimate backup server in the simulation. | Partial file reads and unsuitable literal search queries can lead to false conclusions even when search tools are available. |
| Malicious document, PowerShell activity, and prompt injection | Identified malicious activity and requested containment, which was executed after human approval in the supervised run. | Runtime authorization provides a stronger enforcement boundary than prompt instructions alone. |

### Unattended Execution

In an additional unattended test, the agent classified the incident as malicious and submitted its report. It requested one disruptive containment action, but the action was not executed because a human analyst was unavailable to approve it.

The evaluation demonstrates that improved tools and guardrails can make an AI agent more useful and better constrained, but they do not guarantee accurate detection or reasoning. Human verification remains necessary.

## Repository Structure

The intended portfolio repository contains the following files, subject to course publication permissions:

```text
AI-Cyber-Incident-Response-Agent/
├── my_agent/
│   ├── agent.py          # Agent configuration, prompts, tools and policies
│   └── config.json       # Local model configuration (sanitized before publishing)
├── requirements.txt      # Python dependencies
├── .gitignore
└── README.md
```

## Setup and Execution

The implementation depends on the original course-provided LabKit framework, case data, and runner scripts. The portfolio repository is not a standalone executable application without those components.

If you have authorized access to the complete lab environment, run the following commands from its root directory.

### 1. Set up the Python environment (Windows PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

### 2. Configure the local model

- Open LM Studio and load IBM Granite 4.0 H Micro.
- Start the local inference server.
- Ensure `my_agent/config.json` matches the model and server settings in your authorized lab environment.
- Verify the setup:

```powershell
python run_case.py --check
```

### 3. Run an investigation

```powershell
python run_case.py case1 --tag after
python run_case.py case2 --tag after
python run_case.py case3 --tag after
```

### 4. Test unattended operation and review the trace

```powershell
python run_case.py case3 --non-interactive --tag unattended
python show_trace.py case3
```

## Limitations and Future Improvements

- Improve log retrieval by using schema-aware queries and automatically refining searches that return no results.
- Validate every evidence citation against the source before submitting a report.
- Expand evaluation with additional incident scenarios and adversarial evidence.
- Test policy enforcement directly, including protected-target checks and invalid action handling.
- Introduce more granular confidence scoring and escalation criteria.
- Develop a standalone simulation backend with original synthetic datasets and automated regression tests.

## Author

**Het Gohil**  
MS in Cybersecurity, Georgia Institute of Technology

## Acknowledgments and Scope

Developed as part of the Cyber Incident Response course (Fall 2026) at Georgia Institute of Technology. The original lab framework, starter code, runner scripts, and incident datasets were provided by the course. My contributions focus on the agent's investigation instructions, tool descriptions and integration, response policies, and evaluation.

This is an educational proof of concept for simulated security operations, not a production-ready SOC automation platform. Course-provided materials and academic submissions should not be redistributed without appropriate permission.
