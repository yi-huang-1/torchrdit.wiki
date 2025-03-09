# TorchRDIT Documentation

Welcome to the `TorchRDIT` documentation. `TorchRDIT` is an advanced software package designed for the inverse design of meta-optics devices, utilizing an eigendecomposition-free implementation of Rigorous Diffraction Interface Theory (R-DIT). It provides a GPU-accelerated and fully differentiable framework powered by PyTorch, enabling the efficient optimization of photonic structures.

## Key Features

- **Differentiable**: Built on PyTorch for seamless integration with deep learning and optimization
- **High-Performance**: Efficient implementations of RCWA and RDIT algorithms
- **Flexible**: Support for complex geometries, dispersive materials, and various layer structures
- **Extensible**: Easy to integrate into machine learning and inverse design workflows

## Documentation

### User Guide

- [Getting Started](Getting-Started) - Installation and basic usage
- [Examples](Examples) - Detailed examples showing how to use TorchRDIT

### API Reference

- [API Overview](API-Overview)
- [Algorithm Module](Algorithm) - Implementation of electromagnetic solvers
- [Builder Module](Builder) - Fluent API for creating simulations
- [Cell Module](Cell) - Cell geometry definitions
- [Layers Module](Layers) - Layer definitions and operations
- [Materials Module](Materials) - Material property definitions
- [Solver Module](Solver) - Core solver functionality
- [Utils](Utils) - Utility functions
- [Visualization](Visualization) - Tools for visualizing results

## Examples

TorchRDIT comes with several example files in the `examples/` directory:

### Basic Usage Examples (Demo-01)

- **Demo-01a.py**: GMRF with hexagonal unit cells using RCWA (standard builder pattern)
- **Demo-01a-fluent.py**: Same example using fluent builder pattern
- **Demo-01a-function.py**: Same example using function-based builder pattern
- **Demo-01b.py**: Multilayer structure configuration with standard builder
- **Demo-01b-fluent.py**: Multilayer structure with fluent API
- **Demo-01b-function.py**: Multilayer structure with function-based API

### R-DIT Algorithm Examples (Demo-02)

- **Demo-02a.py**: GMRF with hexagonal unit cells using R-DIT algorithm
- **Demo-02b.py**: Same example with fluent builder pattern

### Dispersive Materials (Demo-03)

- **Demo-03a.py**: GMRF with dispersive materials and permittivity fitting
- **Demo-03b.py**: Spectral analysis with dispersive materials

### Design Optimization (Demo-04)

- **Demo-04.py**: Demonstration of parameter optimization using automatic differentiation

For more detailed explanations of each example, see the [Examples](Examples) page.
