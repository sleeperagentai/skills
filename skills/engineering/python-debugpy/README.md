# python-debugpy

Debugs Python with real breakpoints instead of print statements: `breakpoint()` and `python -m pdb` for local work, post-mortem inspection at a crash site, and `debugpy` or `remote-pdb` for attaching to a long-running or headless process. Reach for it when a traceback alone does not explain why a value is wrong.

## Example prompts

- "`python invoice.py` dies with `KeyError: 'B-220'`. Do a post-mortem with pdb and show me what is in `discounts` at the crash."
- "`tests/test_sync.py::test_retry` passes alone but fails in the full suite. Run pytest with `--pdb` and inspect the state when it fails."
- "The worker daemon is already running and I can't restart it. Set up a remote debugger on 127.0.0.1 so I can get a pdb prompt inside the request handler."

## Example output

```text
$ python -m pdb -c continue invoice.py
Traceback (most recent call last):
  ...
  File "invoice.py", line 18, in <module>
    print(invoice_total(items, discounts))
  File "invoice.py", line 8, in invoice_total
    total += line_total(item) - discounts[item["sku"]]
KeyError: 'B-220'
Uncaught exception. Entering post mortem debugging
Running 'cont' or 'step' will restart the program
> invoice.py(8)invoice_total()
-> total += line_total(item) - discounts[item["sku"]]
(Pdb) pp discounts
{'A-100': 3.0, 'b-220': 5.0}
(Pdb) pp item["sku"]
'B-220'
(Pdb) pp list(discounts.keys())
['A-100', 'b-220']
(Pdb) q
```

Output of the first prompt above, from a real run (Python 3.15, trimmed: pdb's own frames and the traceback caret lines removed). The cause it exposes: the discount table has the key `b-220` in lower case, while the item's SKU is `B-220`.
