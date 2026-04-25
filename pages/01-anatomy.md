---
layout: section
class: "!bg-white !text-slate-900"
---

# Анатомія Agent Skill

Як запакувати поведінку агента у повторюваний процес

---
class: "!bg-white"
---

# Skill — це папка з контрактом

<div class="grid grid-cols-2 gap-8 mt-6">

<div>

```text
brownfield-repo-surgeon/
├── SKILL.md
├── references/
│   ├── architecture-rules.md
│   └── team-gotchas.md
├── scripts/
│   ├── repo-map.py
│   └── risk-scan.py
└── assets/
    └── review-template.md
```

</div>

<div class="text-base">

<v-clicks>

- `SKILL.md` описує, коли і як використовувати skill
- `references/` зберігає доменні правила і приклади
- `scripts/` дає агенту надійні інструменти замість вгадування
- `assets/` містить шаблони, рубрики, seed-файли.

</v-clicks>

</div>

</div>

---
class: "!bg-white"
---

# Реальний `SKILL.md`: `gws-workflow-meeting-prep`

```md
---
name: gws-workflow-meeting-prep
description: Prepare for your next meeting — agenda, attendees,
  and linked docs. Use when the user asks to get ready for a
  meeting, build a pre-read, or pull context before a call.
---

## Steps

1. Read upcoming Google Calendar events.
2. Resolve attendees via Google People.
3. Fetch linked Google Docs and Drive files.
4. Produce agenda + pre-read summary.
```

<v-click>

<div class="mt-5 text-teal-700">

Це справжній skill із Google Workspace Skills Library
([mcpservers.org/agent-skills/googleworkspace/gws-workflow-meeting-prep](https://mcpservers.org/agent-skills/googleworkspace/gws-workflow-meeting-prep)). Поле `description`
вирішує, коли агент згадає про skill.

</div>

</v-click>

---
class: "!bg-white"
---

# Три типи реальних skills

<div class="grid grid-cols-3 gap-4 mt-5 text-sm">

<div class="border border-slate-200 rounded p-4">

### Primitives

- атомарні дії
- 1:1 з API
- [`gws-gmail`](https://mcpservers.org/agent-skills/googleworkspace/gws-gmail), [`gws-calendar`](https://mcpservers.org/agent-skills/googleworkspace/gws-calendar), [`gws-docs`](https://mcpservers.org/agent-skills/googleworkspace/gws-docs)
- "send email", "create event".

</div>

<div class="border border-slate-200 rounded p-4">

### Workflows

- багатокрокові процеси
- комбінують primitives
- [`gws-workflow-meeting-prep`](https://mcpservers.org/agent-skills/googleworkspace/gws-workflow-meeting-prep), [`gws-workflow-standup-report`](https://mcpservers.org/agent-skills/googleworkspace/gws-workflow-standup-report)
- "prepare for next meeting".

</div>

<div class="border border-teal-200 rounded p-4 bg-teal-50/30">

### Personas і recipes

- роль або готовий playbook
- [`persona-exec-assistant`](https://mcpservers.org/agent-skills/googleworkspace/persona-exec-assistant), [`recipe-create-presentation`](https://mcpservers.org/agent-skills/googleworkspace/recipe-create-presentation)
- "поводься як виконавчий асистент".

</div>

</div>

---
class: "!bg-white"
---

# Progressive disclosure

```mermaid
graph LR
  UserTask["Користувач дає задачу"] --> SkillIndex["Агент бачить name<br/>і description"]
  SkillIndex --> Decision{"Skill доречний?"}
  Decision -->|"так"| ReadSkill["Читає SKILL.md"]
  Decision -->|"ні"| NormalFlow["Працює без skill"]
  ReadSkill --> NeedMore{"Потрібні ресурси?"}
  NeedMore -->|"так"| LoadRefs["Читає references<br/>або запускає scripts"]
  NeedMore -->|"ні"| Execute["Виконує workflow"]
  LoadRefs --> Execute
  Execute --> Result["Результат"]
```

<div class="mt-5 text-sm text-slate-600">

Skill не завантажує весь контекст наперед. Він підтягує тільки те, що потрібно
для конкретної задачі.

</div>

---
class: "!bg-white"
---

# Екосистема вже існує

<div class="grid grid-cols-3 gap-4 mt-5 text-sm">

<div class="border border-slate-200 rounded p-4">

### Стандарти

- [agentskills.io](https://agentskills.io)
- Open Agent Skills
- сумісність між hosts.

</div>

<div class="border border-teal-200 rounded p-4 bg-teal-50/30">

### Vendor skills

- [Anthropic official skills](https://github.com/anthropics/skills)
- [Notion Skills](https://www.notion.so/skills)
- [Google Workspace Skills](https://mcpservers.org/agent-skills/author/google) — Gmail, Calendar, Docs, Drive, Sheets, Slides, Tasks
- GitHub `gh skill`.

</div>

<div class="border border-slate-200 rounded p-4">

### Каталоги

- [MCP Servers Agent Skills](https://mcpservers.org/agent-skills) — 100+ skills у одному index
- [officialskills.sh](https://officialskills.sh)
- [skills.sh](https://skills.sh)
- [smithery.ai/skills](https://smithery.ai/skills)
- curated GitHub lists.

</div>

</div>

<v-click>

<div class="mt-6 p-4 border-l-4 border-teal-600 bg-teal-50/40">

Впевнено краще брати vendor або official skills (Google, Anthropic, Notion), а
community skills — тільки після review.

</div>

</v-click>

---
class: "!bg-white"
---

# Skill, prompt, rule, MCP — різні речі

| Механізм | Для чого                          | Приклад                             |
| -------- | --------------------------------- | ----------------------------------- |
| Prompt   | одноразова задача                 | "Напиши summary"                    |
| Rule     | постійне обмеження                | "Не логуй PII"                      |
| MCP      | доступ до зовнішнього інструмента | Notion, Jira, Figma, GitHub         |
| Skill    | повторюваний workflow             | "Зроби PR review як staff engineer" |

<v-click>

<div class="mt-6 text-xl text-center text-teal-700">

Skill поєднує інструкцію, контекст і інструменти у версійований процес.

</div>

</v-click>

---
layout: center
class: "!bg-white"
---

# Висновок: Anatomy

<v-clicks>

- Agent Skill — це не магія, а структура
- Найкращі skills пакують те, чого агент не знає без вашої команди
- Справжня цінність — у повторюваності, версіонуванні та композиції.

</v-clicks>
