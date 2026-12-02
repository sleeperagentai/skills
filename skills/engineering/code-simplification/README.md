# code-simplification

Refactors working code so it is easier to read and change, without altering its behaviour: guard clauses instead of deep nesting, clear names, no dead code or pointless wrappers. Use it after a feature works and its tests pass but the implementation is heavier than it needs to be. Changes are made one at a time with the tests run after each.

## Example prompts

- "`process_order` in `orders/service.py` works but it is nested five levels deep. Simplify it without changing behaviour."
- "Simplify the code I changed on this branch. Do not touch anything else."
- "`src/utils/labels.ts` has a nested ternary chain nobody can read. Clean it up."

## Example output

```text
Understood first: process_order is called from the checkout view and the retry
worker. tests/test_orders.py pins all three error types. git blame shows the
nesting grew over four bug fixes, there is no performance reason for it.
```

```python
# Before
def process_order(order):
    if order is not None:
        if order.is_valid():
            if order.has_stock():
                return fulfil(order)
            else:
                raise OutOfStockError(order.id)
        else:
            raise ValueError("Invalid order")
    else:
        raise TypeError("Order is None")

# After: guard clauses, same checks in the same order, same exceptions
def process_order(order):
    if order is None:
        raise TypeError("Order is None")
    if not order.is_valid():
        raise ValueError("Invalid order")
    if not order.has_stock():
        raise OutOfStockError(order.id)
    return fulfil(order)
```

```text
[x] pytest tests/test_orders.py: 14 passed, no test modified
[x] ruff check passes     [x] Diff limited to process_order
Not changed: the `retry_count` flag looks unused but is read by the worker. Left as is.
```

*Illustrative sample, not a recorded run.*
