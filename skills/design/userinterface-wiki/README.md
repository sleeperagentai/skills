# userinterface-wiki

A rulebook of 152 UI/UX rules for web interfaces, grouped into 12 categories: animation timing and easing, exit animations with Motion, CSS pseudo-elements, audio feedback, morphing icons, container animation, laws of UX, prefetching, typography and visual design. Reach for it when you want UI code reviewed or written against named rules, with findings reported as `file:line`.

## Example prompts

- "Review the animations in `src/components/Modal.tsx` and `modal.css` against the userinterface-wiki rules."
- "Our pricing table numbers jump around when the values change. Check `PricingTable.tsx` against the typography rules and fix it."
- "I'm adding a drag-to-dismiss bottom sheet with Motion. Should it use a spring or an easing curve, and what durations should the backdrop use?"

## Example output

```text
src/components/modal.css:12 - [timing-under-300ms] Enter transition 450ms exceeds 300ms limit
src/components/modal.css:13 - [easing-entrance-ease-out] .modal-enter uses ease-in; entrances use ease-out
src/components/modal.css:31 - [physics-active-state] .modal-close has :hover but no :active transform
src/components/modal.css:31 - [duration-press-hover] Hover transition 300ms; press/hover should be 120-180ms
src/components/Modal.tsx:24 - [exit-requires-wrapper] Conditional motion.div not wrapped in AnimatePresence
src/components/Modal.tsx:27 - [exit-prop-required] motion.div has initial and animate but no exit prop
src/components/Modal.tsx:27 - [staging-dim-background] Dialog opens without a dimmed backdrop

| Rule                       | Count | Severity |
|----------------------------|-------|----------|
| `timing-under-300ms`       | 1     | CRITICAL |
| `easing-entrance-ease-out` | 1     | HIGH     |
| `physics-active-state`     | 1     | HIGH     |
| `duration-press-hover`     | 1     | HIGH     |
| `exit-requires-wrapper`    | 1     | HIGH     |
| `exit-prop-required`       | 1     | HIGH     |
| `staging-dim-background`   | 1     | CRITICAL |
```

*Illustrative sample, not a recorded run.*
