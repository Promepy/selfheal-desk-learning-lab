# SelfHeal Desk — Study + Mini Project Plan

## Purpose

This document is a beginner-first learning roadmap for building **SelfHeal Desk**, a real enterprise-style ITSM automation lab.

The goal is **not** to rush into the final project.

The goal is:

> Learn every important foundation first, build small proof-of-understanding mini projects, and only then start the final SelfHeal Desk build.

SelfHeal Desk final target:

```txt
Cloud VM / monitored service
↓
Failure happens
↓
Monitoring detects it
↓
ServiceNow receives an incident
↓
Automation engine classifies the ticket
↓
Safe runbook executes remediation
↓
Service health is verified
↓
ServiceNow ticket is updated / resolved / escalated
↓
Dashboard proves SLA impact, automation status, logs, and audit trail
```

This plan assumes you are starting from zero.

---

# Public Learning System

You will learn this project in public.

That means every session should create visible proof:

```txt
GitHub commit
learning notes
mini project code or document
screenshots/logs
YouTube livestream link
LinkedIn update draft
X update draft
session reflection
```

The public repository is not just a code dump. It is your learning record, proof of consistency, and future interview asset.

Recommended repository name:

```txt
selfheal-desk-learning-lab
```

Recommended public GitHub description:

```txt
Public learning lab for building SelfHeal Desk: ServiceNow ITSM automation, cloud VM monitoring, Python/PowerShell runbooks, SLA analytics, and AI-assisted incident triage.
```

## Public Repository Structure

Use this structure from the beginning:

```txt
selfheal-desk-learning-lab/
  README.md
  ROADMAP.md
  PUBLIC_LEARNING_LOG.md
  SESSION_INDEX.md

  sessions/
    session-01-how-a-developer-workspace-works.md
    session-02-terminal-basics.md
    ...

  notes/
    python/
    linux/
    powershell/
    servicenow/
    fastapi/
    databases/
    monitoring/
    runbooks/
    cloud/
    frontend/
    ai-triage/
    security/

  labs/
    session-01-how-a-developer-workspace-works/
    session-02-terminal-basics/
    session-03-git-and-github-from-zero/
    ...

  mini-projects/
    priority-calculator/
    alert-log-parser/
    demo-api-service/
    servicenow-incident-client/
    monitoring-agent/
    yaml-runbook-engine/
    sla-dashboard/
    ai-triage-classifier/

  runbooks/
    examples/
    safe-command-registry/

  proof/
    screenshots/
    logs/
    terminal-output/
    servicenow-screenshots/
    architecture-diagrams/

  streams/
    youtube/
      session-01.md
      session-02.md

  social/
    linkedin/
      session-01.md
      session-02.md
    x/
      session-01.md
      session-02.md

  docs/
    architecture/
    security/
    troubleshooting/
    interview-notes/

  templates/
    session-note-template.md
    linkedin-post-template.md
    x-post-template.md
    youtube-description-template.md
    mini-project-readme-template.md

  .gitignore
```

## Root Files to Maintain

### `README.md`

This should explain the public learning challenge.

Recommended opening:

```md
# SelfHeal Desk Learning Lab

I am learning in public while preparing to build SelfHeal Desk, a real enterprise-style ITSM automation lab using ServiceNow, cloud VMs, monitoring agents, Python/PowerShell runbooks, SLA analytics, and AI-assisted triage.

This repository contains my study notes, mini projects, livestream links, screenshots, logs, and final build preparation.
```

### `ROADMAP.md`

This should contain the full study plan.

### `PUBLIC_LEARNING_LOG.md`

This is the running diary.

Example:

```md
| Session | Topic | YouTube | GitHub Commit | LinkedIn | X | Status |
|---|---|---|---|---|---|---|
| 01 | Developer Workspace | link | commit link | post link | post link | Done |
```

### `SESSION_INDEX.md`

This should link to every session note.

Example:

```md
# Session Index

- [Session 01 — How a Developer Workspace Works](sessions/session-01-how-a-developer-workspace-works.md)
- [Session 02 — Terminal Basics](sessions/session-02-terminal-basics.md)
```

---

# Public Session Workflow

For each learning session:

```txt
Before stream:
1. Create session note from template.
2. Write session goal.
3. Add planned mini project.
4. Start YouTube livestream.
5. Paste YouTube live link into the session note.

During stream:
1. Learn the topic.
2. Build the mini project.
3. Keep mistakes visible.
4. Write down errors and fixes.
5. Commit meaningful progress.

After stream:
1. Finish session notes.
2. Add screenshots/logs.
3. Update PUBLIC_LEARNING_LOG.md.
4. Update SESSION_INDEX.md if needed.
5. Push to GitHub.
6. Post LinkedIn update.
7. Post X update/thread.
8. Add post links back to the session note.
```

---

# Session Note Template

Create this file:

```txt
templates/session-note-template.md
```

Content:

```md
# Session XX — Topic Name

## Session Goal

## Why This Matters for SelfHeal Desk

## YouTube Livestream

- Live link:
- Final recording link:
- Date:
- Duration:

## Topics Learned

## Commands / Code Practiced

## Mini Project

## Files Created or Updated

## Screenshots / Proof

## Errors Faced

## How I Fixed Them

## Key Takeaways

## Interview Explanation

## LinkedIn Post

## X Post / Thread

## Next Session
```

---

# LinkedIn Post Template

Create:

```txt
templates/linkedin-post-template.md
```

Content:

```md
Today I completed Session XX of my public learning journey toward building SelfHeal Desk, a real ServiceNow + cloud VM + automation runbook lab.

Topic:
[topic]

What I learned:
- point 1
- point 2
- point 3

Mini project built:
[mini project]

Why it matters:
This connects to SelfHeal Desk because [explain connection].

GitHub:
[repo/session link]

YouTube:
[live/recording link]

#LearningInPublic #ServiceNow #Python #Automation #ITSM #DevOps #PowerShell
```

---

# X Post Template

Create:

```txt
templates/x-post-template.md
```

Content:

```md
Session XX done in my public learning journey for SelfHeal Desk.

Today I learned:
- [topic 1]
- [topic 2]
- [topic 3]

Mini project:
[mini project]

GitHub: [link]
YouTube: [link]

Building toward: ServiceNow + cloud VM + monitoring + runbook automation.
```

---

# YouTube Description Template

Create:

```txt
templates/youtube-description-template.md
```

Content:

```md
Session XX — [Topic]

I am learning in public while preparing to build SelfHeal Desk, a real enterprise-style ITSM automation lab.

In this session:
- [topic 1]
- [topic 2]
- [topic 3]

Mini project:
[mini project]

GitHub repo:
[link]

Session notes:
[link]

Goal:
Build strong fundamentals before building the final ServiceNow + cloud VM + automation runbook project.
```

---

# Public Safety Rules

Because you will stream and publish everything publicly, follow these rules strictly:

```txt
Never show real passwords.
Never show API tokens.
Never show ServiceNow credentials.
Never show cloud billing pages.
Never show SSH private keys.
Never commit .env files.
Never commit ServiceNow password or API credentials.
Never commit cloud access keys.
Never commit private VM keys.
Never paste secrets into terminal during livestream.
Never expose production systems.
Never run destructive commands on real machines.
Never use your personal email password for demos.
```

Use:

```txt
.env.example
fake credentials
demo-only accounts
demo-only ServiceNow PDI
demo-only cloud VM
lab-only scripts
safe test folders
```

Your `.gitignore` must include:

```gitignore
.env
*.pem
*.key
*.p12
*.sqlite3
*.db
__pycache__/
venv/
node_modules/
.DS_Store
```

For database files, commit only sample/demo data unless you are sure there is no sensitive information.

---

# Commit Style

Use clear session commits:

```txt
session 01: set up learning repository structure
session 02: add terminal basics notes and command practice
session 03: document git workflow and push first commits
```

For mini projects:

```txt
mini-project: add priority calculator
mini-project: add alert log parser
mini-project: add ServiceNow incident client
```

For fixes:

```txt
fix: handle invalid JSON in alert parser
fix: add missing validation for alert severity
```

---

# Public Proof Checklist for Every Session

Every session should produce at least these:

```txt
[ ] Session note updated
[ ] Mini project code or document added
[ ] Commands/code explained
[ ] Screenshots/logs saved where useful
[ ] Errors and fixes documented
[ ] README updated if the repo structure changed
[ ] PUBLIC_LEARNING_LOG.md updated
[ ] YouTube link added
[ ] LinkedIn draft/post added
[ ] X draft/post added
[ ] Git commit pushed
```

If a session is mostly theory, the mini project can be a diagram, workflow document, API contract, checklist, or explanation file.



---

# How to Use This Plan

For every session, follow this cycle:

```txt
1. Learn the topic
2. Build the mini project
3. Write notes in your own words
4. Commit the code to GitHub
5. Record what broke and how you fixed it
6. Explain the mini project out loud like an interview answer
```

Do not move to the next phase only because the code works.

Move only when you can answer:

```txt
What did I build?
Why is it needed?
How does it connect to SelfHeal Desk?
What can go wrong?
How would I debug it?
How would I explain it to an interviewer?
```

---

# Final Skill Map

By the end of this roadmap, you should understand:

