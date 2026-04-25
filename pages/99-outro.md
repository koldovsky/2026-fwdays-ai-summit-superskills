---
layout: center
class: "!bg-white"
---

# Головна теза

<div class="mt-6 text-xl leading-relaxed">

Agent Skills перетворюють **одноразовий хороший prompt** на повторюваний,
версійований і командний процес.

</div>

<v-click>

<div class="mt-6 text-lg text-slate-700">

Не починайте з blank skill — починайте з існуючих vendor / community skills.
Custom skills додавайте лише там, де процес вашої команди унікальний.

</div>

</v-click>

---
layout: center
class: "!bg-white"
---

# Програмуйте skills, не features

<div class="mt-6 text-xl leading-relaxed max-w-4xl mx-auto">

NanoClaw — лайтова альтернатива OpenClaw на Anthropic Claude Agent SDK.
Продукт із 28k зірок, який доводить тезу до архітектурного принципу.

</div>

<v-clicks>

<div class="mt-6 text-lg text-slate-700 max-w-4xl mx-auto">

Trunk залишається мінімальним: реєстр (registry) і інфраструктура.

</div>

<div class="text-lg text-slate-700 max-w-4xl mx-auto">

Канали (Telegram, Slack, Discord) і провайдери (Codex, Ollama) — це skills,
які користувач ставить командою `/add-<name>` у власний fork.

</div>

<div class="text-lg text-teal-700 max-w-4xl mx-auto">

Не додавайте features у ядро. Додавайте skills — і кожен fork залишається
рівно настільки великим, скільки користувачу треба.

</div>

</v-clicks>

---
class: "!bg-white"
---

# NanoClaw pattern для skill-native продуктів

```mermaid
graph LR
  Trunk["Мінімальний trunk<br/>(registry + infra)"] --> Skill["/add-channel<br/>/add-provider<br/>/customize"]
  Skill --> Fork["Ваш fork<br/>(тільки потрібні модулі)"]
  Fork --> Agent["Агент із потрібними<br/>capabilities"]
  Agent -->|"описав проблему в чаті"| Claude["Claude Code<br/>модифікує код fork-у"]
  Claude --> Fork
```

<div class="grid grid-cols-3 gap-4 mt-6 text-sm">

<div class="border border-slate-200 rounded p-3">

**Small enough to understand**

Один процес, кілька файлів — Claude Code може провести по всьому коду.

</div>

<div class="border border-slate-200 rounded p-3">

**Skills over features**

Trunk — це реєстр. Усі channels і providers живуть на skill-гілках.

</div>

<div class="border border-teal-200 rounded p-3 bg-teal-50/30">

**Customization = code changes**

Замість config sprawl — Claude Code міняє ваш fork під ваш кейс.

</div>

</div>

---
layout: center
class: "!bg-white"
---

# З чого почати — реальні skills

<div class="mt-6 grid grid-cols-2 gap-4 max-w-3xl mx-auto text-left text-sm">

<div class="border border-teal-200 rounded p-4 bg-teal-50/30">

### Vendor catalogs

- [Google Workspace Skills](https://mcpservers.org/agent-skills/author/google) — Gmail, Calendar, Docs, Drive, Sheets, Slides, Tasks
- [Anthropic skills](https://github.com/anthropics/skills) — `pdf`, `docx`, `pptx`, `xlsx`, `internal-comms`
- [Notion Skills](https://www.notion.so/skills) — Meeting Intelligence, Knowledge Capture.

</div>

<div class="border border-slate-200 rounded p-4">

### Coding methodology

- [obra/superpowers](https://github.com/obra/superpowers) — skills як обов'язкові workflows
- [agentskills.io](https://agentskills.io) — стандарт `SKILL.md`
- [MCP Servers Skills](https://mcpservers.org/agent-skills) — каталог 100+ skills
- [qwibitai/nanoclaw](https://github.com/qwibitai/nanoclaw) — skill-native продукт як приклад патерну.

</div>

<div class="border border-slate-200 rounded p-4 col-span-2">

### Ці слайди

[koldovsky.github.io/2026-fwdays-ai-summit-superskills](https://koldovsky.github.io/2026-fwdays-ai-summit-superskills/) — усі лінки клікабельні.

</div>

</div>

---
layout: center
class: "!bg-white"
---

# Дякую!

<div class="mt-6 text-lg">

В'ячеслав Колдовський · SoftServe

</div>

<div class="mt-10 grid grid-cols-2 gap-6 max-w-2xl mx-auto text-left text-base">

<div class="border border-slate-200 rounded p-4">

**Контакти**

- LinkedIn: [koldovsky](https://www.linkedin.com/in/koldovsky/)
- Telegram: [@programmingmentor](https://t.me/programmingmentor)
- YouTube: [@programmingmentorua](https://www.youtube.com/@programmingmentorua)

</div>

<div class="border border-slate-200 rounded p-4">

**Глибше у темі**

3-денний курс із усіма прикладами і воркшопами:

[https://fwdays.com/event/rules-ide-course](https://fwdays.com/event/rules-ide-course)

</div>

</div>

<div class="mt-8 flex flex-col items-center gap-2">
  <a
    href="https://koldovsky.github.io/2026-fwdays-ai-summit-superskills/"
    target="_blank"
    rel="noopener"
    class="block p-2 bg-white border border-slate-200 rounded hover:border-teal-600 transition"
    title="Відкрити слайди в браузері"
  >
    <img src="/qr-deck.svg" alt="QR-код зі слайдами" class="w-32 h-32 block" />
  </a>
  <div class="text-xs text-slate-500">Слайди · скануй або тапни</div>
</div>
