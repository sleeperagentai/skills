# dspy

A guide to DSPy, the Stanford NLP framework for writing LLM programs as signatures and modules instead of hand-written prompts, then tuning them with optimizers such as BootstrapFewShot and MIPRO. Reach for it when you are building a classifier, RAG pipeline or agent and want the prompts optimised against data.

## Example prompts

- "Build a DSPy module that classifies support tickets from `tickets.csv` into billing, bug or feature-request, then optimise it with BootstrapFewShot against my 50 labelled examples."
- "Rewrite my hand-written RAG prompt in `answer.py` as a DSPy module with a retrieve step and a ChainOfThought answer step."
- "My DSPy pipeline scores 61% on the dev set. Set up MIPRO to tune it and show me how to save and reload the optimised program."

## Example output

```python
import dspy
from dspy.teleprompt import BootstrapFewShot

lm = dspy.Claude(model="claude-sonnet-4-5-20250929")
dspy.settings.configure(lm=lm)

class TicketLabel(dspy.Signature):
    """Classify a support ticket."""
    ticket = dspy.InputField()
    label = dspy.OutputField(desc="one of: billing, bug, feature-request")

classify = dspy.ChainOfThought(TicketLabel)

trainset = [
    dspy.Example(ticket=row["text"], label=row["label"]).with_inputs("ticket")
    for row in rows   # loaded from tickets.csv
]

def exact_label(example, pred, trace=None):
    return example.label == pred.label.strip().lower()

optimizer = BootstrapFewShot(metric=exact_label, max_bootstrapped_demos=3)
optimized = optimizer.compile(classify, trainset=trainset)

print(optimized(ticket="I was charged twice this month").label)  # billing
optimized.save("ticket_classifier.json")
```

*Illustrative sample, not a recorded run.*
