# Convex Bifunctions – Wolfram Language Implementation

This repository contains the Wolfram Language (`.wl`) implementation of the convex bifunction model used in the Elvis optimization framework.

---

## Overview

The code implements the convex bifunction formulation for a two-media optimization problem (Elvis problem), including:

- Convex bifunction definitions $L_0$ and $L_1$
- Perspective transformations $F_0$ and $F_1$
- Total objective function
- Numerical optimization of the interface point
- Visualization of the resulting optimal path and geometry

This implementation supports:

- Convex analysis  
- Gauge and perspective duality  
- Variational optimization  
- Snell-type refraction models and two-medium path optimization  

---

## Files

- `Convex_bifunctions.wl`  
  
---


## How to Use

Open in Mathematica / Wolfram Language:

```wl
Get["Convex_bifunctions.wl"];




## Acknowledgements

The Wolfram Language implementation presented in this repository
was developed based on the work of Prof. Peter R. Wolenski,
Clint Graham, and Claire Pearson on the generalized Elvis problem.


