# Micrograd-Style MLP from Scratch

Inspired by [Micrograd](https://github.com/karpathy/micrograd), this project implements a **Multi-Layer Perceptron (MLP)** from scratch in Python. While Micrograd provides a minimal scalar autograd engine, this project extends it to build a full MLP architecture, complete with **training loops, loss tracking, and computation graph visualization**.

## Features
- Implements a **Node class** for autograd with forward/backward propagation.
- Supports arithmetic operations, **tanh**, **exp**, and power functions.
- Builds **Neuron, Layer, and MLP modules** to construct fully-connected networks.
- Train on toy datasets using **Mean Squared Error loss** and gradient descent.
- **Visualize computation graphs** using Graphviz to interpret neuron activations and gradients.
- Lightweight and educational tool for understanding the internals of deep learning.
