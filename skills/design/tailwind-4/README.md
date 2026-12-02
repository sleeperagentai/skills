# tailwind-4

Rules for writing Tailwind CSS 4 class names in React components: when to use plain `className`, `cn()`, or the `style` prop, and what to keep out of class strings (`var()` and hex colours). Reach for it when writing or reviewing component styling.

## Example prompts

- "Clean up the Tailwind classes in `components/StatusCard.tsx`. It has hex colours and `var()` inside className."
- "Add `primary` and `secondary` variants plus a disabled state to `Button.tsx`, and let callers pass their own className."
- "Style this Recharts line chart with our theme colours."

## Example output

```tsx
// Before
<div className={cn("flex items-center gap-2")}>
  <p className="text-[#ffffff] bg-[var(--color-primary)]">{label}</p>
  <div className={`h-2 bg-[#1e293b] w-[${percentage}%]`} />
</div>

// After
<div className="flex items-center gap-2">            // static classes: no cn()
  <p className="text-white bg-primary">{label}</p>   // theme classes, no hex or var()
  <div
    className={cn("h-2 bg-slate-800", isActive && "ring-2 ring-blue-500")}
    style={{ width: `${percentage}%` }}              // dynamic value: style prop
  />
</div>

// Recharts cannot take className, so var() goes in a constant
const CHART_COLORS = {
  text: "var(--color-text)",
  gridLine: "var(--color-border)",
};
<XAxis tick={{ fill: CHART_COLORS.text }} />
<CartesianGrid stroke={CHART_COLORS.gridLine} />
```

*Illustrative sample, not a recorded run.*

Arbitrary values such as `w-[327px]` or `grid-cols-[1fr_2fr_1fr]` are still allowed for one-off sizes, but not for colours.