```txt
Programming:
- Python fundamentals
- JavaScript basics
- PowerShell basics
- Bash scripting

Backend:
- HTTP
- REST APIs
- FastAPI
- validation
- background jobs
- queues
- databases

ITSM:
- incident management
- request management
- change basics
- priority
- impact
- urgency
- SLA
- assignment groups
- work notes
- escalation

ServiceNow:
- Personal Developer Instance
- incident table
- table records
- sys_id
- REST API
- work notes
- state changes
- assignment changes
- basic JavaScript scripting

Infrastructure:
- Linux VM
- Windows VM basics
- SSH
- system services
- disk checks
- service health checks
- logs

Automation:
- monitoring agent
- alert payloads
- runbook engine
- safe command execution
- retries
- escalation
- audit trail

Cloud:
- VM creation
- firewall rules
- SSH keys
- deployment
- secrets
- backup

Frontend:
- dashboard
- tickets page
- runbook timeline
- SLA analytics
- demo scenario launcher

AI:
- rule-based triage
- LLM-assisted classification
- confidence score
- similar incident summary
- guardrails
```

---

# Phase 0 — Computer, Tools, and Developer Habits

## Session 1 — How a Developer Workspace Works

### Learn

- What is a terminal?
- What is a command?
- What is a folder path?
- Difference between files and folders
- Absolute path vs relative path
- How projects are organized
- What is VS Code?
- What is a code repository?

### Mini Project: Personal Automation Lab Folder

Create a local folder structure:

```txt
selfheal-learning/
  notes/
  labs/
  scripts/
  screenshots/
  errors/
  README.md
```

Create a `README.md` explaining:

```txt
This repository contains my learning labs before building SelfHeal Desk.
```

### Output

- Folder created
- README written
- Screenshot of folder structure saved


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-01-how-a-developer-workspace-works.md
labs/session-01-how-a-developer-workspace-works/
proof/screenshots/session-01-how-a-developer-workspace-works/
proof/logs/session-01-how-a-developer-workspace-works/
streams/youtube/session-01.md
social/linkedin/session-01.md
social/x/session-01.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 01: how a developer workspace works
```


### SelfHeal Desk Connection

The final project will have many moving parts. You need clean project organization before you build anything complex.

---

## Session 2 — Terminal Basics

### Learn

- `pwd`
- `ls` / `dir`
- `cd`
- `mkdir`
- `touch`
- `cat`
- `echo`
- `cp`
- `mv`
- `rm`
- command history
- command errors

### Mini Project: Terminal Practice Notebook

Create files only using terminal commands:

```txt
notes/linux-commands.md
notes/windows-commands.md
notes/errors-i-faced.md
```

Write at least 10 commands with your own explanation.

### Output

- Command notes file
- At least 10 commands tested
- At least 3 command mistakes documented


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-02-terminal-basics.md
labs/session-02-terminal-basics/
proof/screenshots/session-02-terminal-basics/
proof/logs/session-02-terminal-basics/
streams/youtube/session-02.md
social/linkedin/session-02.md
social/x/session-02.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 02: terminal basics
```


### SelfHeal Desk Connection

Runbooks are basically controlled command execution. You must become comfortable with commands before automating them.

---

## Session 3 — Git and GitHub From Zero

### Learn

- What is version control?
- What is Git?
- What is GitHub?
- `git init`
- `git status`
- `git add`
- `git commit`
- `git log`
- `git diff`
- `.gitignore`
- pushing to GitHub

### Mini Project: Versioned Learning Repo

Initialize Git in your `selfheal-learning` folder.

Make commits like:

```txt
initial folder structure
add terminal command notes
add first learning roadmap
```

### Output

- GitHub repository created
- At least 3 commits
- README visible on GitHub


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-03-git-and-github-from-zero.md
labs/session-03-git-and-github-from-zero/
proof/screenshots/session-03-git-and-github-from-zero/
proof/logs/session-03-git-and-github-from-zero/
streams/youtube/session-03.md
social/linkedin/session-03.md
social/x/session-03.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 03: git and github from zero
```


### SelfHeal Desk Connection

Your final project must show professional engineering habits, not just code. Clean commits help you explain project evolution.

---

## Session 4 — Markdown Documentation

### Learn

- headings
- bullet points
- code blocks
- tables
- links
- checklists
- architecture diagrams using text
- README writing

### Mini Project: Lab Documentation Template

Create:

```txt
notes/lab-template.md
```

Template:

```md
# Lab Name

## Goal

## What I Learned

## Commands Used

## Code Written

## Errors Faced

## Fixes

## Interview Explanation

## Screenshots
```

### Output

- Reusable documentation template
- One completed example


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-04-markdown-documentation.md
labs/session-04-markdown-documentation/
proof/screenshots/session-04-markdown-documentation/
proof/logs/session-04-markdown-documentation/
streams/youtube/session-04.md
social/linkedin/session-04.md
social/x/session-04.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 04: markdown documentation
```


### SelfHeal Desk Connection

Your final project needs a strong README, architecture document, demo guide, runbook docs, and troubleshooting notes.

---

# Phase 1 — Python From Zero

## Session 5 — Python Setup and First Program

### Learn

- What is Python?
- Installing Python
- Running Python files
- `print`
- comments
- variables
- strings
- numbers
- booleans
- basic input/output

### Mini Project: Incident Message Printer

Create:

```txt
labs/python-basics/incident_message.py
```

It should print:

```txt
Incident: Demo service is down
Priority: P2
Assigned Group: Automation Lab
Status: New
```

### Output

- Python file
- Terminal screenshot showing output
- Notes explaining each line


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-05-python-setup-and-first-program.md
labs/session-05-python-setup-and-first-program/
proof/screenshots/session-05-python-setup-and-first-program/
proof/logs/session-05-python-setup-and-first-program/
streams/youtube/session-05.md
social/linkedin/session-05.md
social/x/session-05.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 05: python setup and first program
```


### SelfHeal Desk Connection

Every future automation script will start from simple Python programs.

---

## Session 6 — Conditions and Decisions

### Learn

- `if`
- `elif`
- `else`
- comparison operators
- logical operators
- basic decision trees

### Mini Project: Priority Calculator

Create a CLI tool that asks:

```txt
Is service down? yes/no
How many users affected?
Is production affected? yes/no
```

Then outputs:

```txt
Priority: P1 / P2 / P3 / P4
Reason: ...
```

### Output

- `priority_calculator.py`
- At least 5 test examples
- Notes explaining priority logic


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-06-conditions-and-decisions.md
labs/session-06-conditions-and-decisions/
proof/screenshots/session-06-conditions-and-decisions/
proof/logs/session-06-conditions-and-decisions/
streams/youtube/session-06.md
social/linkedin/session-06.md
social/x/session-06.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 06: conditions and decisions
```


### SelfHeal Desk Connection

Incident triage requires decision logic. Before AI triage, you must understand rule-based triage.

---

## Session 7 — Lists, Dictionaries, and Loops

### Learn

- lists
- dictionaries
- loops
- nested dictionaries
- iterating over records
- storing ticket-like data

### Mini Project: Ticket List Analyzer

Create a list of fake tickets:

```python
tickets = [
  {"number": "INC001", "priority": "P2", "state": "New"},
  {"number": "INC002", "priority": "P3", "state": "Resolved"}
]
```

Print:

```txt
Total tickets
Open tickets
Resolved tickets
P1/P2 tickets
```

### Output

- `ticket_list_analyzer.py`
- Terminal output
- Notes on list vs dictionary


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-07-lists-dictionaries-and-loops.md
labs/session-07-lists-dictionaries-and-loops/
proof/screenshots/session-07-lists-dictionaries-and-loops/
proof/logs/session-07-lists-dictionaries-and-loops/
streams/youtube/session-07.md
social/linkedin/session-07.md
social/x/session-07.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 07: lists, dictionaries, and loops
```


### SelfHeal Desk Connection

ServiceNow API responses will come as JSON objects and arrays. This prepares you to process them.

---

## Session 8 — Functions and Modules

### Learn

- why functions exist
- function parameters
- return values
- splitting code into files
- importing your own modules

### Mini Project: Reusable Incident Utility Module

Create:

```txt
incident_utils.py
main.py
```

Functions:

```python
calculate_priority(...)
format_work_note(...)
is_ticket_resolvable(...)
```

### Output

- Code split into reusable functions
- Example calls in `main.py`
- Notes explaining why reusable functions matter


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-08-functions-and-modules.md
labs/session-08-functions-and-modules/
proof/screenshots/session-08-functions-and-modules/
proof/logs/session-08-functions-and-modules/
streams/youtube/session-08.md
social/linkedin/session-08.md
social/x/session-08.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 08: functions and modules
```


### SelfHeal Desk Connection

The final automation engine should not be one giant file. It needs reusable modules.

---

## Session 9 — Files, JSON, and CSV

### Learn

- reading files
- writing files
- JSON format
- CSV format
- converting data between Python and JSON
- saving script output

### Mini Project: Alert Log Parser

Create a file:

```json
[
  {"host": "vm-01", "metric": "disk", "value": 92},
  {"host": "vm-02", "metric": "cpu", "value": 70}
]
```

Write a Python script that reads it and prints alerts above threshold.

### Output

- `alerts.json`
- `parse_alerts.py`
- generated `detected_alerts.json`


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-09-files-json-and-csv.md
labs/session-09-files-json-and-csv/
proof/screenshots/session-09-files-json-and-csv/
proof/logs/session-09-files-json-and-csv/
streams/youtube/session-09.md
social/linkedin/session-09.md
social/x/session-09.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 09: files, json, and csv
```


### SelfHeal Desk Connection

Monitoring agents and APIs exchange JSON. This is core to the final project.

---

## Session 10 — Error Handling and Logging

### Learn

- exceptions
- `try`
- `except`
- `finally`
- logging
- log levels
- why print is not enough

### Mini Project: Safe File Reader

Create a script that reads an alert file.

It should handle:

```txt
file missing
bad JSON
empty file
invalid fields
```

Write logs to:

```txt
logs/app.log
```

### Output

- working script
- log file
- examples of failed and successful runs


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-10-error-handling-and-logging.md
labs/session-10-error-handling-and-logging/
proof/screenshots/session-10-error-handling-and-logging/
proof/logs/session-10-error-handling-and-logging/
streams/youtube/session-10.md
social/linkedin/session-10.md
social/x/session-10.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 10: error handling and logging
```


