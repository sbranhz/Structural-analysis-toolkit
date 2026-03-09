# Structural Analysis Toolkit

A Python-based toolkit for structural analysis of 2D and 3D frames and trusses using the **Direct Stiffness Method**. Built as part of the Structural Analysis coursework at Universidad EAFIT.

Each notebook reads structural data from a shared Excel input file, assembles the global stiffness matrix, solves for displacements and reactions, and generates visualizations of the results.

---

## Projects

### 1. Cercha Plana (2D Truss)
`Cercha.ipynb`

Analyzes flat truss structures (cerchas). Computes:
- Global stiffness matrix assembly from local element matrices
- Node displacements and support reactions
- Internal axial forces per element (tension / compression)
- Deformed shape visualization with color-coded tension/compression members

### 2. Pórtico 2D (2D Frame)
`Pórtico_2D.ipynb`

Analyzes planar frame structures under combined loading. Computes:
- Local and global stiffness matrices with rotation transformation
- Displacements and rotations at each node
- Internal forces: Axial, Shear, and Bending Moment diagrams per element
- Supports multiple load types: point loads, distributed loads, moments, and settlements

### 3. Pórtico 3D (3D Frame)
`Pórtico_3D.ipynb`

Extends the 2D frame analysis to three-dimensional space. Computes:
- 3D stiffness matrix assembly with full spatial transformation
- Node displacements and rotations in all 6 degrees of freedom
- Internal force diagrams for each element in 3D space

---

## How to use

### 1. Fill in the input file
Open `Entrada de datos.xlsx` and enter your structure's data:
- Number of nodes, elements, degrees of freedom
- Node coordinates (X, Y, Z)
- Element connectivity, cross-section area, elastic modulus, moment of inertia
- Applied loads and boundary conditions

Each notebook reads from a specific sheet:
| Notebook | Excel Sheet |
|----------|------------|
| Cercha.ipynb | Sheet 1 |
| Pórtico_2D.ipynb | Sheet 2 |
| Pórtico_3D.ipynb | Sheet 3 |

### 2. Run the notebook
```bash
pip install -r requirements.txt
jupyter notebook
```
Open the desired notebook and run all cells (`Kernel > Restart & Run All`).

---

## Requirements

```
numpy
matplotlib
pandas
xlrd==1.2.0
sympy
jupyter
```

> **Note:** `xlrd` version 1.2.0 is required — newer versions dropped `.xlsx` support.

Install everything with:
```bash
pip install -r requirements.txt
```

---

## Tech stack

- **Python 3**
- **NumPy** — matrix operations and linear algebra solver
- **Matplotlib** — structural and diagram visualizations
- **Pandas** — data handling
- **xlrd** — Excel file reading
- **SymPy** — symbolic math (used in truss module)
- **Jupyter Notebook** — interactive execution environment

---

## Background

Developed for the Structural Analysis course at Universidad EAFIT. Implements the Direct Stiffness Method — the standard numerical approach used in professional structural engineering software — applied to trusses and 2D/3D frames with arbitrary geometry and loading conditions.
