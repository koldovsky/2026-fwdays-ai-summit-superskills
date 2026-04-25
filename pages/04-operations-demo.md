---
layout: section
class: "!bg-white !text-slate-900"
---

# Conference Operations Agent

Один агент + Google Workspace skills = операційний співробітник

---
class: "!bg-white"
---

# Сюжет для live demo

<div class="mt-6 text-xl leading-relaxed">

Конференція закінчилась. У нас є хаотичний пакет артефактів у Drive і Gmail:

</div>

<div class="grid grid-cols-5 gap-3 mt-8 text-center text-sm">

<div class="border border-slate-200 rounded p-3">transcript у Doc</div>
<div class="border border-slate-200 rounded p-3">Sheet з лідами</div>
<div class="border border-slate-200 rounded p-3">PDF договору</div>
<div class="border border-slate-200 rounded p-3">чернетка email</div>
<div class="border border-slate-200 rounded p-3">brand guide</div>

</div>

<v-click>

<div class="mt-10 text-center text-2xl text-teal-700">

Задача: за 5-7 хвилин перетворити Drive хаос у follow-up кампанію.

</div>

</v-click>

---
class: "!bg-white"
---

# Skills stack — реальні Google Workspace skills

<div class="grid grid-cols-2 gap-4 mt-5 text-sm">

<div class="border border-slate-200 rounded p-4">

### Input / triage

- [`gws-gmail-triage`](https://mcpservers.org/agent-skills/googleworkspace/gws-gmail-triage)
- [`gws-drive`](https://mcpservers.org/agent-skills/googleworkspace/gws-drive)
- [`gws-docs`](https://mcpservers.org/agent-skills/googleworkspace/gws-docs).

</div>

<div class="border border-slate-200 rounded p-4">

### Meeting / follow-up

- [`gws-workflow-meeting-prep`](https://mcpservers.org/agent-skills/googleworkspace/gws-workflow-meeting-prep)
- [`gws-workflow-email-to-task`](https://mcpservers.org/agent-skills/googleworkspace/gws-workflow-email-to-task)
- [`persona-event-coordinator`](https://mcpservers.org/agent-skills/googleworkspace/persona-event-coordinator).

</div>

<div class="border border-slate-200 rounded p-4">

### Docs / reporting

- [`gws-sheets`](https://mcpservers.org/agent-skills/googleworkspace/gws-sheets) — lead scoring
- [`gws-slides`](https://mcpservers.org/agent-skills/googleworkspace/gws-slides) — recap deck
- [`gws-tasks`](https://mcpservers.org/agent-skills/googleworkspace/gws-tasks).

</div>

<div class="border border-teal-200 rounded p-4 bg-teal-50/30">

### Recipes (готові playbooks)

- [`recipe-generate-report-from-sheet`](https://mcpservers.org/agent-skills/googleworkspace/recipe-generate-report-from-sheet)
- [`recipe-create-presentation`](https://mcpservers.org/agent-skills/googleworkspace/recipe-create-presentation)
- [`recipe-send-team-announcement`](https://mcpservers.org/agent-skills/googleworkspace/recipe-send-team-announcement)
- [`recipe-share-event-materials`](https://mcpservers.org/agent-skills/googleworkspace/recipe-share-event-materials).

</div>

</div>

---
class: "!bg-white"
---

# Як skills працюють разом

```mermaid
graph LR
  Inputs["Drive файли,<br/>Gmail, Sheets"] --> Triage["gws-gmail-triage<br/>+ gws-drive"]
  Triage --> Agent["Conference Ops<br/>Agent"]
  Agent --> Sheet["gws-sheets<br/>lead scoring"]
  Agent --> Report["recipe-generate-<br/>report-from-sheet"]
  Agent --> Slides["recipe-create-<br/>presentation"]
  Agent --> Announce["recipe-send-<br/>team-announcement"]
  Agent --> Tasks["gws-workflow-<br/>email-to-task"]
  Sheet --> Output["Follow-up<br/>package"]
  Report --> Output
  Slides --> Output
  Announce --> Output
  Tasks --> Output
```

<v-click>

<div class="mt-5 text-center text-slate-600">

Ключове: агент сам обирає, який real skill застосувати на кожному кроці.

</div>

</v-click>

---
class: "!bg-white"
---

# Live demo prompt

<div class="mt-5 text-base text-slate-600">

Один промпт зі сцени. Агент сам підтягує потрібні Google Workspace skills.

</div>

```text
Я Conference Ops. Усі матеріали fwdays AI Summit 2026
лежать у Drive у папці "fwdays-2026". Мейли з лідами в
Gmail з тегом "fwdays". Brand guidelines у Doc
"fwdays-brand".

Зроби:
1) lead scoring у Sheets з джерела "fwdays-leads".
2) board memo з топ-5 інсайтами для leadership.
3) 8-slide recap deck з brand styling.
4) team announcement у Gmail + Calendar.
5) follow-up tasks для sales з owners і due dates.
```

<v-click>

<div class="mt-4 text-sm text-teal-700">

Очікуваний output: посилання на Sheet, Doc-memo, Slides deck, відправлений
email і список Tasks — усе в одному thread.

</div>

</v-click>

---
class: "!bg-white"
---

# Output за одну сесію

<div class="grid grid-cols-2 gap-6 mt-6 text-sm">

<div class="border border-slate-200 rounded p-4">

### Для sales

<v-clicks>

- lead scoring у Sheet
- follow-up Gmail draft
- objections summary в Doc
- next steps як Google Tasks.

</v-clicks>

</div>

<div class="border border-slate-200 rounded p-4">

### Для marketing

<v-clicks>

- recap Slides deck
- LinkedIn / X post draft
- newsletter intro в Doc
- shared Drive folder.

</v-clicks>

</div>

<div class="border border-slate-200 rounded p-4">

### Для leadership

<v-clicks>

- board memo в Doc
- KPI Sheet
- sponsor summary
- ROI hypothesis.

</v-clicks>

</div>

<div class="border border-slate-200 rounded p-4">

### Для knowledge base

<v-clicks>

- decision log у Doc
- reusable checklist
- content backlog
- linked Drive assets.

</v-clicks>

</div>

</div>

---
class: "!bg-white"
---

# До / після

| Без skills                      | З Google Workspace skills                  |
| ------------------------------- | ------------------------------------------ |
| Агент чекає точних інструкцій   | Агент знає workflow з vendor skill         |
| Кожен артефакт робиться окремо  | Recipes збирають артефакти у пакет         |
| Результат залежить від prompt-у | Результат залежить від versioned skill     |
| Важко повторити наступного разу | Команда повторює один playbook у Workspace |

<v-click>

<div class="mt-8 text-center text-xl text-teal-700">

Це і є Agent Skills Superpowers: real skills складаються у real-world роботу.

</div>

</v-click>

---
layout: center
class: "!bg-white"
---

# Головний shift

<div class="mt-6 text-2xl leading-relaxed">

Ми більше не питаємо:

<span class="text-slate-500">"який prompt написати?"</span>

</div>

<v-click>

<div class="mt-8 text-3xl text-teal-700 leading-relaxed">

Ми питаємо: "який real skill дати агенту?"

</div>

</v-click>
