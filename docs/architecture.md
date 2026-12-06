# Architecture

## Overview

WorkflowOS is a desktop application designed to organize work around projects and workflows rather than individual applications.

The system acts as a workflow orchestrator, providing a central location for projects, files, notes, workspaces, and application launching while leveraging existing tools such as Outlook, VS Code, Chrome, AutoCAD, and Carlson.

WorkflowOS is not intended to replace existing applications. Its purpose is to coordinate them into a unified workflow experience.

---

# Architectural Principles

## Project-Centric

All information is organized around projects.

Projects serve as containers for:

- Files
- Notes
- Workspaces
- Tasks
- Bookmarks
- Automation Rules

---

## Modular

Features should be implemented as independent modules whenever possible.

Benefits:

- Easier maintenance
- Easier testing
- Future plugin support
- Reduced coupling

---

## Extensible

The architecture should allow future workflow-specific functionality through plugins.

Examples:

- Surveying Plugin
- Programming Plugin
- Accounting Plugin
- Engineering Plugin

---

## Local First

The initial implementation will operate entirely on the local machine.

Benefits:

- Simpler deployment
- Faster performance
- No internet requirement
- No cloud infrastructure

Future cloud synchronization may be added later.

---

## Leverage Existing Applications

WorkflowOS should launch, organize, and automate external applications rather than recreate them.

Examples:

- Outlook for email
- Chrome for browsing
- VS Code for development
- AutoCAD for drafting
- Carlson for surveying

---

# High-Level Architecture

```text
WorkflowOS
│
├── UI Layer
│
├── Panels
│
├── Core Services
│
├── Data Layer
│
└── External Application Layer
```

---

# UI Layer

The UI Layer is responsible for presenting information and receiving user interaction.

Technology:

```text
PySide6 (Qt)
```

Responsibilities:

- Main window
- Menus
- Toolbars
- Dockable panels
- Theme management
- Layout persistence

---

# Panels

Panels are visible user-interface components.

Panels should be dockable, floatable, and hideable.

## Initial Panels

### Project Explorer

Displays available projects.

Functions:

- Open project
- Create project
- Delete project
- Manage favorites

---

### Files Panel

Displays:

- Project folders
- Recent files
- Favorite files

Functions:

- Open file
- Reveal in Explorer
- Launch associated applications

---

### Launcher Panel

Displays commonly used applications.

Functions:

- Launch applications
- Launch workflows
- Launch project-specific tools

---

### Notes Panel

Provides project-level note taking.

Functions:

- Markdown editing
- Save notes
- Search notes

---

# Core Services

Core Services contain the application's business logic.

The UI should communicate with Core Services rather than accessing data directly.

---

## Project Manager

Responsible for project lifecycle management.

Functions:

```text
Create Project
Delete Project
Rename Project
Load Project
```

Data Managed:

```text
Project Metadata
Project Folder Paths
Project Configuration
```

---

## Workspace Manager

Responsible for saving and restoring work environments.

Functions:

```text
Save Workspace
Load Workspace
Update Workspace
Delete Workspace
```

Workspace Data:

```text
Applications
Window Locations
Panel Layouts
Monitor Assignments
```

---

## File Manager

Responsible for managing access to project files.

Functions:

```text
Browse Files
Recent Files
- Panels
- Commands
- Automation Actions
- Data Sources

---

## Automation Engine

Future versions may include:

```text
Create Project
Archive Project
Generate Reports
Launch Workflow
Run Scripts
```

---

## Multi-Monitor Support

Future Workspace Manager enhancements:

```text
Monitor Detection
Monitor Profiles
Window Restoration
Layout Presets
```

Examples:

```text
Survey Workspace
Programming Workspace
Research Workspace
```

---

# Source Layout

```text
src/workflowos/
│
├── core/
│   ├── project_manager.py
│   ├── workspace_manager.py
│   ├── file_manager.py
│   └── config_manager.py
│
├── panels/
│   ├── project_explorer.py
│   ├── files_panel.py
│   ├── launcher_panel.py
│   └── notes_panel.py
│
├── data/
│
├── ui/
│   └── main_window.py
│
└── main.py
```

---

# Long-Term Vision

WorkflowOS should evolve into a plugin-driven workflow platform that enables users to organize their professional activities around projects and workflows rather than around individual applications.

The application's primary responsibility is orchestration, not replacement of specialized software.