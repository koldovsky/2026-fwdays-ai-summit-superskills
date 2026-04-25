---
layout: image-left
image: /vyacheslav-koldovskyy.png
class: "!bg-white"
---

# В'ячеслав Колдовський

- Ph.D, доцент, 20+ років в IT
- Competence Manager, SoftServe
- Certified Google Cloud Professional Architect
- Certified NVIDIA Generative AI with LLMs
- Керівник Центру генеративного та агентського AI в IT STEP University
- YouTube: [@programmingmentorua](https://www.youtube.com/@programmingmentorua)
- Telegram: [@programmingmentor](https://t.me/programmingmentor)
- LinkedIn: [koldovsky](https://www.linkedin.com/in/koldovsky/).

---
layout: center
class: "!bg-white"
---

# Пам'ятаєте Матрицю?

<div class="mt-6 text-xl leading-relaxed">

Нео не тренував Кунг-фу роками.

Йому просто **завантажили навичку**.

</div>

<v-click>

<div class="mt-10 text-2xl text-teal-700">

З людьми це поки не працює. З AI-агентами — вже так.

</div>

</v-click>

---
class: "!bg-white"
---

# Що таке Agent Skill?

<div class="mt-6 text-xl leading-relaxed">

**Agent Skill** — це модульний блок поведінки агента: інструкція, сценарій,
ресурси або скрипти, які агент може викликати у потрібний момент.

</div>

<v-clicks>

- проста дія: обробити текст, знайти інформацію, витягнути таблицю з PDF
- складний workflow: провести review, створити board pack, оцінити RAG-якість
- командна експертиза: правила, gotchas, чеклисти, стиль комунікації
- переносний процес: папка з `SKILL.md`, `scripts/`, `references/`, `assets/`.

</v-clicks>

---
class: "!bg-white"
---

# Це не просто "кращий промпт"

<div class="grid grid-cols-2 gap-8 mt-6 text-base">

<div class="border border-slate-200 rounded p-5">

### Prompt

<v-clicks>

- одноразова інструкція
- залежить від пам'яті автора
- складно версіонувати
- важко повторити однаково.

</v-clicks>

</div>

<div class="border border-teal-200 rounded p-5 bg-teal-50/30">

### Skill

<v-clicks>

- повторюваний процес
- живе в репозиторії
- може мати скрипти і приклади
- комбінується з іншими skills.

</v-clicks>

</div>

</div>

---
layout: center
class: "!bg-white"
---

# Суперсила з'являється у зв'язці

```mermaid
graph LR
  Task["Задача з реального світу"] --> Agent["AI-агент"]
  Agent --> SkillA["Skill: аналіз"]
  Agent --> SkillB["Skill: документи"]
  Agent --> SkillC["Skill: комунікація"]
  SkillA --> Result["Результат"]
  SkillB --> Result
  SkillC --> Result
```

<v-click>

<div class="mt-6 text-xl text-center text-teal-700">

Ми програмуємо агента не тільки кодом, а набором навичок.

</div>

</v-click>

---
layout: center
class: "!bg-white"
---

# Сьогодні

<div class="grid grid-cols-4 gap-4 mt-8 text-center text-sm">

<div class="border border-slate-200 rounded p-4">
  <div class="text-xl font-semibold text-slate-700">Анатомія</div>
  <div class="mt-3 text-slate-500">з чого складається skill</div>
</div>

<div class="border border-slate-200 rounded p-4">
  <div class="text-xl font-semibold text-slate-700">3 dev кейси</div>
  <div class="mt-3 text-slate-500">код, review, RAG quality</div>
</div>

<div class="border border-slate-200 rounded p-4">
  <div class="text-xl font-semibold text-slate-700">2 non-dev кейси</div>
  <div class="mt-3 text-slate-500">менеджмент і board pack</div>
</div>

<div class="border border-slate-200 rounded p-4">
  <div class="text-xl font-semibold text-slate-700">Demo stack</div>
  <div class="mt-3 text-slate-500">Conference Operations Agent</div>
</div>

</div>
