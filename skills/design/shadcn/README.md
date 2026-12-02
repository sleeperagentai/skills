# shadcn

Works with shadcn/ui projects through the `shadcn` CLI: finds, adds, updates and composes components, applies presets, and writes code that follows the library's composition and styling rules. Reach for it in any project with a `components.json`, or when starting one.

## Example prompts

- "Add a login form from the @shadcn registry to `app/login/page.tsx`, with email and password fields and inline validation errors."
- "Create a new Next.js app called `ops-console` with the nova preset, then add sidebar, card, table and chart."
- "Update our `button.tsx` from upstream but keep the `brand` variant we added."

## Example output

```text
$ npx shadcn@latest info --json          # base: radix, tailwind v4, icons: lucide, alias @/
$ npx shadcn@latest search @shadcn -q "login"
$ npx shadcn@latest docs field input button
$ npx shadcn@latest add field input button card
```

```tsx
<Card>
  <CardHeader>
    <CardTitle>Log in</CardTitle>
    <CardDescription>Use your work email.</CardDescription>
  </CardHeader>
  <CardContent>
    <FieldGroup>
      <Field data-invalid={!!errors.email}>
        <FieldLabel htmlFor="email">Email</FieldLabel>
        <Input id="email" type="email" aria-invalid={!!errors.email} />
        {errors.email && <FieldDescription>{errors.email}</FieldDescription>}
      </Field>
      <Field>
        <FieldLabel htmlFor="password">Password</FieldLabel>
        <Input id="password" type="password" />
      </Field>
    </FieldGroup>
  </CardContent>
  <CardFooter>
    <Button type="submit" disabled={pending}>
      {pending && <Spinner data-icon="inline-start" />}
      Log in
    </Button>
  </CardFooter>
</Card>
```

*Illustrative sample, not a recorded run.*

The form uses `FieldGroup` and `Field` instead of spaced divs, puts `data-invalid` on the field and `aria-invalid` on the input, and builds the loading state from `Spinner` because `Button` has no `isLoading` prop. If the prompt names no registry, the skill asks which one to use before adding anything.
