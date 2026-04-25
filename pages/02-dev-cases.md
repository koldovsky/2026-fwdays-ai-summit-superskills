---
layout: section
class: "!bg-white !text-slate-900"
transition: slide-left
---

# Dev кейси

Skill як інженерний процес, а не одноразовий prompt

---
class: "!bg-white"
---

# Реальний приклад: Superpowers

<div class="mt-5 text-xl leading-relaxed">

[obra/superpowers](https://github.com/obra/superpowers) — публічний framework і
методологія для coding agents, побудована на композиції skills.

</div>

<div class="grid grid-cols-2 gap-8 mt-6 text-sm">

<div class="border border-slate-200 rounded p-4">

### Що показує repo

<v-clicks>

- skills як обов'язкові workflows, а не поради
- brainstorming перед coding
- writing plans перед execution
- TDD, review, systematic debugging.

</v-clicks>

</div>

<div class="border border-teal-200 rounded p-4 bg-teal-50/30">

### Чому це важливо

<v-clicks>

- skill може бути методологією розробки
- agent behavior стає повторюваним
- skills працюють між різними coding agents
- це хороший public reference для залу.

</v-clicks>

</div>

</div>

---
class: "!bg-white"
---

# Case 1: Brownfield Repo Surgeon

<div class="grid grid-cols-2 gap-8 mt-6">

<div>

### Демонстрація

<v-clicks>

- messy legacy repo
- без skill агент дає generic план
- зі skill будує repo map
- знаходить risky modules і team gotchas
- робить маленький PR з regression tests.

</v-clicks>

</div>

<div class="border border-slate-200 rounded p-4 text-sm">

### Що всередині skill

```text
brownfield-repo-surgeon/
├── SKILL.md
├── references/team-gotchas.md
├── references/architecture-rules.md
└── scripts/
    ├── repo-map.py
    └── risk-scan.py
```

</div>

</div>

<v-click>

<div class="mt-6 text-center text-teal-700">

Вау-ефект: AI перестає бути "coder-ом" і стає teammate-ом, який знає контекст.

</div>

</v-click>

---
class: "!bg-white"
---

# Brownfield gotchas як знання команди

```md
## Brownfield rules

- Do not perform broad rewrites unless explicitly requested.
- Preserve public API compatibility.
- If a file has no tests, add characterization tests before refactoring.

## Gotchas

- Billing uses cents, not decimal currency.
- User deletion is soft-delete only.
- Legacy API returns HTTP 200 with error payloads for validation failures.
- Feature flags must default to disabled in production.
```

<div class="mt-5 text-slate-600">

Це не "контекст для одного чату". Це operational knowledge, який живе поруч із кодом.

</div>

---
class: "!bg-white"
---

# Case 2: PR Review як Staff Engineer

<div class="grid grid-cols-2 gap-8 mt-5 text-sm">

<div class="border border-slate-200 rounded p-4">

### Типовий LLM-review

<v-clicks>

- багато ввічливих загальних порад
- мало блокерів
- не знає local invariants
- часто закінчується "LGTM with suggestions".

</v-clicks>

</div>

<div class="border border-teal-200 rounded p-4 bg-teal-50/30">

### Staff PR Review skill

<v-clicks>

- security і data-loss risks
- API compatibility
- migrations і rollback path
- observability, PII, audit logs
- missing tests і suggested patch.

</v-clicks>

</div>

</div>

---
class: "!bg-white"
---

# Structured review output

<div class="grid grid-cols-3 gap-4 mt-6 text-sm">

<div class="border border-red-200 rounded p-4">

### Blocker

SQL-запит будується через string interpolation. Це injection-ризик для customer
search endpoint.

</div>

<div class="border border-yellow-200 rounded p-4">

### Major

Зміна поля `user_id` на `uid` ламає downstream analytics consumers без migration
window.

</div>

<div class="border border-slate-200 rounded p-4">

### Missing tests

Немає regression test для soft-deleted users і legacy `200 + error payload`.

</div>

</div>

<v-click>

<div class="mt-6 text-center text-teal-700">

Skill робить review повторюваним чеклистом, а не настроєм конкретного reviewer-а.

</div>

</v-click>

---
class: "!bg-white"
---

# Case 3: RAG Quality Gate

<div class="grid grid-cols-2 gap-8 mt-6">

<div>

### Workflow

<v-clicks>

- бере golden questions
- запускає eval script
- перевіряє citations і faithfulness
- класифікує failure mode
- повертає release recommendation.

</v-clicks>

</div>

<div>

### Failure taxonomy

<v-clicks>

- retrieval miss
- bad chunking
- stale source
- unsupported claim
- answer drift
- missing citation.

</v-clicks>

</div>

</div>

---
class: "!bg-white"
---

# RAG Quality Gate: результат

| Питання                   | Citation | Ризик  | Клас проблеми     | Дія           |
| ------------------------- | -------- | ------ | ----------------- | ------------- |
| Як скасувати підписку?    | часткова | medium | stale source      | оновити FAQ   |
| Який SLA для enterprise?  | немає    | high   | unsupported claim | block release |
| Де змінити invoice email? | добра    | low    | ok                | pass          |

<v-click>

<div class="mt-6 p-4 border-l-4 border-teal-600 bg-teal-50/40">

Тут skill не просто "оцінює відповідь". Він запускає quality gate перед релізом.

</div>

</v-click>

---
layout: center
class: "!bg-white"
---

# Висновок: Dev

<v-clicks>

- Brownfield Repo Surgeon пакує правила безпечної зміни коду
- Staff PR Review пакує очікування senior-reviewer-а
- RAG Quality Gate пакує release-критерії для AI-систем.

</v-clicks>
