# Self-Supervised Learning

A small SimCLR demonstration for CIFAR-10. The notebook trains a self-supervised
ResNet-18 encoder with the NT-Xent loss, then evaluates its representations with
a linear classifier.

## Getting started

```bash
python -m pip install -r requirements.txt
jupyter lab
```

Open `notebooks/simclr_cifar10.ipynb` and run all cells.

## Project layout

- `notebooks/simclr_cifar10.ipynb` - SimCLR experiment, linear probing, and visualization
- `requirements.txt` - Python dependencies

## Experiments

Try changing values in the configuration section, then rerun the notebook:

- Set `linear_epochs` to 20, 30, or 40.
- Compare `temperature` values of 0.05, 0.1, and 0.5.
- Compare `ssl_batch_size` values of 64, 128, or 256, subject to GPU memory.
- Replace the ResNet-18 encoder with ResNet-50.
- Adapt the data-loading section to CIFAR-100 or SVHN.