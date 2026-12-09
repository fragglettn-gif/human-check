:root {
  --bg: #101010;
  --fg: #F5F5F5;
  --muted: rgba(245, 245, 245, 0.55);
  --line: rgba(245, 245, 245, 0.18);
  --btn-bg: #F5F5F5;
  --btn-fg: #101010;
  --glow: 233, 196, 106;
}

:root[data-theme="light"] {
  --bg: #F5F5F5;
  --fg: #101010;
  --muted: rgba(16, 16, 16, 0.55);
  --line: rgba(16, 16, 16, 0.18);
  --btn-bg: #101010;
  --btn-fg: #F5F5F5;
  --glow: 201, 151, 26;
}

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
  -webkit-tap-highlight-color: transparent;
}

html, body {
  height: 100%;
  overflow: hidden;
  overscroll-behavior: none;
  background: var(--bg);
  color: var(--fg);
}

body {
  font-family: -apple-system, BlinkMacSystemFont, "SF Pro Display", "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -webkit-user-select: none;
  user-select: none;
  transition: background-color .3s ease, color .3s ease;
}

/* ---------- Слои ---------- */

#fx {
  position: fixed;
  top: 0; left: 0;
  width: 100%; height: 100%;
  z-index: 0;
  pointer-events: none;
}

#app {
  position: fixed;
  top: 0; right: 0; bottom: 0; left: 0;
  z-index: 1;
}

#flash {
  position: fixed;
  top: 0; right: 0; bottom: 0; left: 0;
  z-index: 3;
  pointer-events: none;
  opacity: 0;
  background: radial-gradient(circle at 50% 50%, #FFFFFF 0%, #FFE9A8 35%, #FF9A3C 100%);
}

#flash.is-on { animation: flash .55s ease-out both; }

/* ---------- Экраны ---------- */

.screen {
  position: absolute;
  top: 0; right: 0; bottom: 0; left: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 24px;
  padding-top: calc(24px + env(safe-area-inset-top));
  padding-bottom: calc(24px + env(safe-area-inset-bottom));
  opacity: 0;
  visibility: hidden;
  transform: translateY(8px) scale(.98);
  transition: opacity .3s ease, transform .3s ease, visibility 0s linear .3s;
}

.screen.is-active {
  opacity: 1;
  visibility: visible;
  transform: none;
  transition-delay: 0s;
}

/* ---------- Главный экран ---------- */

.title {
  max-width: 560px;
  font-size: clamp(28px, 7.4vw, 46px);
  font-weight: 600;
  line-height: 1.15;
  letter-spacing: -0.02em;
  text-wrap: balance;
}

#form {
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.field {
  width: 100%;
  max-width: 320px;
  height: 54px;
  margin: 36px 0 18px;
  background: transparent;
  border: 0;
  border-bottom: 1px solid var(--line);
  border-radius: 0;
  outline: none;
  color: var(--fg);
  caret-color: var(--fg);
  font-family: inherit;
  font-size: 18px;
  text-align: center;
  -webkit-user-select: text;
  user-select: text;
  transition: border-color .25s ease;
}

.field::placeholder { color: var(--muted); opacity: .7; }
.field:focus { border-bottom-color: var(--fg); }
.field.nudge { animation: nudge .4s ease; }

.btn {
  -webkit-appearance: none;
  appearance: none;
  width: 100%;
  max-width: 320px;
  height: 54px;
  border: 0;
  border-radius: 999px;
  background: var(--btn-bg);
  color: var(--btn-fg);
  font-family: inherit;
  font-size: 16px;
  font-weight: 600;
  letter-spacing: .02em;
  cursor: pointer;
  transition: transform .15s ease, opacity .2s ease;
}

.btn:active { transform: scale(.97); opacity: .85; }
.btn:focus-visible { outline: 2px solid var(--fg); outline-offset: 3px; }

