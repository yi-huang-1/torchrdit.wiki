# TorchRDIT Examples

This page contains examples showing how to use TorchRDIT for common electromagnetic simulation tasks. The official repository includes many examples in the `examples/` folder that demonstrate different aspects of the library.

## Example Categories

The examples are organized into several categories:

### Basic Usage Examples
- Basic planar structures
- Patterned layers
- Fluent API vs Function-style API

### Guided-Mode Resonance Filters (GMRF)
- Simple GMRFs
- Hexagonal unit cells
- Angular sweep

### Material Properties
- Homogeneous materials
- Dispersive materials
- Material fitting

### Advanced Topics
- Optimization
- Automatic differentiation
- Performance comparison

## Example Files Overview

Below is a summary of key example files available in the `examples/` directory:

### Demo-01: Basic Usage

* **Demo-01a.py**: GMRF with hexagonal unit cells using RCWA
  * Demonstrates basic setup of a guided-mode resonance filter
  * Uses hexagonal unit cells with circular holes
  * Shows both function and fluent API styles

* **Demo-01b.py**: Simpler planar structure examples
  * Basic multilayer stack simulation
  * Shows reflection and transmission calculations

### Demo-02: Parametric Sweeps

* **Demo-02a.py**: Angle sweep simulation
  * Shows how to perform parameter sweeps over incident angles
  * Generates reflection vs angle plots

* **Demo-02b.py**: Wavelength sweep simulation
  * Demonstrates spectral response calculation
  * Shows how to analyze resonance features

### Demo-03: Dispersive Materials

* **Demo-03a.py**: GMRF with dispersive materials
  * Shows how to load and use dispersive material data
  * Demonstrates permittivity fitting
  * Uses SiC and SiO2 data files

* **Demo-03b.py**: Spectral analysis with dispersive materials
  * Performs wavelength sweep with realistic material models
  * Shows how dispersion affects resonance features

### Demo-04: Performance Benchmark

* **Demo-04.py**: Performance comparison
  * Compares different algorithm configurations
  * Provides timing and accuracy benchmarks
  * Shows scaling with problem size

## Running the Examples

To run any of the examples, navigate to the repository root and run:

```bash
python examples/Demo-01a.py
```

Most examples generate visualization outputs automatically, which are saved to the same directory.

## Key Features Demonstrated

### Structure Building

```python
# Using masks to create complex geometries
c1 = device.get_circle_mask(center=[0, b/2], radius=r)
c2 = device.get_circle_mask(center=[0, -b/2], radius=r)
c3 = device.get_circle_mask(center=[a/2, 0], radius=r)
c4 = device.get_circle_mask(center=[-a/2, 0], radius=r)

mask = device.combine_masks(mask1=c1, mask2=c2, operation='union')
mask = device.combine_masks(mask1=mask, mask2=c3, operation='union')
mask = device.combine_masks(mask1=mask, mask2=c4, operation='union')
```

### Dispersive Materials

```python
# Creating materials with dispersion
material_sic = create_material(
    name='SiC', 
    dielectric_dispersion=True, 
    user_dielectric_file='Si_C-e.txt', 
    data_format='freq-eps', 
    data_unit='thz'
)
```

### Visualization

```python
# Visualizing layer patterns
plot_layer(device, layer_index=0, func='real', fig_ax=axes, cmap='BuGn', 
           labels=('x (um)','y (um)'), title='layer 0')

# Visualizing fitted permittivity for dispersive materials
display_fitted_permittivity(device, fig_ax=axes)
```

### Optimization

```python
# Enable gradient calculation for optimization
mask.requires_grad = True

# Run simulation
data = device.solve(source)

# Backpropagation
torch.sum(data['TRN'][0]).backward()

# Update design based on gradients
# ...
```

## Example Results

Many examples produce visualizations of the simulated structures and their optical responses. Here are some examples of what you might see:

- Layer permittivity patterns
- Reflection and transmission spectra
- Field distributions
- Fitted material dispersion curves

To see these examples in action, refer to the images in the `examples/` directory, such as:
- `Demo-01a_layer_0.png`
- `Demo-03a_fitted_dispersive.png`
- `Demo-03b_spectrum.png`
