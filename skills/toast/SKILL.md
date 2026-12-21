---
name: toast
description: Build or fix toast notifications so they follow 5 UX rules - hover pauses the timer, duration scales with text length, multiple toasts stack and fan out on hover, repeated messages collapse into one with a count (x3), and errors stay until manually closed. Use when the user says "/toast", "add toasts", "toast notifications", "snackbar", "fix my toasts", or asks to review or improve notification popups. Works with plain JS, React, Next.js, Vue, Svelte, Angular, or an existing toast library (Sonner, react-hot-toast, react-toastify, vue-toastification, etc.).
---

# Toast

Make toast notifications readable, calm and trustworthy. Audit any existing toast system first; extend it (or the library's config) rather than replacing it, and keep the app's existing look.

## The 5 rules

### 1. Hover pauses the timer
When the pointer is over a toast (or the toast region), the auto-dismiss timer stops, so the user can actually read it. Resume with the **remaining** time on leave, not a full restart.
- Also pause on keyboard focus inside the toast and when the tab is hidden (`document.visibilitychange`).
- Pause all toasts in the stack while the region is hovered, so nothing disappears from under the cursor.

### 2. Longer text = longer time on screen
Duration scales with how much there is to read. Short message, quick fade; long message, stays longer.
```js
// ~200 wpm reading speed ≈ 300ms per word, plus a base for noticing it
function toastDuration(text, { min = 2000, max = 10000 } = {}) {
  const words = text.trim().split(/\s+/).filter(Boolean).length;
  return Math.min(max, Math.max(min, 1000 + words * 300));
}
```
Count title + description. An explicit `duration` passed by the caller wins.

### 3. Stack them, fan out on hover
If several toasts arrive at once, don't spam the screen. Stack them: newest in front, older ones peek behind, slightly scaled down and offset (show at most ~3 visibly, cap the rest).
- On hover/focus of the region, fan them out into a full list so every toast is readable.
- Collapse back on leave. Keep a hover "bridge" (padding/gap filled) so moving between fanned toasts doesn't collapse them.
```css
.toast { transition: transform .35s cubic-bezier(.2,.8,.2,1), opacity .35s; }
/* collapsed: index i from the front */
.toast[data-i] { transform: translateY(calc(var(--i) * -10px)) scale(calc(1 - var(--i) * .05)); }
.toaster:hover .toast, .toaster:focus-within .toast {
  transform: translateY(calc(var(--offset) * -1)); /* offset = summed heights + gaps */
}
@media (prefers-reduced-motion: reduce) { .toast { transition: opacity .2s; } }
```

### 4. Repeat messages get a count
If the same toast fires 3 times, show it once with a "×3" badge instead of 3 separate toasts.
- Dedupe key: caller-supplied `id`, else `type + title + description`.
- On repeat: increment the count, bump it to the front, give the badge a small pulse, and **reset its timer** (it's fresh news).

### 5. Errors stay until closed
Critical errors don't auto-dismiss. They stay visible until the user closes them.
- `type: 'error'` → `duration: Infinity` by default (caller can opt out for non-critical errors).
- Must have a visible close button (with `aria-label="Close"`), and an action (Retry / Details) when one exists.

## Also required
- **Accessibility:** region with `aria-live="polite"` for info/success, `role="alert"` (assertive) for errors. Close buttons reachable by keyboard; `Esc` dismisses the focused toast. Never move focus to a toast automatically.
- **Swipe/close:** every toast can be dismissed manually, not only errors.
- **Reduced motion:** respect `prefers-reduced-motion` (fade only, no slide/fan transforms).
- Don't put the only copy of important info in a toast; it is transient by nature.

## Library mappings
- **Sonner:** stacking + hover-expand + hover-pause are built in (`<Toaster expand={false} />`). Add: computed `duration` per call, `toast.error(msg, { duration: Infinity })`, dedupe via `id` and a count in the message.
- **react-hot-toast:** `pauseOnHover` built in. Use `id` to dedupe, set `duration` per call, `Infinity` for errors; stacking/fan-out needs custom `useToaster()` rendering.
- **react-toastify:** `pauseOnHover`, `pauseOnFocusLoss` built in; `toastId` to dedupe + `toast.update` for the count; `autoClose: false` for errors; `stacked` prop for stacking.
- **Custom:** implement a small store: `{ id, type, title, description, count, duration, remaining, startedAt, paused }`.

## Workflow
1. Find the toast system (grep `toast`, `snackbar`, `notify`, `Toaster`).
2. Check each rule; list which pass and which fail.
3. Fix the failures with the smallest change that fits the existing code/library.
4. Verify: fire 5 toasts quickly, the same toast 3×, a long message, and an error; hover the stack. Report results per rule.
