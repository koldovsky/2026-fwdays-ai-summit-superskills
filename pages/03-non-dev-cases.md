---
layout: section
class: "!bg-white !text-slate-900"
---

# Non-dev кейси

Real skills для менеджменту, operations, marketing, sales і support

---
class: "!bg-white"
---

# Google Workspace Skills: не концепт, а каталог

<div class="mt-4 text-base">

[mcpservers.org/agent-skills/author/google](https://mcpservers.org/agent-skills/author/google) — vendor-driven library
скилів для Gmail, Calendar, Docs, Drive, Sheets, Slides і Tasks.

</div>

<div class="grid grid-cols-3 gap-4 mt-5 text-sm">

<div class="border border-slate-200 rounded p-4">

### Primitives

- [`gws-gmail`](https://mcpservers.org/agent-skills/googleworkspace/gws-gmail)
- [`gws-calendar`](https://mcpservers.org/agent-skills/googleworkspace/gws-calendar)
- [`gws-docs`](https://mcpservers.org/agent-skills/googleworkspace/gws-docs)
- [`gws-drive`](https://mcpservers.org/agent-skills/googleworkspace/gws-drive)
- [`gws-sheets`](https://mcpservers.org/agent-skills/googleworkspace/gws-sheets)
- [`gws-slides`](https://mcpservers.org/agent-skills/googleworkspace/gws-slides)
- [`gws-tasks`](https://mcpservers.org/agent-skills/googleworkspace/gws-tasks)

</div>

<div class="border border-slate-200 rounded p-4">

### Workflows

- [`gws-workflow-meeting-prep`](https://mcpservers.org/agent-skills/googleworkspace/gws-workflow-meeting-prep)
- [`gws-workflow-standup-report`](https://mcpservers.org/agent-skills/googleworkspace/gws-workflow-standup-report)
- [`gws-workflow-weekly-digest`](https://mcpservers.org/agent-skills/googleworkspace/gws-workflow-weekly-digest)
- [`gws-workflow-email-to-task`](https://mcpservers.org/agent-skills/googleworkspace/gws-workflow-email-to-task)

</div>

<div class="border border-teal-200 rounded p-4 bg-teal-50/30">

### Personas

- [`persona-exec-assistant`](https://mcpservers.org/agent-skills/googleworkspace/persona-exec-assistant)
- [`persona-project-manager`](https://mcpservers.org/agent-skills/googleworkspace/persona-project-manager)
- [`persona-sales-ops`](https://mcpservers.org/agent-skills/googleworkspace/persona-sales-ops)
- [`persona-event-coordinator`](https://mcpservers.org/agent-skills/googleworkspace/persona-event-coordinator)

</div>

</div>

---
class: "!bg-white"
---

# Case 4: AI Executive Assistant на реальних skills

<div class="grid grid-cols-2 gap-8 mt-6">

<div>

### Input

<v-clicks>

- unread emails в Gmail
- календар на день і тиждень
- Google Docs з нотатками
- відкриті Google Tasks
- Slack/Email escalation.

</v-clicks>

</div>

<div>

### Real skills stack

<v-clicks>

- [`persona-exec-assistant`](https://mcpservers.org/agent-skills/googleworkspace/persona-exec-assistant) — роль і tone
- [`gws-gmail-triage`](https://mcpservers.org/agent-skills/googleworkspace/gws-gmail-triage) — inbox priorities
- [`gws-calendar-agenda`](https://mcpservers.org/agent-skills/googleworkspace/gws-calendar-agenda) — день і тиждень
- [`gws-workflow-meeting-prep`](https://mcpservers.org/agent-skills/googleworkspace/gws-workflow-meeting-prep) — pre-read до зустрічей
- [`gws-workflow-standup-report`](https://mcpservers.org/agent-skills/googleworkspace/gws-workflow-standup-report) — daily summary.

</v-clicks>

</div>

</div>

<v-click>

<div class="mt-6 text-center text-teal-700">

Output: day brief — inbox summary, calendar agenda, meeting prep, open tasks і
standup для команди.

</div>

</v-click>

---
class: "!bg-white"
---

# Recipes як готові playbooks

<div class="mt-4 text-base">

Recipe skills — це не доступ до API, а готовий операційний процес.

</div>

<div class="grid grid-cols-2 gap-x-8 gap-y-3 mt-5 text-sm">

<div class="border border-slate-200 rounded p-4">

### [`recipe-create-presentation`](https://mcpservers.org/agent-skills/googleworkspace/recipe-create-presentation)

brief → структурований Google Slides deck зі speaker notes.

</div>

<div class="border border-slate-200 rounded p-4">

### [`recipe-generate-report-from-sheet`](https://mcpservers.org/agent-skills/googleworkspace/recipe-generate-report-from-sheet)

Sheets data → Doc-звіт з insights і charts.

</div>

<div class="border border-slate-200 rounded p-4">

### [`recipe-draft-email-from-doc`](https://mcpservers.org/agent-skills/googleworkspace/recipe-draft-email-from-doc)

Google Doc → готовий Gmail draft з правильним tone.

</div>

<div class="border border-slate-200 rounded p-4">

### [`recipe-send-team-announcement`](https://mcpservers.org/agent-skills/googleworkspace/recipe-send-team-announcement)

рішення → email + Calendar event + Tasks для owners.

</div>

<div class="border border-teal-200 rounded p-4 bg-teal-50/30 col-span-2">

### [`recipe-share-event-materials`](https://mcpservers.org/agent-skills/googleworkspace/recipe-share-event-materials)

після події: розіслати слайди, додати у Drive, оновити attendees, поставити
follow-up tasks.

</div>

</div>

---
class: "!bg-white"
---

# Meeting Intelligence: real skill chain

<div class="grid grid-cols-3 gap-4 mt-6 text-sm">

<div class="border border-slate-200 rounded p-4">

### До зустрічі

- [`gws-workflow-meeting-prep`](https://mcpservers.org/agent-skills/googleworkspace/gws-workflow-meeting-prep)
- pre-read з Docs/Drive
- список рішень.

</div>

<div class="border border-slate-200 rounded p-4">

### Під час

- [Notion Meeting Intelligence](https://www.notion.so/skills) — decisions, risks
- action items з owners.

</div>

<div class="border border-slate-200 rounded p-4">

### Після

- [`recipe-share-event-materials`](https://mcpservers.org/agent-skills/googleworkspace/recipe-share-event-materials)
- [`gws-workflow-email-to-task`](https://mcpservers.org/agent-skills/googleworkspace/gws-workflow-email-to-task)
- follow-up notes у Drive.

</div>

</div>

<v-click>

<div class="mt-6 text-center text-slate-600">

Вау-ефект: AI закриває follow-up loop через готові vendor skills, а не
самописні промпти.

</div>

</v-click>

---
class: "!bg-white"
---

# Case 5: Board Pack from Chaos

<div class="grid grid-cols-2 gap-8 mt-6">

<div>

### Input

<v-clicks>

- Sheets з revenue і churn
- forecast у Sheets
- PDF contract у Drive
- rough notes в Google Docs
- brand guidelines.

</v-clicks>

</div>

<div>

### Skills stack

<v-clicks>

- [`gws-sheets`](https://mcpservers.org/agent-skills/googleworkspace/gws-sheets) — KPI model
- [`recipe-generate-report-from-sheet`](https://mcpservers.org/agent-skills/googleworkspace/recipe-generate-report-from-sheet) — board memo
- [`recipe-create-presentation`](https://mcpservers.org/agent-skills/googleworkspace/recipe-create-presentation) — slides
- Anthropic [`pdf`](https://github.com/anthropics/skills) skill — extract з contracts
- [`gws-drive`](https://mcpservers.org/agent-skills/googleworkspace/gws-drive) — share з board.

</v-clicks>

</div>

</div>

---
class: "!bg-white"
---

# Document skills як back-office automation

<div class="grid grid-cols-5 gap-3 mt-6 text-center text-xs">

<div class="border border-slate-200 rounded p-3">
  <div class="text-lg font-semibold">PDF</div>
  <div class="mt-2 text-slate-500">Anthropic <code>pdf</code></div>
</div>

<div class="border border-slate-200 rounded p-3">
  <div class="text-lg font-semibold">XLSX</div>
  <div class="mt-2 text-slate-500">Anthropic <code>xlsx</code></div>
</div>

<div class="border border-slate-200 rounded p-3">
  <div class="text-lg font-semibold">PPTX</div>
  <div class="mt-2 text-slate-500">Anthropic <code>pptx</code></div>
</div>

<div class="border border-slate-200 rounded p-3">
  <div class="text-lg font-semibold">DOCX</div>
  <div class="mt-2 text-slate-500">Anthropic <code>docx</code></div>
</div>

<div class="border border-teal-200 rounded p-3 bg-teal-50/30">
  <div class="text-lg font-semibold">GWS</div>
  <div class="mt-2 text-slate-500">Google Workspace skills</div>
</div>

</div>

<v-click>

<div class="mt-8 p-4 border-l-4 border-teal-600 bg-teal-50/40">

[Anthropic skills repo](https://github.com/anthropics/skills) + [Google Workspace
Skills](https://mcpservers.org/agent-skills/author/google) — два комплементарні
back-office стеки.

</div>

</v-click>

---
class: "!bg-white"
---

# Інші платформи з real skills

<div class="grid grid-cols-2 gap-x-8 gap-y-3 mt-4 text-sm">

<div><strong>[Anthropic](https://github.com/anthropics/skills)</strong> — `docx`, `pdf`, `pptx`, `xlsx`, `internal-comms`</div>
<div><strong>[Notion](https://www.notion.so/skills)</strong> — Meeting Intelligence, Research, Knowledge Capture</div>
<div><strong>[Google Workspace](https://mcpservers.org/agent-skills/author/google)</strong> — Gmail, Calendar, Docs, Sheets, Slides, Tasks</div>
<div><strong>[MCP Servers](https://mcpservers.org/agent-skills)</strong> — каталог 100+ skills різних авторів</div>
<div><strong>Atlassian</strong> — meeting notes → Jira issues, status report, triage</div>
<div><strong>Canva</strong> — branded deck, resize social, translate design</div>
<div><strong>Typefully</strong> — talk → LinkedIn / X / Threads / content calendar</div>
<div><strong>ElevenLabs</strong> — voice support agent, speech-to-text, text-to-speech</div>
<div><strong>Figma</strong> — product idea → design system screen</div>
<div><strong>Sentry</strong> — AI agent monitoring, traces, errors, latency.</div>

</div>

---
class: "!bg-white"
---

# Community skills: вау, але обережно

<div class="grid grid-cols-2 gap-8 mt-6">

<div>

### Ризики

<v-clicks>

- prompt injection
- tool poisoning
- небезпечні scripts
- витік даних через logs або зовнішні API
- silent behavior change.

</v-clicks>

</div>

<div>

### Правила для production

<v-clicks>

- vendor-first: Google, Anthropic, Notion для live demo
- review `SKILL.md` і `scripts/` перед install
- pin versions і releases
- provenance metadata
- least privilege для tools.

</v-clicks>

</div>

</div>

---
layout: center
class: "!bg-white"
---

# Висновок: Non-dev

<v-clicks>

- Real skills для non-dev уже існують — Google Workspace, Notion, Anthropic
- Recipes пакують операційний процес, а не лише API
- Найкраща демка — там, де агент закриває весь workflow готовими skills.

</v-clicks>
