<template>
  <div class="title-visual">
    <div class="title-visual__glow title-visual__glow--teal" />
    <div class="title-visual__glow title-visual__glow--sky" />

    <img
      src="/ai-summit-logo.png"
      alt="fwdays AI Summit"
      class="title-visual__logo"
    />

    <section class="title-visual__content">
      <div class="title-visual__copy">
        <div class="title-visual__eyebrow">fwdays AI Summit 2026</div>

        <h1>
          Agent Skills<br />
          Superpowers
        </h1>

        <div class="title-visual__subtitle">суперсили AI-агентів</div>

        <div class="title-visual__speaker">
          В'ячеслав Колдовський · SoftServe
        </div>

        <div class="title-visual__tagline">
          <span />
          <strong>skills як версійовані процеси команди</strong>
        </div>
      </div>

      <div class="title-visual__diagram" aria-hidden="true">
        <svg viewBox="0 0 420 360" class="title-visual__lines">
          <path
            d="M92 70 L210 180 L330 105 M126 285 L210 180 L300 312"
            fill="none"
            stroke="#1aa39a"
            stroke-width="2"
            stroke-dasharray="8 8"
            opacity="0.55"
          />
        </svg>

        <div class="title-visual__agent">Agent</div>
        <div class="title-visual__skill title-visual__skill--review">
          <small>Skill</small>
          <strong>Review</strong>
        </div>
        <div class="title-visual__skill title-visual__skill--rag">
          <small>Skill</small>
          <strong>RAG Eval</strong>
        </div>
        <div class="title-visual__skill title-visual__skill--docs">
          <small>Skill</small>
          <strong>Docs</strong>
        </div>
        <div class="title-visual__skill title-visual__skill--workflow">
          <small>Skill</small>
          <strong>Workflow</strong>
        </div>
      </div>
    </section>
  </div>
</template>

<style scoped>
.title-visual {
  position: relative;
  width: 100%;
  height: 100%;
  overflow: hidden;
  color: #0f172a;
}

.title-visual__glow {
  position: absolute;
  border-radius: 9999px;
  filter: blur(48px);
  pointer-events: none;
}

.title-visual__glow--teal {
  top: 0;
  right: 0;
  width: 12rem;
  height: 12rem;
  background: rgba(204, 251, 241, 0.7);
}

.title-visual__glow--sky {
  left: 2rem;
  bottom: 2rem;
  width: 9rem;
  height: 9rem;
  background: rgba(224, 242, 254, 0.8);
}

.title-visual__logo {
  position: absolute;
  top: 2rem;
  right: 2.5rem;
  height: 5rem;
  width: auto;
}

.title-visual__content {
  position: relative;
  z-index: 1;
  display: grid;
  grid-template-columns: 1.1fr 0.9fr;
  align-items: center;
  gap: 2.5rem;
  height: 100%;
}

.title-visual__copy {
  text-align: left;
}

.title-visual__eyebrow {
  display: inline-flex;
  align-items: center;
  padding: 0.4rem 1rem;
  border: 1px solid #99f6e4;
  border-radius: 9999px;
  background: #f0fdfa;
  color: #0f766e;
  font-size: 0.9rem;
  font-weight: 700;
}

.title-visual h1 {
  margin: 1.2rem 0 0;
  color: #020617;
  font-size: 3.25rem;
  line-height: 1.06;
  font-weight: 800;
  letter-spacing: -0.04em;
}

.title-visual__subtitle {
  margin-top: 1.25rem;
  color: #0f766e;
  font-size: 1.55rem;
  font-weight: 700;
}

.title-visual__speaker {
  margin-top: 2rem;
  color: #475569;
  font-size: 1.1rem;
}

.title-visual__tagline {
  display: flex;
  align-items: center;
  gap: 0.8rem;
  margin-top: 2.5rem;
  color: #64748b;
  font-size: 0.95rem;
}

.title-visual__tagline span {
  width: 3.5rem;
  height: 1px;
  background: #1aa39a;
}

.title-visual__tagline strong {
  font-weight: 600;
}

.title-visual__diagram {
  position: relative;
  height: 360px;
}

.title-visual__lines {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
}

.title-visual__agent,
.title-visual__skill {
  position: absolute;
  background: #ffffff;
  box-shadow: 0 18px 45px rgba(15, 23, 42, 0.12);
}

.title-visual__agent {
  top: 50%;
  left: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 7rem;
  height: 7rem;
  border: 2px solid #5eead4;
  border-radius: 9999px;
  transform: translate(-50%, -50%);
  color: #0f766e;
  font-weight: 800;
}

.title-visual__skill {
  min-width: 8.5rem;
  padding: 0.95rem 1.15rem;
  border: 1px solid #e2e8f0;
  border-radius: 0.9rem;
}

.title-visual__skill small {
  display: block;
  color: #94a3b8;
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.title-visual__skill strong {
  display: block;
  margin-top: 0.2rem;
  font-size: 1rem;
}

.title-visual__skill--review {
  top: 2rem;
  left: 0;
}

.title-visual__skill--rag {
  top: 5rem;
  right: 0.5rem;
}

.title-visual__skill--docs {
  left: 2rem;
  bottom: 4rem;
}

.title-visual__skill--workflow {
  right: 4rem;
  bottom: 1.5rem;
}
</style>
