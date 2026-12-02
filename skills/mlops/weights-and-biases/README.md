# weights-and-biases

A guide to Weights & Biases (`wandb`): logging metrics and configs from training runs, hyperparameter sweeps, artifacts for datasets and models, the model registry, and integrations with PyTorch, Lightning and Hugging Face. Reach for it when you want experiments tracked and comparable instead of scattered across terminal logs.

## Example prompts

- "Add W&B logging to `train.py`: log train and val loss every epoch, record the hyperparameters, and save the best checkpoint as an artifact."
- "Set up a Bayesian sweep over learning rate, batch size and dropout that maximises val/accuracy, 50 trials."
- "Version my preprocessed dataset in `data/processed/` as a W&B artifact and make the training run depend on it."

## Example output

```python
import torch
import wandb

run = wandb.init(
    project="image-classification",
    config={"learning_rate": 0.001, "epochs": 10, "batch_size": 32},
)
config = wandb.config
best_val = float("inf")

for epoch in range(config.epochs):
    train_loss = train_epoch(model, train_loader, optimizer)
    val_loss = validate(model, val_loader)

    wandb.log({"epoch": epoch, "train/loss": train_loss, "val/loss": val_loss})

    if val_loss < best_val:
        best_val = val_loss
        torch.save(model.state_dict(), "best.pth")
        artifact = wandb.Artifact("model", type="model")
        artifact.add_file("best.pth")
        wandb.log_artifact(artifact)

wandb.finish()
```

```
Run `wandb login` once (or set WANDB_API_KEY) before the first run.
The run URL is printed at start; charts for train/loss and val/loss
appear there as the epochs complete.
```

*Illustrative sample, not a recorded run.*

No image: the dashboards live on wandb.ai and need a W&B account.
