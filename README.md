# Business Analysis Portfolio

Business process modelling and agile delivery artefacts from my BSc Business Computing degree at Brunel University London.

Two bodies of work: **process modelling** (BPMN, AS-IS/TO-BE analysis, process re-engineering) and **agile delivery** (product ownership, user stories, sprint planning, estimation).

---

## Process modelling — CS2006, Year 2

A full business analysis cycle on an IT service request process: model the current state, identify where it wastes time, redesign it.

**[`process-modelling/coursework-report.pdf`](process-modelling/coursework-report.pdf)** — the submitted coursework.

### What it covers

**AS-IS modelling.** BPMN models of a corporate IT service request process spanning four actors — Client, Customer Service Representative, Network Systems Administrator, Computer Systems Officer. Modelled twice: once with a white-box client pool to expose internal steps, once as organisational collaboration to expose message flows between pools. The two views answer different questions, which is the point of doing both.

**Subprocess decomposition.** Three subprocesses modelled to their own level of detail — process the request form, configure PC, run EHS system.

**Inefficiency analysis.** Six specific inefficiencies identified in the current process, each with a stated cause and a proposed fix:

| # | Inefficiency | Proposed fix |
|---|---|---|
| 1 | Manual staff information verification | Automate verification on form receipt |
| 2 | Username, password and email created as three separate tasks | Merge into a single "create account" process |
| 3 | Network point and telephone point activated separately | Merge into "setup network" |
| 4 | Form copied and stored by hand | Automate at point of form completion |
| 5 | No IT system support for Computer Centre staff | Introduce a central task management system |
| 6 | Sequential handoff — CSO blocked until NSA finishes | Parallelise; remove the false dependency |

**TO-BE redesign.** A re-engineered process introducing a central task management system that removes the sequential bottleneck and automates the manual verification and filing steps.

That fifth and sixth item together are the interesting ones: the process wasn't slow because people were slow, it was slow because the workflow forced people to wait on each other for no structural reason.

### AS-IS — the current process

[![AS-IS BPMN model of the IT service request process across four actors](process-modelling/diagrams/q1-q2-as-is-process.jpg)](process-modelling/diagrams/q1-q2-as-is-process.jpg)

### TO-BE — re-engineered

[![TO-BE BPMN model introducing a central task management system and parallelising the network administrator and support officer work](process-modelling/diagrams/q4-reengineered-to-be.jpg)](process-modelling/diagrams/q4-reengineered-to-be.jpg)

Compare the two lower swimlanes. In the AS-IS the Computer Support Officer cannot start until the Network Systems Administrator finishes, even though neither depends on the other's output. In the TO-BE both run in parallel behind the CTM system, and account creation and network setup collapse from separate manual tasks into single gateway-driven steps.

Subprocess decompositions are in [`process-modelling/diagrams/`](process-modelling/diagrams/) — process request form, configure PC, run EHS system.

### Files

```
process-modelling/
  coursework-report.pdf                   submitted coursework with full analysis
  models/task1-full-model.vpp             complete Visual Paradigm model
  models/task1-q1-q2.vpp                  AS-IS models, both views
  models/task1-q4-reengineered.vpp        TO-BE re-engineered process
  diagrams/                               rendered JPGs — readable without Visual Paradigm
```

---

## Agile delivery — Software Project Management, Year 3

Group A6. A subscription streaming service with a preference-driven recommendation engine.

**I served as Product Owner for weeks 1–4**, then continued as a team member. Scrum Master rotated between other members across the remaining sprints.

**[`agile-delivery/project-portfolio.pdf`](agile-delivery/project-portfolio.pdf)** — the submitted portfolio: project definition, user stories and backlog refinement, sprint 1 planning.

### Artefacts

| File | What it shows |
|---|---|
| `project-portfolio.pdf` | Product vision, backlog refinement, sprint planning |
| `user-stories.docx` | The written user story set |
| `planning-poker-estimates.png` | Original estimation voting round |
| `burndown-chart.xlsx` / `.png` | Sprint burndown tracking |
| `team-roles.png` | Role allocation and rotation across sprints |
| `group-charter.pdf` | Team charter and ways of working |

### Estimation

![Planning poker estimation round — story point voting across the team](agile-delivery/planning-poker-estimates.png)

### Sprint 1 burndown — and what it actually showed

![Sprint 1 burndown chart — work remaining flatlined at 20 story points against a target velocity of 28](agile-delivery/burndown-chart.png)

This sprint missed. Target velocity was 28 story points; we completed 5. The blue line barely moves after day 3 and flatlines from day 7.

I'm including it rather than a tidier chart because reading a burndown honestly is the skill, and a flat line is the most informative shape it can take. Ours said the problem wasn't pace — it was that stories were committed before they were properly broken down, so work sat blocked rather than progressing. The fix was in refinement, not in working harder, and that shaped how we sized the backlog in later sprints.

---

## Where this leads

The process modelling here is the same methodology I applied at full scale in my final year project — AS-IS model, quantified bottleneck analysis, TO-BE redesign — where re-engineering airport terminal flow cut end-to-end passenger journey time 48% while raising throughput 14%.

→ **[islamabad-airport-simulation](https://github.com/QasimJalil/islamabad-airport-simulation)**

## Tools

Visual Paradigm (BPMN 2.0, UML) · Scrum · user story mapping · planning poker · burndown tracking

## Opening the models

`.vpp` files are Visual Paradigm. Every model has a rendered `.jpg` in `diagrams/` so the process can be read without a licence.

## Note on group work

The agile delivery section is group work — Group A6. My role is stated above and reflected in the portfolio document. The process modelling coursework is individual work.

---

**Qasim Jalil** — BSc Business Computing (First Class), Brunel University London
[github.com/QasimJalil](https://github.com/QasimJalil)
