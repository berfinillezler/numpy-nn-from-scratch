# Neural Network from Scratch (NumPy)

A small neural network built only with NumPy.  
Architecture: **2 → 2 → 1** (2 inputs, 2 hidden neurons, 1 output).  
Goal: show forward pass, manual backprop, and training with momentum SGD.

## Features
- Pure NumPy (no TensorFlow/PyTorch)
- **Architecture:** 2 → 2 → 1 (one hidden layer)
- **Activation:** sigmoid
- **Loss:** mean squared error (MSE)
- **Optimizer:** stochastic gradient descent (SGD) **with momentum**
- A training-loss plot

## Project structure
```
├─ neural_network.ipynb
├─ README.md
└─ .gitignore
```

## Quick start
```bash
pip install numpy matplotlib
```

## Run the notebook
Open `neural_network.ipynb` in Jupyter/Lab and run all cells.
You’ll see the training loss curve steadily decrease.

## Notes
This repo is for learning; it is intentionally small and not optimized.