### SelfHeal Desk Connection

Automation must fail safely. A failed runbook should not silently disappear.

---

## Session 11 — Python Virtual Environments and Dependencies

### Learn

- why dependencies exist
- `pip`
- virtual environment
- `requirements.txt`
- package installation
- reproducible setup

### Mini Project: Reproducible Python Lab

Create a fresh project with:

```txt
venv
requirements.txt
README setup steps
```

Install and use:

```txt
requests
python-dotenv
```

### Output

- `requirements.txt`
- setup instructions
- script using an installed package


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-11-python-virtual-environments-and-dependencies.md
labs/session-11-python-virtual-environments-and-dependencies/
proof/screenshots/session-11-python-virtual-environments-and-dependencies/
proof/logs/session-11-python-virtual-environments-and-dependencies/
streams/youtube/session-11.md
social/linkedin/session-11.md
social/x/session-11.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 11: python virtual environments and dependencies
```


### SelfHeal Desk Connection

The final project will use packages like FastAPI, requests, database drivers, and background job libraries.

---

## Session 12 — Object-Oriented Programming Basics

### Learn

- class
- object
- constructor
- attributes
- methods
- dataclass
- when not to use classes

### Mini Project: Incident and Runbook Objects

Create classes:

```python
Incident
Runbook
RunbookStep
AutomationResult
```

Print a formatted automation summary.

### Output

- `models.py`
- sample objects
- terminal output


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-12-object-oriented-programming-basics.md
labs/session-12-object-oriented-programming-basics/
proof/screenshots/session-12-object-oriented-programming-basics/
proof/logs/session-12-object-oriented-programming-basics/
streams/youtube/session-12.md
social/linkedin/session-12.md
social/x/session-12.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 12: object-oriented programming basics
```


### SelfHeal Desk Connection

The final project will need clear models for incidents, runbooks, agents, executions, and audit events.

---

## Session 13 — Testing With Pytest

### Learn

- why tests matter
- unit tests
- assertions
- test files
- happy path
- failure path
- edge cases

### Mini Project: Test the Priority Calculator

Write tests for:

```txt
P1 production outage
P2 many users affected
P3 minor issue
invalid input
```

### Output

- `test_priority.py`
- all tests passing
- screenshot of test output


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-13-testing-with-pytest.md
labs/session-13-testing-with-pytest/
proof/screenshots/session-13-testing-with-pytest/
proof/logs/session-13-testing-with-pytest/
streams/youtube/session-13.md
social/linkedin/session-13.md
social/x/session-13.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 13: testing with pytest
```


### SelfHeal Desk Connection

Automation that updates real tickets must be tested before it is trusted.

---

# Phase 2 — Linux, Windows, and Scripting

## Session 14 — Linux Basics

### Learn

- Linux folder structure
- users
- permissions
- processes
- services
- logs
- package manager basics
- common commands

Commands:

```bash
pwd
ls
cd
cat
grep
tail
df
free
top
ps
systemctl
journalctl
```

### Mini Project: Linux Health Check Script

Create a Bash script that prints:

```txt
hostname
disk usage
memory usage
running processes count
current logged-in user
```

### Output

- `linux_health_check.sh`
- terminal output
- explanation of each command


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-14-linux-basics.md
labs/session-14-linux-basics/
proof/screenshots/session-14-linux-basics/
proof/logs/session-14-linux-basics/
streams/youtube/session-14.md
social/linkedin/session-14.md
social/x/session-14.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 14: linux basics
```


### SelfHeal Desk Connection

Your monitoring agent will check Linux VM health.

---

## Session 15 — Bash Scripting

### Learn

- shell variables
- command substitution
- if conditions
- exit codes
- arguments
- writing safe scripts

### Mini Project: Disk Threshold Checker

Create a Bash script:

```bash
./check_disk.sh 80
```

It should:

```txt
read disk usage
compare with threshold
exit 0 if healthy
exit 2 if critical
print clear message
```

### Output

- script
- test runs
- notes explaining exit codes


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-15-bash-scripting.md
labs/session-15-bash-scripting/
proof/screenshots/session-15-bash-scripting/
proof/logs/session-15-bash-scripting/
streams/youtube/session-15.md
social/linkedin/session-15.md
social/x/session-15.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 15: bash scripting
```


### SelfHeal Desk Connection

Monitoring tools often depend on exit codes and threshold scripts.

---

## Session 16 — Linux Services and Systemd

### Learn

- what is a service?
- what is systemd?
- start/stop/restart service
- service status
- logs for a service
- ports
- health endpoints

### Mini Project: Demo Web Service

Create a tiny Python web service with a `/health` endpoint.

Run it as a Linux service.

Practice:

```bash
systemctl status demo-api
systemctl stop demo-api
systemctl start demo-api
systemctl restart demo-api
```

### Output

- demo API running
- service file
- notes explaining service lifecycle


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-16-linux-services-and-systemd.md
labs/session-16-linux-services-and-systemd/
proof/screenshots/session-16-linux-services-and-systemd/
proof/logs/session-16-linux-services-and-systemd/
streams/youtube/session-16.md
social/linkedin/session-16.md
social/x/session-16.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 16: linux services and systemd
```


### SelfHeal Desk Connection

The “service down auto-restart” SelfHeal Desk scenario depends on this.

---

## Session 17 — SSH and Remote Commands

### Learn

- what SSH is
- SSH keys
- username and host
- running remote commands
- copying files using SCP
- basic SSH security
- why not to expose passwords

### Mini Project: Remote Health Runner

From your local machine, connect to a VM and run:

```bash
df -h
systemctl status demo-api
curl http://localhost:8080/health
```

Then write a Python script that runs one safe remote command over SSH.

### Output

- SSH connection proof
- Python remote command script
- notes on key-based authentication


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-17-ssh-and-remote-commands.md
labs/session-17-ssh-and-remote-commands/
proof/screenshots/session-17-ssh-and-remote-commands/
proof/logs/session-17-ssh-and-remote-commands/
streams/youtube/session-17.md
social/linkedin/session-17.md
social/x/session-17.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 17: ssh and remote commands
```


### SelfHeal Desk Connection

Runbook workers need a secure way to execute approved commands on target VMs.

---

## Session 18 — PowerShell From Zero

### Learn

- what PowerShell is
- cmdlets
- objects vs text output
- variables
- pipes
- service commands
- execution policy basics

Commands:

```powershell
Get-Service
Restart-Service
Get-Process
Get-ChildItem
Get-EventLog
```

### Mini Project: Windows Service Checker

Create:

```powershell
check_service.ps1
```

It should check whether a Windows service is running.

Example:

```powershell
.\check_service.ps1 -ServiceName Spooler
```

### Output

- PowerShell script
- screenshots of service running/stopped
- notes explaining cmdlets


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-18-powershell-from-zero.md
labs/session-18-powershell-from-zero/
proof/screenshots/session-18-powershell-from-zero/
proof/logs/session-18-powershell-from-zero/
streams/youtube/session-18.md
social/linkedin/session-18.md
social/x/session-18.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 18: powershell from zero
```


### SelfHeal Desk Connection

The JD specifically mentions PowerShell. Later, this becomes the Windows remediation scenario.

---

## Session 19 — Windows Automation Basics

### Learn

- services
- Event Viewer
- Task Scheduler
- environment variables
- file paths
- admin vs non-admin shell
- basic troubleshooting

### Mini Project: Scheduled Heartbeat Script

Create a PowerShell script that writes:

```txt
timestamp
hostname
service status
disk free
```

to a log file every time it runs.

Run it manually first. Then schedule it.

### Output

- heartbeat script
- log file
- scheduled task screenshot


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-19-windows-automation-basics.md
labs/session-19-windows-automation-basics/
proof/screenshots/session-19-windows-automation-basics/
proof/logs/session-19-windows-automation-basics/
streams/youtube/session-19.md
social/linkedin/session-19.md
social/x/session-19.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 19: windows automation basics
```


### SelfHeal Desk Connection

This prepares you for Windows monitoring and desktop/service automation.

---

# Phase 3 — HTTP, REST APIs, and Integration Fundamentals

## Session 20 — Internet and HTTP Basics

### Learn

- client
- server
- request
- response
- URL
- method
- headers
- body
- status code
- JSON
- curl
- Postman/Insomnia

### Mini Project: Manual API Practice

Use a public test API or local test API.

Practice:

```txt
GET
POST
PUT/PATCH
DELETE
headers
JSON body
status codes
```

### Output

- API request notes
- screenshots
- explanation of common status codes


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-20-internet-and-http-basics.md
labs/session-20-internet-and-http-basics/
proof/screenshots/session-20-internet-and-http-basics/
proof/logs/session-20-internet-and-http-basics/
streams/youtube/session-20.md
social/linkedin/session-20.md
social/x/session-20.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 20: internet and http basics
```


### SelfHeal Desk Connection

ServiceNow, Graph API, and your backend communicate through HTTP APIs.

---

## Session 21 — REST API Design

### Learn

- resources
- endpoints
- REST naming
- request methods
- response formats
- pagination idea
- filtering idea
- error response format

### Mini Project: Design a Local Ticket API on Paper

Design endpoints:

```txt
GET /tickets
GET /tickets/{id}
POST /tickets
PATCH /tickets/{id}
POST /tickets/{id}/work-notes
POST /tickets/{id}/resolve
```

Do not code yet. Just write the API contract.

### Output

