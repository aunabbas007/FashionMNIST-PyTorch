# Fashion-MNIST Classification — PyTorch

A feed-forward neural network built with PyTorch to classify Fashion-MNIST images into 10 clothing categories.

## Model
Documented architecture:
```text
784 → 128 → 64 → 10
```

- Activation: ReLU
- Loss: CrossEntropyLoss
- Optimizer: Adam

## Reported results
| Metric | Score |
| --- | ---: |
| Training accuracy | ~88.7% |
| Validation accuracy | ~88.3% |
| Test accuracy | 87.10% |

These are the results recorded for this experiment; they depend on the training setup and random seed.

## Run
```bash
pip install -r requirements.txt
```

Open `FashionMNIST.ipynb` in Jupyter or Google Colab and run the notebook cells in order.

## Stack
Python · PyTorch · Torchvision · Matplotlib

## Learning focus
Neural-network architecture, image classification, optimization, validation, and test-set evaluation.

## Author
[Aun Abbas](https://github.com/aunabbas007)
