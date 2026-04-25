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

# Мінімальний `SKILL.md`

```md
---
name: staff-pr-review
description: Reviews pull requests for security, reliability, API compatibility,
  observability, migrations, and team-specific engineering standards. Use when
  reviewing PRs, diffs, patches, or merge requests.
---

## Review priorities

1. Block security and data-loss risks.
2. Check backward compatibility for public APIs.
3. Verify migrations and rollback path.
4. Require tests for changed behavior.
5. Prefer small, actionable comments.
```

<v-click>

<div class="mt-5 text-teal-700">

Найважливіше поле — `description`: саме воно вирішує, коли агент згадає про skill.

</div>

</v-click>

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

- agentskills.io
- Open Agent Skills
- сумісність між hosts.

</div>

<div class="border border-slate-200 rounded p-4">

### Vendor skills

- Anthropic official skills
- Notion Skills
- Codex Skills
- GitHub `gh skill`.

</div>

<div class="border border-slate-200 rounded p-4">

### Каталоги

- [officialskills.sh](https://officialskills.sh)
- [skills.sh](https://skills.sh)
- [smithery.ai/skills](https://smithery.ai/skills)
- MCP Servers Skills Library
- curated GitHub lists
- `npx skills`.

</div>

</div>

<v-click>

<div class="mt-6 p-4 border-l-4 border-teal-600 bg-teal-50/40">

Впевнено краще брати vendor або official skills, а community skills — тільки
після review.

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