- `ticket-api-contract.md`
- sample request and response JSON
- error response examples


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-21-rest-api-design.md
labs/session-21-rest-api-design/
proof/screenshots/session-21-rest-api-design/
proof/logs/session-21-rest-api-design/
streams/youtube/session-21.md
social/linkedin/session-21.md
social/x/session-21.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 21: rest api design
```


### SelfHeal Desk Connection

Before coding the backend, you need to think like an API designer.

---

## Session 22 — API Authentication Basics

### Learn

- API keys
- basic auth
- bearer tokens
- OAuth concept
- environment variables
- secrets
- `.env`
- why credentials should not go to GitHub

### Mini Project: Secure Config Loader

Create a Python script that reads:

```txt
SERVICENOW_BASE_URL
SERVICENOW_USERNAME
SERVICENOW_PASSWORD
```

from `.env` and prints only:

```txt
Config loaded successfully
```

Never print the password.

### Output

- `.env.example`
- `.gitignore`
- secure config loader
- notes on secrets


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-22-api-authentication-basics.md
labs/session-22-api-authentication-basics/
proof/screenshots/session-22-api-authentication-basics/
proof/logs/session-22-api-authentication-basics/
streams/youtube/session-22.md
social/linkedin/session-22.md
social/x/session-22.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 22: api authentication basics
```


### SelfHeal Desk Connection

ServiceNow credentials, SSH keys, cloud secrets, and AI API keys must be handled safely.

---

## Session 23 — Webhooks and Alert Intake

### Learn

- what is a webhook?
- push vs pull
- alert payload
- idempotency
- duplicate alerts
- source system
- timestamp

### Mini Project: Alert Payload Design

Design this JSON:

```json
{
  "source": "vm-agent",
  "host": "linux-vm-01",
  "check": "demo-api-health",
  "status": "critical",
  "severity": "high",
  "message": "Demo API health check failed",
  "timestamp": "..."
}
```

Then write a Python script that validates required fields.

### Output

- alert payload JSON
- validation script
- invalid payload examples


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-23-webhooks-and-alert-intake.md
labs/session-23-webhooks-and-alert-intake/
proof/screenshots/session-23-webhooks-and-alert-intake/
proof/logs/session-23-webhooks-and-alert-intake/
streams/youtube/session-23.md
social/linkedin/session-23.md
social/x/session-23.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 23: webhooks and alert intake
```


### SelfHeal Desk Connection

Your monitoring agent will send alerts to the automation API.

---

## Session 24 — Retries, Timeouts, and Idempotency

### Learn

- timeout
- retry
- backoff
- duplicate request
- idempotency key
- safe retry vs unsafe retry
- why automation can create duplicate tickets

### Mini Project: Safe Incident Creator Simulation

Write a script that receives the same alert twice but creates only one incident record locally.

Use an idempotency key:

```txt
host + check + active status
```

### Output

- script
- test showing duplicate prevention
- explanation of idempotency


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-24-retries-timeouts-and-idempotency.md
labs/session-24-retries-timeouts-and-idempotency/
proof/screenshots/session-24-retries-timeouts-and-idempotency/
proof/logs/session-24-retries-timeouts-and-idempotency/
streams/youtube/session-24.md
social/linkedin/session-24.md
social/x/session-24.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 24: retries, timeouts, and idempotency
```


### SelfHeal Desk Connection

Without this, one failure can create 20 ServiceNow incidents.

---

# Phase 4 — Databases and Backend Development

## Session 25 — SQL Basics

### Learn

- table
- row
- column
- primary key
- foreign key idea
- insert
- select
- update
- delete
- where
- order by

### Mini Project: Local Incident Database

Create tables:

```sql
incidents
alerts
automation_runs
audit_logs
```

Insert sample data and query:

```txt
open incidents
resolved incidents
failed automations
audit events by incident
```

### Output

- SQL file
- database file
- query notes


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-25-sql-basics.md
labs/session-25-sql-basics/
proof/screenshots/session-25-sql-basics/
proof/logs/session-25-sql-basics/
streams/youtube/session-25.md
social/linkedin/session-25.md
social/x/session-25.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 25: sql basics
```


### SelfHeal Desk Connection

The final dashboard needs historical records and audit logs.

---

## Session 26 — Database Design for Automation

### Learn

- one-to-many relationship
- normalized data
- timestamps
- status fields
- audit log design
- immutable logs
- soft delete idea
- indexing basics

### Mini Project: Automation Lab Schema

Design a schema:

```txt
agents
monitored_services
alerts
incidents
runbooks
runbook_executions
runbook_steps
audit_logs
sla_events
```

### Output

- ERD sketch
- SQL schema
- explanation of each table


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-26-database-design-for-automation.md
labs/session-26-database-design-for-automation/
proof/screenshots/session-26-database-design-for-automation/
proof/logs/session-26-database-design-for-automation/
streams/youtube/session-26.md
social/linkedin/session-26.md
social/x/session-26.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 26: database design for automation
```


### SelfHeal Desk Connection

This becomes the foundation of the final SelfHeal Desk backend.

---

## Session 27 — FastAPI Basics

### Learn

- what is a backend API?
- FastAPI app
- routes
- path parameters
- query parameters
- request body
- response JSON
- automatic docs

### Mini Project: Ticket API v1

Build:

```txt
GET /health
GET /tickets
POST /tickets
GET /tickets/{ticket_id}
PATCH /tickets/{ticket_id}
```

Use in-memory data first.

### Output

- FastAPI app
- screenshots of API docs
- curl/Postman examples


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-27-fastapi-basics.md
labs/session-27-fastapi-basics/
proof/screenshots/session-27-fastapi-basics/
proof/logs/session-27-fastapi-basics/
streams/youtube/session-27.md
social/linkedin/session-27.md
social/x/session-27.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 27: fastapi basics
```


### SelfHeal Desk Connection

SelfHeal Desk backend can be built using FastAPI.

---

## Session 28 — Validation With Pydantic

### Learn

- request models
- response models
- required fields
- optional fields
- enums
- validation errors
- clean API contracts

### Mini Project: Validated Alert Intake API

Create:

```txt
POST /alerts
```

It should reject:

```txt
missing host
invalid status
invalid severity
empty message
bad timestamp
```

### Output

- FastAPI alert endpoint
- validation examples
- notes explaining models


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-28-validation-with-pydantic.md
labs/session-28-validation-with-pydantic/
proof/screenshots/session-28-validation-with-pydantic/
proof/logs/session-28-validation-with-pydantic/
streams/youtube/session-28.md
social/linkedin/session-28.md
social/x/session-28.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 28: validation with pydantic
```


### SelfHeal Desk Connection

Bad alert data should never trigger dangerous automation.

---

## Session 29 — Backend + Database Integration

### Learn

- connecting API to database
- repository pattern
- migrations idea
- transactions
- commit/rollback
- database errors
- safe updates

### Mini Project: Persistent Ticket API

Connect your FastAPI ticket API to SQLite or PostgreSQL.

Support:

```txt
create ticket
add work note
update state
list tickets
read ticket timeline
```

### Output

- persistent database
- working API
- sample ticket lifecycle


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-29-backend-database-integration.md
labs/session-29-backend-database-integration/
proof/screenshots/session-29-backend-database-integration/
proof/logs/session-29-backend-database-integration/
streams/youtube/session-29.md
social/linkedin/session-29.md
social/x/session-29.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 29: backend + database integration
```


### SelfHeal Desk Connection

The final dashboard needs ticket history even after the app restarts.

---

## Session 30 — Background Jobs and Queues

### Learn

- synchronous vs asynchronous work
- why APIs should not block for long runbooks
- queue
- worker
- job status
- pending/running/success/failed
- retry queue

### Mini Project: In-Process Job Queue

Create:

```txt
POST /runbooks/execute
GET /jobs/{job_id}
```

When a runbook is submitted, return job ID immediately.

The worker processes it in the background.

### Output

- basic job queue
- job status endpoint
- logs showing job lifecycle


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-30-background-jobs-and-queues.md
labs/session-30-background-jobs-and-queues/
proof/screenshots/session-30-background-jobs-and-queues/
proof/logs/session-30-background-jobs-and-queues/
streams/youtube/session-30.md
social/linkedin/session-30.md
social/x/session-30.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 30: background jobs and queues
```


### SelfHeal Desk Connection

Remediation should run as a job, not inside the API request.

---

## Session 31 — Redis and Celery

### Learn

- broker
- worker
- task
- result backend
- retry
- task state
- queue monitoring
- why workers can scale separately

### Mini Project: Celery Runbook Worker

Use Redis + Celery.

Create tasks:

```txt
restart_service_task
disk_cleanup_task
add_work_note_task
verify_health_task
```

Start worker and submit task from FastAPI.

### Output

- Redis running
- Celery worker running
- FastAPI submitting jobs
- task status visible


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-31-redis-and-celery.md
labs/session-31-redis-and-celery/
proof/screenshots/session-31-redis-and-celery/
proof/logs/session-31-redis-and-celery/
streams/youtube/session-31.md
social/linkedin/session-31.md
social/x/session-31.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 31: redis and celery
```


### SelfHeal Desk Connection

This is close to the final automation engine architecture.

---

## Session 32 — Logging and Audit Trail

### Learn

- structured logging
- request ID
- correlation ID
- timestamp
- actor
- action
- target
- result
- audit vs debug logs
- immutable audit events

### Mini Project: Automation Audit Logger

Every API and worker action should write audit records:

```txt
ALERT_RECEIVED
INCIDENT_CREATED
RUNBOOK_STARTED
COMMAND_EXECUTED
HEALTH_CHECK_PASSED
TICKET_RESOLVED
RUNBOOK_FAILED
ESCALATED
```

### Output

- audit log table
- API to read audit timeline
- sample timeline for one ticket


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-32-logging-and-audit-trail.md
labs/session-32-logging-and-audit-trail/
proof/screenshots/session-32-logging-and-audit-trail/
proof/logs/session-32-logging-and-audit-trail/
streams/youtube/session-32.md
social/linkedin/session-32.md
social/x/session-32.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 32: logging and audit trail
```


