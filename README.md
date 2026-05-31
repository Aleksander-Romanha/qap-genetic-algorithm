# Genetic Algorithm for the Quadratic Assignment Problem (QAP)

An evolutionary computation project designed to solve the NP-hard Quadratic Assignment Problem (QAP) using Genetic Algorithms.

## 📌 Project Overview

The **Quadratic Assignment Problem (QAP)** is a fundamental combinatorial optimization problem. It involves assigning $n$ facilities to $n$ locations to minimize the total cost, which is defined as the sum of distances between locations multiplied by the corresponding flow of materials/patients between the facilities.

In this project, we tackle the classic QAP instance from **Elshafei (1977)**, which studies the allocation of 19 clinics in a hospital department in Cairo, Egypt. 

### Key Highlights:
- **Genetic Algorithm (GA):** Custom implementation using permutation matrices.
- **Evolutionary Operators:**
  - Tournament Selection.
  - Order Crossover (OX) adapted for facility-location permutations.
  - Sub-segment Inversion Mutation.
- **Baseline Comparison:** The GA's performance and convergence are directly benchmarked against a pure Random Search approach.

## 🛠️ Technologies Used
- **Python 3**
- **NumPy**
- **SciPy** (Loading `.mat` data files)
- **Matplotlib & Seaborn**

## 📊 Dataset
The dataset `elshafei_QAP.mat` contains:
- **`W`**: The flow matrix between clinics.
- **`D`**: The distance matrix between locations.
- *Note: The theoretical optimal solution cost for this specific instance is known to be 17,212,548.*

## 🚀 How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/Aleksander-Romanha/qap-genetic-algorithm.git
   cd qap-genetic-algorithm
   ```

2. Open the Jupyter Notebook:
   ```bash
   jupyter notebook qap_genetic_algorithm.ipynb
   ```

## 📈 Results
The Genetic Algorithm rapidly converges to values very close to the theoretical minimum (often around 17.4M - 17.6M), drastically outperforming pure random search which stagnates at much higher cost levels (around 22M - 23M). This highlights the power of evolutionary operators in navigating rugged, NP-hard combinatorial landscapes.