.btn--ghost {
  width: auto;
  height: 48px;
  padding: 0 28px;
  background: transparent;
  color: var(--fg);
  box-shadow: inset 0 0 0 1px var(--line);
  font-weight: 500;
}

/* ---------- Экран результата ---------- */

.result-title {
  font-size: clamp(40px, 12vw, 84px);
  font-weight: 700;
  line-height: 1;
  letter-spacing: .03em;
  white-space: nowrap;
}

.result-sub {
  margin-top: 18px;
  font-size: 16px;
  letter-spacing: .02em;
  color: var(--muted);
}

#screen-result .btn { margin-top: 44px; }

/* Успех: плавное появление + свечение, которое мягко затухает в конце */
#screen-result.is-active[data-result="success"] .result-title {
  animation: rise 1s cubic-bezier(.2, .8, .2, 1) both,
             glow 5s ease-in-out .3s both;
}
#screen-result.is-active[data-result="success"] .result-sub { animation: rise .8s ease .5s both; }
#screen-result.is-active[data-result="success"] .btn        { animation: rise .8s ease 2.2s both; }

/* Провал: надпись проступает после взрыва */
#screen-result.is-active[data-result="fail"] .result-title { animation: settle .8s cubic-bezier(.2, .8, .2, 1) both; }
#screen-result.is-active[data-result="fail"] .result-sub   { animation: rise .7s ease .45s both; }
#screen-result.is-active[data-result="fail"] .btn          { animation: rise .7s ease 1s both; }

/* ---------- Подпись ---------- */

.note {
  position: fixed;
  left: 0; right: 0;
  bottom: calc(14px + env(safe-area-inset-bottom));
  z-index: 1;
  padding: 0 24px;
  text-align: center;
  font-size: 11px;
  color: var(--muted);
  opacity: .6;
  pointer-events: none;
}

@media (max-height: 420px) { .note { display: none; } }

/* ---------- Тряска ---------- */

body.shake #app,
body.shake #fx { animation: shake .6s cubic-bezier(.36, .07, .19, .97) both; }

/* ---------- Keyframes ---------- */

@keyframes rise {
  from { opacity: 0; transform: translateY(14px) scale(.96); }
  to   { opacity: 1; transform: none; }
}

@keyframes settle {
  from { opacity: 0; transform: scale(1.14); }
  to   { opacity: 1; transform: none; }
}

@keyframes glow {
  0%   { text-shadow: 0 0 0 rgba(var(--glow), 0); }
  30%  { text-shadow: 0 0 28px rgba(var(--glow), .75), 0 0 80px rgba(var(--glow), .35); }
  65%  { text-shadow: 0 0 22px rgba(var(--glow), .55), 0 0 60px rgba(var(--glow), .25); }
  100% { text-shadow: 0 0 14px rgba(var(--glow), .22); }
}

@keyframes flash {
  0%   { opacity: 0; }
  8%   { opacity: .95; }
  100% { opacity: 0; }
}

@keyframes shake {
  0%, 100% { transform: translate(0, 0) rotate(0); }
  10% { transform: translate(-9px, 5px) rotate(-.6deg); }
  20% { transform: translate(8px, -6px) rotate(.5deg); }
  30% { transform: translate(-7px, -4px) rotate(-.4deg); }
  40% { transform: translate(6px, 5px) rotate(.3deg); }
  50% { transform: translate(-5px, 3px); }
  60% { transform: translate(4px, -3px); }
  70% { transform: translate(-3px, 2px); }
  80% { transform: translate(2px, -1px); }
  90% { transform: translate(-1px, 1px); }
}

@keyframes nudge {
  0%, 100% { transform: translateX(0); }
  25% { transform: translateX(-6px); }
  50% { transform: translateX(5px); }
  75% { transform: translateX(-3px); }
}

@media (prefers-reduced-motion: reduce) {
  body.shake #app,
  body.shake #fx { animation: none; }
}