### SelfHeal Desk Connection

Auditability is one of the strongest interview points for enterprise automation.

---

# Phase 5 — ITSM and ServiceNow Fundamentals

## Session 33 — ITSM and ITIL Basics

### Learn

- what is ITSM?
- what is ITIL?
- incident vs request vs change vs problem
- service desk
- assignment group
- priority
- impact
- urgency
- SLA
- escalation
- work notes
- resolution notes

### Mini Project: ITSM Workflow Map

Draw the workflow:

```txt
New Incident
↓
Assigned
↓
In Progress
↓
Resolved
↓
Closed
```

Add rules:

```txt
When should automation resolve?
When should automation escalate?
When should a human approve?
```

### Output

- workflow diagram
- priority matrix
- SLA rules draft


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-33-itsm-and-itil-basics.md
labs/session-33-itsm-and-itil-basics/
proof/screenshots/session-33-itsm-and-itil-basics/
proof/logs/session-33-itsm-and-itil-basics/
streams/youtube/session-33.md
social/linkedin/session-33.md
social/x/session-33.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 33: itsm and itil basics
```


### SelfHeal Desk Connection

The final app should feel like enterprise ITSM, not just DevOps scripts.

---

## Session 34 — ServiceNow Navigation From Zero

### Learn

- ServiceNow Personal Developer Instance idea
- application navigator
- tables
- forms
- lists
- records
- incident table
- users and groups
- sys_id
- filters

### Mini Project: Manual Incident Lifecycle

In ServiceNow:

```txt
create one incident manually
assign it
add work notes
change priority
resolve it
close it
```

Document every field you touched.

### Output

- screenshots
- field notes
- incident lifecycle explanation


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-34-servicenow-navigation-from-zero.md
labs/session-34-servicenow-navigation-from-zero/
proof/screenshots/session-34-servicenow-navigation-from-zero/
proof/logs/session-34-servicenow-navigation-from-zero/
streams/youtube/session-34.md
social/linkedin/session-34.md
social/x/session-34.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 34: servicenow navigation from zero
```


### SelfHeal Desk Connection

You must understand manual ServiceNow behavior before automating it.

---

## Session 35 — ServiceNow REST API Basics

### Learn

- ServiceNow Table API concept
- authentication
- table name
- sys_id
- create record
- read record
- update record
- query records
- API Explorer / REST client testing

### Mini Project: Python ServiceNow Incident Client

Build a Python client with functions:

```python
create_incident(...)
get_incident(...)
update_incident(...)
add_work_note(...)
resolve_incident(...)
```

### Output

- Python ServiceNow client
- created incident proof
- updated incident proof
- notes explaining request/response


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-35-servicenow-rest-api-basics.md
labs/session-35-servicenow-rest-api-basics/
proof/screenshots/session-35-servicenow-rest-api-basics/
proof/logs/session-35-servicenow-rest-api-basics/
streams/youtube/session-35.md
social/linkedin/session-35.md
social/x/session-35.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 35: servicenow rest api basics
```


### SelfHeal Desk Connection

The final app must create and update real ServiceNow incidents.

---

## Session 36 — ServiceNow Incident Lifecycle Automation

### Learn

- incident states
- work notes vs comments
- close code
- close notes
- assignment group
- priority update
- correlation ID
- avoiding duplicate incidents

### Mini Project: End-to-End Ticket Script

One script should:

```txt
create incident
add work note: automation started
update priority
add work note: runbook completed
resolve incident
```

### Output

- script
- ServiceNow screenshots
- incident number saved in local database


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-36-servicenow-incident-lifecycle-automation.md
labs/session-36-servicenow-incident-lifecycle-automation/
proof/screenshots/session-36-servicenow-incident-lifecycle-automation/
proof/logs/session-36-servicenow-incident-lifecycle-automation/
streams/youtube/session-36.md
social/linkedin/session-36.md
social/x/session-36.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 36: servicenow incident lifecycle automation
```


### SelfHeal Desk Connection

This is the ServiceNow half of the final demo.

---

## Session 37 — ServiceNow JavaScript Basics

### Learn

- JavaScript syntax basics
- variables
- conditions
- functions
- objects
- ServiceNow scripting idea
- business rules concept
- server-side scripting idea

### Mini Project: Simple ServiceNow Business Rule

Create a safe lab-only rule or script that marks lab-created incidents with a clear category/tag/field value.

Example:

```txt
If short_description starts with [SelfHeal Lab],
set category = software / infrastructure
```

### Output

- script notes
- screenshots
- explanation of when the rule runs


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-37-servicenow-javascript-basics.md
labs/session-37-servicenow-javascript-basics/
proof/screenshots/session-37-servicenow-javascript-basics/
proof/logs/session-37-servicenow-javascript-basics/
streams/youtube/session-37.md
social/linkedin/session-37.md
social/x/session-37.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 37: servicenow javascript basics
```


### SelfHeal Desk Connection

The JD mentions JavaScript, especially ServiceNow programming. This gives you real exposure without overcomplicating the first version.

---

## Session 38 — ServiceNow Request Workflow Basics

### Learn

- incident vs request
- catalog item idea
- request item idea
- approval concept
- fulfillment task concept
- access request lifecycle

### Mini Project: Mock Access Request Flow

Start locally first:

```txt
User requests tool access
manager approves
automation provisions access in local mock directory
ticket closes
```

Then optionally map it to ServiceNow later.

### Output

- request workflow diagram
- local API endpoints
- mock directory JSON file


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-38-servicenow-request-workflow-basics.md
labs/session-38-servicenow-request-workflow-basics/
proof/screenshots/session-38-servicenow-request-workflow-basics/
proof/logs/session-38-servicenow-request-workflow-basics/
streams/youtube/session-38.md
social/linkedin/session-38.md
social/x/session-38.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 38: servicenow request workflow basics
```


### SelfHeal Desk Connection

This prepares the “access request workflow” scenario.

---

## Session 39 — ServiceNow ATF Awareness

### Learn

- what Automated Test Framework is
- why enterprise platforms need automated tests
- test case idea
- test steps
- regression testing concept

### Mini Project: Manual Test Plan First

Before using ATF deeply, write a test plan:

```txt
create incident
update incident
resolve incident
escalate incident
verify required fields
verify work notes
```

### Output

- test plan
- expected results
- screenshots for manual run


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-39-servicenow-atf-awareness.md
labs/session-39-servicenow-atf-awareness/
proof/screenshots/session-39-servicenow-atf-awareness/
proof/logs/session-39-servicenow-atf-awareness/
streams/youtube/session-39.md
social/linkedin/session-39.md
social/x/session-39.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 39: servicenow atf awareness
```


### SelfHeal Desk Connection

ATF is a nice-to-have in the JD. You should at least understand why it matters.

---

# Phase 6 — Monitoring Agent and Runbook Engine

## Session 40 — Monitoring Concepts

### Learn

- metric
- health check
- heartbeat
- threshold
- alert
- critical/warning/healthy
- agent vs central server
- polling interval
- false positives

### Mini Project: Local Monitoring Agent

Write a Python agent that checks:

```txt
disk usage
memory usage
demo API health
current timestamp
hostname
```

It sends JSON to your local FastAPI `/alerts` endpoint.

### Output

- monitoring agent
- sample alert payloads
- backend receives alerts


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-40-monitoring-concepts.md
labs/session-40-monitoring-concepts/
proof/screenshots/session-40-monitoring-concepts/
proof/logs/session-40-monitoring-concepts/
streams/youtube/session-40.md
social/linkedin/session-40.md
social/x/session-40.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 40: monitoring concepts
```


### SelfHeal Desk Connection

This becomes the real VM monitoring agent.

---

## Session 41 — Service Down Scenario

### Learn

- health endpoint
- service process
- service restart
- failure detection
- recovery verification

### Mini Project: Service Down Auto-Restart Local Lab

Flow:

```txt
stop demo-api
agent detects health check failed
backend creates local incident
worker restarts service
health check passes
incident resolved locally
```

Do this locally before ServiceNow.

### Output

- full local flow
- audit timeline
- screenshots/logs


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-41-service-down-scenario.md
labs/session-41-service-down-scenario/
proof/screenshots/session-41-service-down-scenario/
proof/logs/session-41-service-down-scenario/
streams/youtube/session-41.md
social/linkedin/session-41.md
social/x/session-41.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 41: service down scenario
```


### SelfHeal Desk Connection

This is one of the final demo scenarios.

---

## Session 42 — Disk Space Scenario Safely

### Learn

- disk usage
- temp folders
- safe test data generation
- cleanup script
- danger of filling real system disk
- safety limits

### Mini Project: Fake Disk Pressure Lab

Do not fill the real root disk.

Create a controlled folder:

```txt
/tmp/selfheal-lab/
```

Generate test files only inside that folder.

Your monitor should treat that folder as the “disk pressure area.”

Flow:

```txt
folder crosses threshold
alert generated
cleanup script deletes old lab files
health becomes normal
ticket resolved locally
```

### Output

- safe disk pressure generator
- cleanup runbook
- audit timeline


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-42-disk-space-scenario-safely.md
labs/session-42-disk-space-scenario-safely/
proof/screenshots/session-42-disk-space-scenario-safely/
proof/logs/session-42-disk-space-scenario-safely/
streams/youtube/session-42.md
social/linkedin/session-42.md
social/x/session-42.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 42: disk space scenario safely
```


### SelfHeal Desk Connection

This becomes the disk space self-healing scenario without risking your machine.

---

