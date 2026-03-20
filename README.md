# Support Vector Machines as Constrained Optimization

Final project for CS164: Optimization Methods @ Minerva University.

Derives and implements soft-margin SVMs from scratch as a constrained convex optimization problem - from primal formulation to dual derivation to numerical experiments.

## What's covered

**Theory**
- Soft-margin SVM primal: quadratic objective with linear inequality constraints
- Lagrangian construction and full KKT conditions
- Dual problem derivation - why only support vectors determine the solution

**Experiments**
- Primal SVM solved numerically with CVXPY on synthetic 2D data
- Effect of penalty parameter C on margin width, weight norm, and slack
- L1 vs L2 regularization: how the choice of convex penalty changes optimization geometry

## Results

Effect of C on decision boundary (L2 vs L1 SVM):

<img src="images/comparisons_svm.png" width="500"/>

Soft-margin solution with support vectors highlighted:

<img src="images/l2_svm.png" width="300"/>


| C | ‖w‖₂ | Margin width | Avg. slack |
|------|-------|--------------|------------|
| 0.01 | 0.274 | 7.297 | 4.23e-02 |
| 0.1  | 0.670 | 2.985 | 1.47e-02 |
| 1    | 0.988 | 2.024 | 7.21e-03 |
| 10   | 3.504 | 0.571 | ~0       |

Small C → wide margin, more violations. Large C → narrow margin, approaches hard-margin. Matches theory.

## Files
- `svm_optimization.ipynb` - full implementation with inline plots and outputs
- `CS164_Final_Report.pdf` - written report with derivations and analysis

## Stack
Python, CVXPY, NumPy, Matplotlib