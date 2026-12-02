# api-and-interface-design

Guides the design of REST or GraphQL endpoints, module boundaries and type contracts so they are consistent, hard to misuse and safe to extend. Reach for it before implementing a new public interface or changing an existing one, and whenever an endpoint has to honour an idempotency key.

## Example prompts

- "Design the REST API for invoices in our billing service: create, list, get, partial update and void. Contract first, then I'll implement."
- "POST /api/charges accepts an Idempotency-Key header but we still double charge on retries. Review `src/routes/charges.ts` and fix how the key is handled."
- "I need to add a `priority` field to `CreateTaskInput` without breaking the mobile client. What is the safe way to change the interface?"

## Example output

```typescript
// Contract first: types before handlers
interface CreateInvoiceInput { customerId: CustomerId; lines: InvoiceLine[]; dueDate?: string }
interface Invoice {
  id: InvoiceId; customerId: CustomerId; status: 'DRAFT' | 'OPEN' | 'PAID' | 'VOID';
  totalCents: number; createdAt: string; updatedAt: string;
}

// GET    /api/invoices?status=OPEN&page=1&pageSize=20  -> { data: Invoice[], pagination }
// POST   /api/invoices            -> 201 Invoice   (requires Idempotency-Key)
// GET    /api/invoices/:id        -> 200 Invoice | 404
// PATCH  /api/invoices/:id        -> 200 Invoice   (partial, only provided fields change)
// POST   /api/invoices/:id/void   -> 200 Invoice   (requires Idempotency-Key)

// One error shape everywhere
interface APIError { error: { code: string; message: string; details?: unknown } }
// 409 IDEMPOTENCY_IN_PROGRESS   first request with this key is still running
// 422 VALIDATION_ERROR          body failed schema validation at the boundary
// 422 IDEMPOTENCY_KEY_REUSED    same key, different payload

// Verification
// [x] List endpoint paginated          [x] Single error format
// [x] Key claimed with a unique insert [x] Key retention outlives the 7 day DLQ replay
```

*Illustrative sample, not a recorded run.*