## Session 43 — YAML Runbook Design

### Learn

- YAML basics
- runbook as configuration
- allowed step types
- parameters
- validation
- dry run
- safety allowlist
- why arbitrary command execution is dangerous

### Mini Project: YAML Runbook Parser

Create a YAML runbook:

```yaml
id: restart_demo_service
name: Restart Demo Service
trigger:
  category: service_down
steps:
  - type: work_note
    message: "Automation started"
  - type: shell_command
    command_id: "check_demo_service"
  - type: shell_command
    command_id: "restart_demo_service"
  - type: http_check
    url: "http://localhost:8080/health"
```

Important: `command_id` should map to predefined safe commands. Do not allow raw commands from public input.

### Output

- YAML file
- parser
- validation errors for unsafe steps


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-43-yaml-runbook-design.md
labs/session-43-yaml-runbook-design/
proof/screenshots/session-43-yaml-runbook-design/
proof/logs/session-43-yaml-runbook-design/
streams/youtube/session-43.md
social/linkedin/session-43.md
social/x/session-43.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 43: yaml runbook design
```


### SelfHeal Desk Connection

The runbook engine is the heart of SelfHeal Desk.

---

## Session 44 — Safe Command Execution

### Learn

- allowlist
- command templates
- input validation
- shell injection risk
- timeout
- exit code
- stdout/stderr capture
- command audit

### Mini Project: Command Executor

Create:

```python
execute_command(command_id, params)
```

Supported commands:

```txt
check_demo_service
restart_demo_service
check_lab_disk_usage
cleanup_lab_files
```

Log:

```txt
command_id
start time
end time
exit code
stdout
stderr
result
```

### Output

- safe executor
- rejected unsafe command test
- audit log


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-44-safe-command-execution.md
labs/session-44-safe-command-execution/
proof/screenshots/session-44-safe-command-execution/
proof/logs/session-44-safe-command-execution/
streams/youtube/session-44.md
social/linkedin/session-44.md
social/x/session-44.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 44: safe command execution
```


### SelfHeal Desk Connection

This helps you confidently answer interview questions about security.

---

## Session 45 — Retry and Escalation Logic

### Learn

- retry count
- retry delay
- failure reason
- max attempts
- escalation criteria
- priority increase
- assignment group change
- human handoff

### Mini Project: Repeated Failure Escalation Lab

Create a runbook that fails intentionally.

Flow:

```txt
try restart
fail
try again
fail
try third time
fail
update ticket as failed
increase priority
assign to L2 Support
add work notes
```

### Output

- failing runbook
- escalation timeline
- local ticket update proof


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-45-retry-and-escalation-logic.md
labs/session-45-retry-and-escalation-logic/
proof/screenshots/session-45-retry-and-escalation-logic/
proof/logs/session-45-retry-and-escalation-logic/
streams/youtube/session-45.md
social/linkedin/session-45.md
social/x/session-45.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 45: retry and escalation logic
```


### SelfHeal Desk Connection

This is a major enterprise-style feature and maps directly to incident handling.

---

# Phase 7 — Cloud VM and Deployment Fundamentals

## Session 46 — Cloud VM Basics

### Learn

- what is a VM?
- cloud compute
- image
- region
- SSH key
- firewall/security group
- public IP
- private IP
- snapshots
- cost control
- stopping/deleting resources

### Mini Project: Create One Linux VM

Create a small Linux VM.

Install:

```txt
Python
Git
curl
demo-api
monitoring agent
```

### Output

- VM created
- SSH working
- demo service running
- agent installed


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-46-cloud-vm-basics.md
labs/session-46-cloud-vm-basics/
proof/screenshots/session-46-cloud-vm-basics/
proof/logs/session-46-cloud-vm-basics/
streams/youtube/session-46.md
social/linkedin/session-46.md
social/x/session-46.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 46: cloud vm basics
```


### SelfHeal Desk Connection

The final project needs at least one real VM to prove real infrastructure monitoring.

---

## Session 47 — Firewall and Network Troubleshooting

### Learn

- inbound rules
- outbound rules
- ports
- localhost vs public IP
- curl testing
- ping limitations
- DNS basics
- connection refused vs timeout

### Mini Project: Expose Only Required Ports

Configure your VM so:

```txt
SSH is accessible only as needed
demo health endpoint is accessible only if required
backend receives agent alerts
unneeded ports are closed
```

### Output

- firewall notes
- test commands
- screenshots of successful and failed connection tests


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-47-firewall-and-network-troubleshooting.md
labs/session-47-firewall-and-network-troubleshooting/
proof/screenshots/session-47-firewall-and-network-troubleshooting/
proof/logs/session-47-firewall-and-network-troubleshooting/
streams/youtube/session-47.md
social/linkedin/session-47.md
social/x/session-47.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 47: firewall and network troubleshooting
```


### SelfHeal Desk Connection

Interviewers may ask how you secured the lab.

---

## Session 48 — Docker Basics

### Learn

- container
- image
- Dockerfile
- docker run
- docker logs
- port mapping
- docker compose
- when Docker helps
- when it adds complexity

### Mini Project: Dockerize Demo API

Create:

```txt
Dockerfile
docker-compose.yml
```

Run:

```txt
demo-api
Redis
FastAPI backend
```

### Output

- containers running
- logs visible
- README setup steps


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-48-docker-basics.md
labs/session-48-docker-basics/
proof/screenshots/session-48-docker-basics/
proof/logs/session-48-docker-basics/
streams/youtube/session-48.md
social/linkedin/session-48.md
social/x/session-48.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 48: docker basics
```


### SelfHeal Desk Connection

Docker makes your final demo easier to reproduce.

---

## Session 49 — Secrets and Configuration

### Learn

- environment variables
- `.env`
- `.env.example`
- secret rotation idea
- least privilege
- config by environment
- local vs cloud config

### Mini Project: Config Manager

Create configuration for:

```txt
local
staging
demo
```

The app should load correct values based on:

```txt
APP_ENV=local
```

### Output

- config module
- `.env.example`
- no secrets committed


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-49-secrets-and-configuration.md
labs/session-49-secrets-and-configuration/
proof/screenshots/session-49-secrets-and-configuration/
proof/logs/session-49-secrets-and-configuration/
streams/youtube/session-49.md
social/linkedin/session-49.md
social/x/session-49.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 49: secrets and configuration
```


### SelfHeal Desk Connection

ServiceNow, SSH, AI, and database credentials must be configured safely.

---

## Session 50 — Backup and Recovery Basics

### Learn

- why backups matter
- database dump
- config backup
- log retention
- restore test
- disaster recovery idea

### Mini Project: Backup Script

Create a script that backs up:

```txt
database
runbook YAML files
audit logs
```

Then restore into a new folder and verify data.

### Output

- backup script
- restore proof
- backup notes


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-50-backup-and-recovery-basics.md
labs/session-50-backup-and-recovery-basics/
proof/screenshots/session-50-backup-and-recovery-basics/
proof/logs/session-50-backup-and-recovery-basics/
streams/youtube/session-50.md
social/linkedin/session-50.md
social/x/session-50.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 50: backup and recovery basics
```


### SelfHeal Desk Connection

Enterprise systems must be recoverable.

---

# Phase 8 — Dashboard and Frontend Fundamentals

## Session 51 — HTML, CSS, and Browser Basics

### Learn

- HTML structure
- CSS styling
- buttons
- tables
- forms
- browser devtools
- network tab
- console

### Mini Project: Static SelfHeal Dashboard Mock

Create static pages:

```txt
Dashboard
Tickets
Runbooks
Infrastructure
Audit Logs
SLA Analytics
Demo Scenarios
```

No backend yet.

### Output

- static HTML/CSS dashboard
- screenshot
- notes on layout


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-51-html-css-and-browser-basics.md
labs/session-51-html-css-and-browser-basics/
proof/screenshots/session-51-html-css-and-browser-basics/
proof/logs/session-51-html-css-and-browser-basics/
streams/youtube/session-51.md
social/linkedin/session-51.md
social/x/session-51.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 51: html, css, and browser basics
```


### SelfHeal Desk Connection

This becomes the visual interview demo surface.

---

## Session 52 — JavaScript Basics for Frontend

### Learn

- variables
- functions
- events
- fetch API
- DOM updates
- JSON rendering
- loading/error states

### Mini Project: Dynamic Ticket Table

Use JavaScript to fetch local JSON and show:

```txt
incident number
status
priority
assigned group
last update
```

### Output

- dynamic table
- fake API data
- loading/error UI


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-52-javascript-basics-for-frontend.md
labs/session-52-javascript-basics-for-frontend/
proof/screenshots/session-52-javascript-basics-for-frontend/
proof/logs/session-52-javascript-basics-for-frontend/
streams/youtube/session-52.md
social/linkedin/session-52.md
social/x/session-52.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 52: javascript basics for frontend
```


### SelfHeal Desk Connection

Your dashboard needs to display real automation state.

---

## Session 53 — React or Next.js Basics

### Learn

- components
- props
- state
- effects
- routing
- API calls
- reusable UI cards

### Mini Project: React Ticket Dashboard

Build:

```txt
ticket list
ticket detail
automation timeline
runbook status card
```

Use fake JSON first.

### Output

