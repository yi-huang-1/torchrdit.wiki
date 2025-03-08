# TorchRDIT Documentation

Welcome to the TorchRDIT documentation. TorchRDIT is a PyTorch-based electromagnetic solver library that implements rigorous coupled-wave analysis (RCWA) and related differential methods with automatic differentiation support.

## Key Features

- **Differentiable**: Built on PyTorch for seamless integration with deep learning and optimization
- **High-Performance**: Efficient implementations of RCWA and RDIT algorithms
- **Flexible**: Support for complex geometries, dispersive materials, and various layer structures
- **Extensible**: Easy to integrate into machine learning and inverse design workflows

## Documentation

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

### User Guide

- [Getting Started](Getting-Started) - Installation and basic usage
- [Examples](Examples) - Detailed examples showing how to use TorchRDIT

## Examples

TorchRDIT comes with a variety of examples in the `examples/` directory:

- Basic usage examples (Demo-01)
- Parametric sweeps (Demo-02)
- Dispersive materials (Demo-03)
- Performance benchmarks (Demo-04)

See the [Examples](Examples) page for more details.
