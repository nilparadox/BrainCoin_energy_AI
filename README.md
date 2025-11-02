# Neural Economy

**Decision-Making Under Energy Constraints in Artificial Neurons**

This repository presents a toy model called *Neural Economy*, where each neuron acts as a self-interested agent that fires only when its expected information gain exceeds an energetic price λ. Through this market-like mechanism, the network self-organizes to allocate limited energy to neurons that deliver the highest informational return per unit cost.

---

## 🧠 Concept

Each neuron has:
- **Energy cost:**  Eᵢ = α·aᵢ²
- **Information gain:**  Iᵢ = L_withoutᵢ − L_withᵢ
- **Utility:**  Uᵢ = Iᵢ − λEᵢ

A neuron fires if **Uᵢ > 0**, creating a dynamic, energy-efficient activation pattern.

---

## ⚙️ Simulation

- Dataset: 2D Gaussian blobs (binary classification)
- Hidden neurons: 16 (tanh)
- Parameters: α = 0.1, learning rate = 0.01, λ ∈ [0.0–0.5]
- Training: 40 epochs, batch size = 16

Each neuron evaluates its own firing profitability, producing emergent efficiency governed by:
\[
I_i = \lambda E_i
\]

---

## 📈 Results

- **Efficiency Emergence:** Accuracy stabilizes as energy expenditure drops.
- **Market Equilibrium:** Neurons align along \(I = λE\), separating profitable vs. unprofitable activations.
- **Pareto Frontier:** Varying λ yields a tradeoff between energy use and performance.

Figures are stored in `/figures/`:
1. `neural_market_timeseries.png` — Accuracy vs. Energy over training  
2. `energy_vs_info_scatter_with_boundary.png` — Neuron Market with Decision Boundary  
3. `winning_neurons_heatmap.png` — Firing specialization  
4. `pareto_lambda_curve.png` — Efficiency frontier  

---

## 🔬 Implications

The Neural Economy links thermodynamic efficiency, bounded rationality, and machine learning sparsity. It suggests a pathway toward **energy-adaptive neural architectures**, directly relevant to on-device AI (Apple Neural Engine, Google Edge TPU) and neuromorphic systems.

---

## 🧾 Citation
If you use this idea, cite:
> Panda, N. (2025). *Neural Economy: Decision-Making Under Energy Constraints in Artificial Neurons.*

---

## 📄 License
This work is released under the MIT License (see `LICENSE`).

---

## 📫 Contact
**Author:** Nilanjan Panda  
PhD Researcher, Department of Energy Science and Engineering, IIT Bombay  
📧 npanda@iitb.ac.in