- React app
- reusable components
- screenshots


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-53-react-or-next-js-basics.md
labs/session-53-react-or-next-js-basics/
proof/screenshots/session-53-react-or-next-js-basics/
proof/logs/session-53-react-or-next-js-basics/
streams/youtube/session-53.md
social/linkedin/session-53.md
social/x/session-53.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 53: react or next.js basics
```


### SelfHeal Desk Connection

This becomes the final hosted dashboard.

---

## Session 54 — Frontend + Backend Integration

### Learn

- CORS
- API base URL
- loading states
- error handling
- polling
- refreshing data
- environment variables in frontend

### Mini Project: Live Ticket Dashboard

Connect React dashboard to FastAPI:

```txt
GET /tickets
GET /tickets/{id}/timeline
GET /runbook-executions
GET /agents
```

### Output

- live dashboard
- backend data visible
- error state handling


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-54-frontend-backend-integration.md
labs/session-54-frontend-backend-integration/
proof/screenshots/session-54-frontend-backend-integration/
proof/logs/session-54-frontend-backend-integration/
streams/youtube/session-54.md
social/linkedin/session-54.md
social/x/session-54.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 54: frontend + backend integration
```


### SelfHeal Desk Connection

This is the real operator view.

---

## Session 55 — Charts and SLA Analytics

### Learn

- basic charting
- counts
- percentages
- time-to-detect
- time-to-resolve
- SLA target
- SLA saved
- automation success rate
- manual escalation count

### Mini Project: SLA Analytics Page

Show:

```txt
total incidents
auto-resolved incidents
escalated incidents
average resolution time
estimated SLA time saved
automation success rate
```

### Output

- analytics page
- charts
- sample data
- formula notes


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-55-charts-and-sla-analytics.md
labs/session-55-charts-and-sla-analytics/
proof/screenshots/session-55-charts-and-sla-analytics/
proof/logs/session-55-charts-and-sla-analytics/
streams/youtube/session-55.md
social/linkedin/session-55.md
social/x/session-55.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 55: charts and sla analytics
```


### SelfHeal Desk Connection

This proves business impact, not just technical execution.

---

## Session 56 — Demo Scenario Launcher UI

### Learn

- controlled demo actions
- buttons triggering APIs
- confirmation dialogs
- status feedback
- safe lab mode
- disabling dangerous actions

### Mini Project: Demo Control Panel

Create buttons:

```txt
Simulate Service Down
Simulate Disk Pressure
Simulate Repeated Failure
Simulate Access Request
Reset Demo Lab
```

Each button calls a backend endpoint.

### Output

- scenario launcher UI
- backend endpoints
- audit entry for each button click


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-56-demo-scenario-launcher-ui.md
labs/session-56-demo-scenario-launcher-ui/
proof/screenshots/session-56-demo-scenario-launcher-ui/
proof/logs/session-56-demo-scenario-launcher-ui/
streams/youtube/session-56.md
social/linkedin/session-56.md
social/x/session-56.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 56: demo scenario launcher ui
```


### SelfHeal Desk Connection

In an interview, you need a clean way to trigger and explain scenarios.

---

# Phase 9 — AI/ML for Automation

## Session 57 — Rule-Based vs AI-Based Triage

### Learn

- deterministic rules
- AI classification
- confidence score
- explainability
- when not to use AI
- fallback to rules
- human-in-the-loop

### Mini Project: Incident Classifier v1

Start with rules:

```txt
disk > 90% => Infrastructure / P2 / disk_cleanup
service health failed => Application / P2 / restart_service
3 failures => escalate
```

Then optionally ask an LLM to suggest:

```txt
category
priority
runbook
explanation
confidence
```

### Output

- rule classifier
- optional AI classifier
- comparison notes


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-57-rule-based-vs-ai-based-triage.md
labs/session-57-rule-based-vs-ai-based-triage/
proof/screenshots/session-57-rule-based-vs-ai-based-triage/
proof/logs/session-57-rule-based-vs-ai-based-triage/
streams/youtube/session-57.md
social/linkedin/session-57.md
social/x/session-57.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 57: rule-based vs ai-based triage
```


### SelfHeal Desk Connection

AI should assist triage, not blindly execute commands.

---

## Session 58 — Prompting and Guardrails

### Learn

- system prompt
- user prompt
- structured JSON output
- confidence
- refusal/fallback
- preventing unsafe actions
- validating AI output

### Mini Project: AI Triage JSON Generator

Prompt AI to return:

```json
{
  "category": "infrastructure",
  "priority": "P2",
  "recommended_runbook": "disk_cleanup",
  "confidence": 0.87,
  "reason": "Disk usage crossed critical threshold"
}
```

Validate output before using it.

If invalid, fall back to rules.

### Output

- prompt file
- validator
- good/bad examples


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-58-prompting-and-guardrails.md
labs/session-58-prompting-and-guardrails/
proof/screenshots/session-58-prompting-and-guardrails/
proof/logs/session-58-prompting-and-guardrails/
streams/youtube/session-58.md
social/linkedin/session-58.md
social/x/session-58.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 58: prompting and guardrails
```


### SelfHeal Desk Connection

This gives you a safe AI-assisted automation story.

---

## Session 59 — Similar Incident Search

### Learn

- why similar incidents matter
- text search
- keywords
- simple embeddings idea
- incident summaries
- knowledge base idea
- previous resolution notes

### Mini Project: Similar Ticket Finder

Given a new alert, search past incidents and return:

```txt
similar incident number
summary
resolution
runbook used
success/failure
```

Start with keyword search before embeddings.

### Output

- search function
- sample incident database
- similarity examples


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-59-similar-incident-search.md
labs/session-59-similar-incident-search/
proof/screenshots/session-59-similar-incident-search/
proof/logs/session-59-similar-incident-search/
streams/youtube/session-59.md
social/linkedin/session-59.md
social/x/session-59.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 59: similar incident search
```


### SelfHeal Desk Connection

This supports “similar incident summary” and AI-assisted resolution.

---

## Session 60 — AI Audit Notes and Human-Readable Summaries

### Learn

- generating safe summaries
- avoiding hidden actions
- summarizing logs
- summarizing runbook result
- writing clear ticket notes

### Mini Project: Automation Summary Writer

Generate a final work note:

```txt
Automation detected demo-api outage on linux-vm-01.
Runbook restart_demo_service executed 3 steps.
Service restarted successfully.
Health check passed at 10:42.
Ticket resolved automatically.
```

### Output

- summary generator
- examples for success and failure
- notes on what should never be hidden


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-60-ai-audit-notes-and-human-readable-summaries.md
labs/session-60-ai-audit-notes-and-human-readable-summaries/
proof/screenshots/session-60-ai-audit-notes-and-human-readable-summaries/
proof/logs/session-60-ai-audit-notes-and-human-readable-summaries/
streams/youtube/session-60.md
social/linkedin/session-60.md
social/x/session-60.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 60: ai audit notes and human-readable summaries
```


### SelfHeal Desk Connection

Good ticket notes make automation trustworthy to humans.

---

# Phase 10 — Pre-Final Integration Labs

## Session 61 — Local End-to-End Lab Without ServiceNow

### Learn

- integrating multiple components
- debugging across services
- correlation ID
- tracing one incident lifecycle
- local-only testing

### Mini Project: Local SelfHeal Prototype

Flow:

```txt
demo-api fails
agent detects failure
FastAPI receives alert
local incident created
Celery worker runs restart runbook
health check passes
local incident resolved
dashboard shows timeline
```

### Output

- full local demo
- audit timeline
- dashboard screenshot
- README demo steps


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-61-local-end-to-end-lab-without-servicenow.md
labs/session-61-local-end-to-end-lab-without-servicenow/
proof/screenshots/session-61-local-end-to-end-lab-without-servicenow/
proof/logs/session-61-local-end-to-end-lab-without-servicenow/
streams/youtube/session-61.md
social/linkedin/session-61.md
social/x/session-61.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 61: local end-to-end lab without servicenow
```


### SelfHeal Desk Connection

This proves your architecture before touching real ServiceNow.

---

## Session 62 — ServiceNow End-to-End Lab

### Learn

- real external API integration
- ServiceNow field mapping
- incident number vs sys_id
- external correlation ID
- work notes update
- closing rules

### Mini Project: Real ServiceNow Ticket Lifecycle

Flow:

```txt
local alert received
ServiceNow incident created
runbook simulated locally
work notes updated
incident resolved
dashboard links to ServiceNow ticket
```

### Output

- real ServiceNow incident proof
- code
- screenshots
- field mapping document


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-62-servicenow-end-to-end-lab.md
labs/session-62-servicenow-end-to-end-lab/
proof/screenshots/session-62-servicenow-end-to-end-lab/
proof/logs/session-62-servicenow-end-to-end-lab/
streams/youtube/session-62.md
social/linkedin/session-62.md
social/x/session-62.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 62: servicenow end-to-end lab
```


### SelfHeal Desk Connection

This is the real ITSM integration proof.

---

## Session 63 — Real VM Runbook Lab

### Learn

- remote execution
- network failure handling
- SSH command timeout
- remote health verification
- agent heartbeat

### Mini Project: Real VM Service Restart

Flow:

```txt
cloud VM demo service stopped
agent or backend detects failure
ServiceNow ticket created
worker SSHes into VM
approved restart command runs
health check passes
ServiceNow ticket resolved
dashboard timeline updates
```

### Output

- real VM proof
- real ServiceNow proof
- full audit log


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-63-real-vm-runbook-lab.md
labs/session-63-real-vm-runbook-lab/
proof/screenshots/session-63-real-vm-runbook-lab/
proof/logs/session-63-real-vm-runbook-lab/
streams/youtube/session-63.md
social/linkedin/session-63.md
social/x/session-63.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 63: real vm runbook lab
```


### SelfHeal Desk Connection

This becomes your strongest interview demo.

---

## Session 64 — Failure and Escalation Lab

### Learn

- controlled failure
- retry limit
- failed remediation
- escalation
- priority increase
- assignment group update
- honest automation status

### Mini Project: Failed Restart Escalation

Flow:

```txt
service restart intentionally fails
automation retries 3 times
ServiceNow ticket receives failure notes
priority increases
assignment group changes to L2 Support
dashboard shows failed automation
```

### Output

- failure demo
- ServiceNow escalation proof
- audit logs


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-64-failure-and-escalation-lab.md
labs/session-64-failure-and-escalation-lab/
proof/screenshots/session-64-failure-and-escalation-lab/
proof/logs/session-64-failure-and-escalation-lab/
streams/youtube/session-64.md
social/linkedin/session-64.md
social/x/session-64.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 64: failure and escalation lab
```


