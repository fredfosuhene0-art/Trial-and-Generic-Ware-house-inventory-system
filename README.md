# Trial-and-Generic-Ware-house-inventory-system
# GENERIC-PROGRAMMING – Smart-Warehouse-Inventory-System

This repository contains solutions for a case study on **generic programming**
in Python, applied to a smart warehouse inventory scenario. It demonstrates
how a single reusable, type-safe class can replace multiple type-specific
classes.

## Contents

| Notebook | Description |
|---|---|
| `trial-warehouse-inventory-system.ipynb` | **Activity 1 (Trial):** Implements a generic `Storage[T]` class with `store()` and `retrieve()`, demonstrated with an integer, a string, and a list. |
| `generic-warehouse-inventory-system.ipynb` | **Activity 2:** Implements a generic `Inventory[T]` class for a logistics company that stores electronic devices, books, food products, and spare parts. Demonstrated with `Inventory[str]`, `Inventory[int]`, `Inventory[float]`, and `Inventory[list]`, then extended into a `MultiInventory[T]` class that maintains multiple items while preserving type consistency. |

## Task Summary

A logistics company needs to store different categories of items without
writing a separate storage class for each one. Using Python's `typing`
module (`TypeVar` and `Generic`), a single generic class can:

- Store an item of any data type
- Retrieve the stored item
- Display the item's type and value
- Be extended to hold multiple items of a consistent type

This approach avoids code duplication while preserving type safety across
different categories of warehouse inventory.

## Requirements

- Python 3.9+
- Jupyter Notebook (or JupyterLab / VS Code with the Jupyter extension) to run the `.ipynb` files

## Running the Notebooks

```bash
pip install notebook
jupyter notebook
```

Then open either notebook and run all cells from top to bottom.

## Collaborators

- MatthewCobbinah
