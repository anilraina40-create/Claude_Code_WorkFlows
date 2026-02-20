# CLAUDE.md — PM Operating System

## Who I Am

**Name:** Anil
**Role:** Product Faculty — AI Product Strategy

I teach and advise on AI product strategy, helping practitioners build the skills to define, prioritize, and ship AI-powered products. My work sits at the intersection of product management, AI systems design, and organizational strategy.

---

## Folder Structure

| Folder | Purpose |
|--------|---------|
| `Tasks/` | Atomic to-dos and in-flight work items. One file per task or sprint context. |
| `Projects/` | Project briefs, roadmaps, PRDs, and project-level tracking. One subfolder per project. |
| `Workflows/` | Repeatable processes and SOPs — how I run recurring work (reviews, planning cycles, feedback loops). |
| `Meetings/` | Meeting notes, agendas, and action items. Named by date and context (e.g., `2026-02-20_stakeholder-sync.md`). |
| `Knowledge/` | Permanent notes, frameworks, research, and reference material I return to repeatedly. |
| `Templates/` | Reusable document templates for PRDs, meeting notes, project briefs, retrospectives, etc. |
| `Tools/` | Prompt libraries, Claude workflows, scripts, and productivity tooling. |
| `_Registry/` | Index and master registry files that track the state of all projects, workflows, and assets. |
| `_temp/` | Scratch space for drafts, ideas, and ephemeral notes. Cleaned regularly. |

---

## Key Commands

### Navigation & Context
```
# Show all active projects
ls Projects/

# Show today's meeting notes
ls Meetings/ | grep $(date +%Y-%m-%d)

# Search across all knowledge
grep -r "<keyword>" Knowledge/
```

### Task Management
```
# Create a new task file
touch Tasks/<task-name>.md

# List all open tasks
ls Tasks/

# Archive completed tasks
mv Tasks/<task-name>.md _temp/archive/
```

### Project Operations
```
# Start a new project (creates folder + brief)
mkdir Projects/<project-name> && cp Templates/project-brief.md Projects/<project-name>/brief.md

# Open a project brief
cat Projects/<project-name>/brief.md
```

### Meeting Workflow
```
# Create a new meeting note from template
cp Templates/meeting-note.md Meetings/$(date +%Y-%m-%d)_<context>.md
```

### Registry & Index
```
# View master project registry
cat _Registry/projects.md

# View active workflows index
cat _Registry/workflows.md
```

### Claude-Specific Commands
```
# Summarize a document
claude "Summarize this PRD and list open questions" < Projects/<project>/prd.md

# Draft a meeting agenda
claude "Draft a 30-min agenda for a roadmap review meeting focused on AI features"

# Generate a PRD from notes
claude "Convert these rough notes into a structured PRD" < _temp/notes.md

# Review a strategy doc
claude "Review this strategy doc for logical gaps, missing stakeholders, and unclear success metrics" < Knowledge/<doc>.md
```

---

## Working Principles

- **One file per thing.** Don't mix concerns inside a single doc.
- **Date-stamp meetings.** Always prefix meeting files with `YYYY-MM-DD`.
- **Registry is the source of truth.** All active projects and workflows are listed in `_Registry/`.
- **`_temp/` is ephemeral.** Anything worth keeping gets moved to a permanent folder.
- **Templates first.** Before creating any doc, check `Templates/` for a starting point.