### SelfHeal Desk Connection

Enterprise automation is not only about success. It must handle failure safely.

---

## Session 65 — Access Request Workflow Lab

### Learn

- request fulfillment
- approval simulation
- local directory
- provisioning
- deprovisioning idea
- audit trail

### Mini Project: Mock Access Provisioning

Flow:

```txt
request access
manager approval simulated
automation adds user to local directory JSON
ticket/request updated
audit log created
```

Optional later:

```txt
Microsoft Graph style user/group provisioning
```

### Output

- request workflow
- mock directory file
- ticket closure proof


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-65-access-request-workflow-lab.md
labs/session-65-access-request-workflow-lab/
proof/screenshots/session-65-access-request-workflow-lab/
proof/logs/session-65-access-request-workflow-lab/
streams/youtube/session-65.md
social/linkedin/session-65.md
social/x/session-65.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 65: access request workflow lab
```


### SelfHeal Desk Connection

This maps to request management and Office365/Graph-style automation.

---

## Session 66 — Documentation and Portfolio Packaging

### Learn

- README structure
- architecture diagram
- setup guide
- demo guide
- troubleshooting guide
- security section
- resume bullets
- interview story

### Mini Project: Portfolio Package

Create:

```txt
README.md
ARCHITECTURE.md
DEMO_GUIDE.md
RUNBOOKS.md
SECURITY.md
TROUBLESHOOTING.md
INTERVIEW_NOTES.md
```

### Output

- complete documentation set
- screenshots
- architecture diagram
- demo script


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-66-documentation-and-portfolio-packaging.md
labs/session-66-documentation-and-portfolio-packaging/
proof/screenshots/session-66-documentation-and-portfolio-packaging/
proof/logs/session-66-documentation-and-portfolio-packaging/
streams/youtube/session-66.md
social/linkedin/session-66.md
social/x/session-66.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 66: documentation and portfolio packaging
```


### SelfHeal Desk Connection

A big project only helps in interviews if it is easy to understand and demo.

---

## Session 67 — Mock Interview Demo Rehearsal

### Learn

- explaining architecture
- explaining tradeoffs
- explaining failure handling
- answering security questions
- answering ServiceNow questions
- answering scripting questions
- answering AI safety questions

### Mini Project: 10-Minute Demo Script

Prepare a script:

```txt
1. What problem SelfHeal Desk solves
2. Architecture overview
3. Show ServiceNow
4. Trigger service down
5. Watch automation
6. Show ticket resolution
7. Show dashboard timeline
8. Show audit logs
9. Explain SLA impact
10. Discuss failure escalation
```

### Output

- demo script
- expected interviewer questions
- your prepared answers
- final checklist


### GitHub Deliverables

Update the public repository with:

```txt
sessions/session-67-mock-interview-demo-rehearsal.md
labs/session-67-mock-interview-demo-rehearsal/
proof/screenshots/session-67-mock-interview-demo-rehearsal/
proof/logs/session-67-mock-interview-demo-rehearsal/
streams/youtube/session-67.md
social/linkedin/session-67.md
social/x/session-67.md
```

The session note must include:

```txt
session goal
YouTube live/recording link
topics learned
mini project explanation
files created or updated
commands/code used
errors faced
fixes applied
screenshots or logs
SelfHeal Desk connection
interview explanation
LinkedIn post link or draft
X post link or draft
```

Also update:

```txt
PUBLIC_LEARNING_LOG.md
SESSION_INDEX.md
README.md if this session adds a new major folder or mini project
```

Recommended commit message:

```txt
session 67: mock interview demo rehearsal
```


### SelfHeal Desk Connection

This is how you take control of the interview.

---

# Final Project Starts Only After This Checklist

Do not start the real SelfHeal Desk build until you can confidently do these without copying blindly:

```txt
Python:
[ ] Write a CLI script
[ ] Read and write JSON
[ ] Handle errors
[ ] Write functions
[ ] Write tests
[ ] Use environment variables

Linux:
[ ] SSH into a VM
[ ] Check disk/memory
[ ] Start/stop/restart a service
[ ] Read logs
[ ] Write Bash scripts

PowerShell:
[ ] Check service status
[ ] Restart service
[ ] Write a scheduled heartbeat script

APIs:
[ ] Explain HTTP methods
[ ] Send GET/POST/PATCH requests
[ ] Use headers and JSON body
[ ] Handle status codes
[ ] Use API credentials safely

Backend:
[ ] Build FastAPI endpoints
[ ] Validate request bodies
[ ] Store records in database
[ ] Run background jobs
[ ] Log audit events

ServiceNow:
[ ] Manually create and resolve an incident
[ ] Understand incident fields
[ ] Use sys_id
[ ] Create incident through API
[ ] Update work notes through API
[ ] Resolve ticket through API

Automation:
[ ] Build monitoring agent
[ ] Receive alert
[ ] Match alert to runbook
[ ] Execute only safe predefined commands
[ ] Retry safely
[ ] Escalate after failure

Frontend:
[ ] Show tickets
[ ] Show automation timeline
[ ] Show SLA analytics
[ ] Trigger demo scenarios safely

AI:
[ ] Classify incident with rules
[ ] Use AI only as recommendation
[ ] Validate AI JSON output
[ ] Fall back to rules
[ ] Record AI decision in audit log
```

---

# Recommended Final SelfHeal Desk Build Order

After the study plan, build the real project in this order:

```txt
1. Create final repo and documentation skeleton
2. Build FastAPI backend
3. Build database schema
4. Build local ticket lifecycle
5. Build alert intake API
6. Build monitoring agent
7. Build local service down scenario
8. Add Celery/Redis worker
9. Add YAML runbook engine
10. Add audit timeline
11. Connect ServiceNow incident creation
12. Connect ServiceNow updates and resolution
13. Move monitored service to Linux cloud VM
14. Add remote SSH runbook execution
15. Add dashboard ticket list
16. Add automation timeline page
17. Add SLA analytics page
18. Add demo scenario launcher
19. Add repeated failure escalation
20. Add disk cleanup scenario
21. Add AI/rule triage
22. Add access request workflow
23. Add documentation and demo video
24. Prepare resume bullets and interview script
```

---

# What Not to Learn First

Do not start with these:

```txt
Kubernetes
full ServiceNow Integration Hub
full Microsoft Graph production provisioning
advanced ML model training
complex cloud networking
multi-tenant SaaS architecture
enterprise SSO
mobile app
chatbot
```

These are valuable later, but they will slow down the first real version.

First version priority:

```txt
real ServiceNow
real VM
real alert
real runbook
real ticket update
real dashboard
real audit trail
```

---

# Final Interview Positioning

After completing the roadmap and final project, describe it like this:

> I built SelfHeal Desk as a real ITSM automation lab. It connects a monitored Linux VM, ServiceNow incidents, a FastAPI automation backend, a queue-based runbook worker, safe Bash/PowerShell remediation scripts, and a dashboard showing SLA impact and audit logs. The goal was to reproduce a practical service desk automation workflow: detect failure, create ticket, classify issue, execute runbook, verify service health, update ServiceNow, and escalate safely if automation fails.

This directly maps to:

```txt
ITSM workflow automation
ServiceNow development
REST integrations
Python scripting
PowerShell scripting
monitoring
runbook automation
SLA improvement
AI-assisted triage
self-healing systems
auditability
enterprise-style reliability
```

---

---

# Public Launch Checklist Before Session 1

Before your first YouTube session, prepare:

```txt
[ ] Create public GitHub repository
[ ] Add README.md
[ ] Add ROADMAP.md
[ ] Add SESSION_INDEX.md
[ ] Add PUBLIC_LEARNING_LOG.md
[ ] Add templates folder
[ ] Add .gitignore
[ ] Create first GitHub issue: Session 01
[ ] Create YouTube livestream title format
[ ] Create LinkedIn post template
[ ] Create X post template
[ ] Decide streaming schedule
[ ] Prepare OBS/screen recording setup
[ ] Test that no secrets are visible on screen
```

Recommended YouTube title format:

```txt
SelfHeal Desk Learning Lab — Session 01: Developer Workspace From Zero
```

Recommended GitHub issue format:

```txt
Session 01 — How a Developer Workspace Works

Tasks:
- Learn topic
- Build mini project
- Update notes
- Add proof
- Push commit
- Post public update
```

Recommended livestream playlist name:

```txt
Building SelfHeal Desk in Public
```

---

# Public Progress Milestones

Use milestones in GitHub:

```txt
Milestone 1: Developer Setup
Milestone 2: Python Fundamentals
Milestone 3: Linux and PowerShell
Milestone 4: APIs and Backend
Milestone 5: Databases and Queues
Milestone 6: ServiceNow Fundamentals
Milestone 7: Monitoring and Runbooks
Milestone 8: Cloud VM Labs
Milestone 9: Dashboard and SLA Analytics
Milestone 10: AI Triage
Milestone 11: Pre-Final Integration Labs
Milestone 12: Final SelfHeal Desk Build
```

Each session can be tracked as a GitHub issue.

Example labels:

```txt
learning
mini-project
python
linux
powershell
servicenow
fastapi
database
frontend
ai
documentation
livestream
```


# Final Rule

Every mini project must produce evidence:

```txt
code
notes
screenshots
logs
README explanation
Git commit
```

That evidence becomes your portfolio story.
