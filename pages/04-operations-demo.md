---
layout: section
class: "!bg-white !text-slate-900"
---

# Conference Operations Agent

Один агент + кілька skills = операційний співробітник

---
class: "!bg-white"
---

# Сюжет для live demo

<div class="mt-6 text-xl leading-relaxed">

Конференція закінчилась. У нас є хаотичний пакет артефактів:

</div>

<div class="grid grid-cols-5 gap-3 mt-8 text-center text-sm">

<div class="border border-slate-200 rounded p-3">transcript доповіді</div>
<div class="border border-slate-200 rounded p-3">CSV з лідами</div>
<div class="border border-slate-200 rounded p-3">PDF договору</div>
<div class="border border-slate-200 rounded p-3">чернетка поста</div>
<div class="border border-slate-200 rounded p-3">brand guide</div>

</div>

<v-click>

<div class="mt-10 text-center text-2xl text-teal-700">

Задача: за 5-7 хвилин перетворити хаос у follow-up кампанію.

</div>

</v-click>

---
class: "!bg-white"
---

# Skills stack

<div class="grid grid-cols-3 gap-4 mt-6 text-sm">

<div class="border border-slate-200 rounded p-4">

### Knowledge

- `notion-meeting-intelligence`
- `notion-knowledge-capture`
- research documentation.

</div>

<div class="border border-slate-200 rounded p-4">

### Content

- `internal-comms`
- `typefully`
- `canva-branded-presentation`
- brand guidelines.

</div>

<div class="border border-slate-200 rounded p-4">

### Operations

- `xlsx`
- `pdf`
- `pptx`
- `persona-exec-assistant`.

</div>

</div>

---
class: "!bg-white"
---

# Як skills працюють разом

```mermaid
graph LR
  Inputs["Нотатки, ліди,<br/>PDF, transcript"] --> Agent["Conference<br/>Operations Agent"]
  Agent --> Knowledge["Knowledge<br/>skills"]
  Agent --> Content["Content<br/>skills"]
  Agent --> Ops["Operations<br/>skills"]
  Knowledge --> Recap["Notion recap"]
  Content --> Campaign["LinkedIn, X,<br/>newsletter"]
  Ops --> Scoring["Lead scoring<br/>і board notes"]
  Recap --> Output["Follow-up package"]
  Campaign --> Output
  Scoring --> Output
```

<v-click>

<div class="mt-5 text-center text-slate-600">

Ключове: агент сам обирає, яку навичку застосувати на кожному кроці.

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

- lead scoring в Excel
- follow-up email для кожного сегмента
- objections summary
- next steps для CRM.

</v-clicks>

</div>

<div class="border border-slate-200 rounded p-4">

### Для marketing

<v-clicks>

- LinkedIn post
- X thread
- newsletter intro
- branded mini-deck.

</v-clicks>

</div>

<div class="border border-slate-200 rounded p-4">

### Для leadership

<v-clicks>

- executive update
- lessons learned
- sponsor summary
- ROI hypothesis.

</v-clicks>

</div>

<div class="border border-slate-200 rounded p-4">

### Для knowledge base

<v-clicks>

- Notion recap
- decision log
- reusable checklist
- content backlog.

</v-clicks>

</div>

</div>

---
class: "!bg-white"
---

# До / після

| Без skills                      | Зі skills                                    |
| ------------------------------- | -------------------------------------------- |
| Агент чекає точних інструкцій   | Агент знає workflow                          |
| Кожен артефакт робиться окремо  | Артефакти збираються у пакет                 |
| Результат залежить від prompt-у | Результат залежить від версійованого процесу |
| Важко повторити наступного разу | Команда повторює один і той самий playbook   |

<v-click>

<div class="mt-8 text-center text-xl text-teal-700">

Це і є Agent Skills Superpowers: навички складаються у роботу.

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

Ми питаємо: "яку навичку треба дати агенту?"

</div>

</v-click>
