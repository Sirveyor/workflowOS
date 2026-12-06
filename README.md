# WorkflowOS

WorkflowOS is a desktop application that organizes work around **projects and workflows** instead of individual applications.

Rather than opening Outlook, VS Code, Chrome, File Explorer, and project folders separately, users open a **Workspace** that restores the tools, files, notes, and layout required for a specific task.

The goal is simple:

> Stop managing applications.
>
> Start managing workflows.

---

# Vision

Most software is application-centric.

Examples:

- Outlook manages email.
- VS Code manages code.
- AutoCAD manages drawings.
- Chrome manages web pages.

WorkflowOS is workflow-centric.

WorkflowOS acts as an orchestration layer that coordinates the tools, files, notes, and automation needed to perform work.

Applications remain specialized tools.

WorkflowOS becomes the command center.

---

# Current Status

**Project Phase:** Planning & Architecture

The repository currently focuses on:

- Defining the vision
- Designing the architecture
- Establishing the roadmap
- Building MVP requirements

No production code has been written yet.

---

# Core Concepts

## Projects

Projects are the primary organizational unit.

A project may contain:

- Files
- Notes
- Workspaces
- Templates
- Metadata
- Automation

Example:

```text
WorkflowOS
├── Files
├── Notes
├── Workspaces
└── Settings
```

---

## Workspaces

A Workspace defines how work gets done.

Examples:

```text
Boundary Survey
Construction Layout
Python Development
Research
Management
```

A Workspace may launch:

- Applications
- Project folders
- Notes
- Layouts

---

## Panels

WorkflowOS is built around dockable panels.

Examples:

- Project Explorer
- Files
- Launcher
- Notes

Future versions may support:

- Tasks
- Calendar
- Dashboards
- Custom widgets

---

## Automation

WorkflowOS aims to remove repetitive startup and setup tasks.

Examples:

- Create project folders
- Launch applications
- Load workspace layouts
- Open commonly used files

---

# MVP Goals

Version 0.1 focuses on proving a single hypothesis:

> Organizing work around Projects + Workspaces is more efficient than organizing work around applications.

The MVP includes:

- Project Explorer
- File Browser
- Application Launcher
- Workspace Manager
- Notes Panel

Everything else is deferred.

---

# Planned Technology Stack

## Language

```text
Python
```

---

## GUI Framework

```text
PySide6 (Qt)
```

---

## Data Storage (Initial)

```text
JSON
```

---

## Data Storage (Future)

```text
SQLite
```

---

# Repository Structure

```text
WorkflowOS/
│
├── docs/
│   ├── vision.md
│   ├── architecture.md
│   ├── roadmap.md
│   ├── ideas.md
│   └── history/
│
├── prototypes/
│
├── src/
│
├── tests/
│
└── README.md
```

---

# Documentation

## Project Documents

### Vision

Defines the long-term purpose and goals of WorkflowOS.

```text
docs/vision.md
```

---

### Architecture

Defines application structure and technical design.

```text
docs/architecture.md
```

---

### Roadmap

Defines development milestones and releases.

```text
docs/roadmap.md
```

---

### Ideas

Contains future concepts and feature ideas.

```text
docs/ideas.md
```

---

### History

Records major decisions and project evolution.

```text
docs/history/
```

---

# Long-Term Vision

WorkflowOS should eventually become a modular workflow platform where:

- Projects are the organizing unit
- Workspaces are the execution unit
- Applications are supporting tools
- Automation reduces repetitive work
- Plugins customize workflows by profession

Examples:

```text
Surveying Plugin
Programming Plugin
Accounting Plugin
Photography Plugin
```

The same platform should support multiple professions without changing the core architecture.

---

# Design Principles

## Project First

Everything belongs to a project.

---

## Workflow First

Users interact with workflows rather than individual applications.

---

## Modular

Features should be isolated and extensible.

---

## Local First

Data remains local unless cloud features are explicitly enabled later.

---

## Leverage Existing Tools

WorkflowOS should not replace:

- Outlook
- Chrome
- VS Code
- AutoCAD
- Carlson

WorkflowOS should coordinate them.

---

# Development Philosophy

Build the smallest feature set that provides real value.

Avoid:

- Feature creep
- Premature optimization
- Recreating existing applications

Focus on:

1. Project Management
2. Workspace Management
3. File Navigation
4. Application Launching
5. Automation

Everything else comes later.

---

# Success Metrics

WorkflowOS is successful when a user can:

1. Open WorkflowOS
2. Select a project
3. Launch a workspace
4. Access project files
5. Open required applications
6. Begin work

without searching through desktop icons, folders, start menus, or bookmarks.

---

# License

MPL - 2.0

---

# Third-Party Components

WorkflowOS uses PySide6 (Qt for Python),
which is licensed separately under LGPL/commercial terms.

See the Qt documentation for details.

# Project Motto

> Applications are workers.
>
> WorkflowOS is the organizer.