---
title: "Shape Generation"
category: "Core Components"
tags: ["shapes", "mask", "geometry", "photonics"]
related: ["Solver", "Layers"]
complexity: "intermediate"
---

# Shape Generation Module

## Overview
The `torchrdit.shapes` module provides tools for generating binary masks representing various photonic structures. These masks can be used to define the geometry of patterned layers in electromagnetic simulations.

## Key Features
- Create common shapes (circles, rectangles, polygons)
- Support for both hard and soft edges
- Combine shapes using boolean operations (union, intersection, difference)
- Non-Cartesian coordinate system support through lattice vectors
- Full PyTorch integration for GPU acceleration and differentiability

## Usage
```python
import torch
from torchrdit.shapes import ShapeGenerator
from torchrdit.solver import create_solver
from torchrdit.constants import Algorithm

# Create a solver
solver = create_solver(algorithm=Algorithm.RDIT, rdim=[512, 512], kdim=[7, 7])

# Create a shape generator
shape_gen = ShapeGenerator.from_solver(solver)

# Generate shapes
circle = shape_gen.generate_circle_mask(center=(0.0, 0.0), radius=0.3)
rect = shape_gen.generate_rectangle_mask(width=0.4, height=0.2, angle=30)

# Combine shapes
combined = shape_gen.combine_masks(circle, rect, operation='union')

# Use the mask in a simulation
solver.update_er_with_mask(combined, layer_index=0)
```

## Detailed Description

The `torchrdit.shapes` module centers around the `ShapeGenerator` class, which provides methods for creating binary mask tensors. These masks represent the geometry of photonic structures and can be used to define the permittivity distribution in patterned layers.

The module supports both Cartesian and non-Cartesian coordinate systems through the use of lattice vectors. This allows for simulating structures with various symmetries, such as hexagonal lattices.

All operations in the module are performed using PyTorch tensors, ensuring compatibility with GPU acceleration and automatic differentiation. This makes the module suitable for gradient-based optimization of photonic structures.

## Main Components

### ShapeGenerator

The main class for generating and manipulating shape masks. It provides methods for creating common shapes and combining them using boolean operations.

```python
class ShapeGenerator:
    """Class to generate binary shape masks for photonic structures with lattice vector support."""
    
    def __init__(self, XO, YO, rdim, lattice_t1=None, lattice_t2=None):
        """Initialize a shape generator with coordinate grids and lattice vectors."""
        # ...
```

#### Initialization

The `ShapeGenerator` class can be initialized in three ways:

1. Directly with coordinate grids:
   ```python
   import torch
   import numpy as np
   from torchrdit.shapes import ShapeGenerator
   
   # Create coordinate grids
   x = torch.linspace(-1, 1, 128)
   y = torch.linspace(-1, 1, 128)
   X, Y = torch.meshgrid(x, y, indexing='ij')
   
   # Initialize shape generator
   shape_gen = ShapeGenerator(X, Y, (128, 128))
   ```

2. From an existing solver using the `from_solver` class method:
   ```python
   from torchrdit.solver import create_solver
   from torchrdit.constants import Algorithm
   from torchrdit.shapes import ShapeGenerator
   
   # Create a solver
   solver = create_solver(algorithm=Algorithm.RDIT, rdim=[512, 512], kdim=[7, 7])
   
   # Create a shape generator from the solver
   shape_gen = ShapeGenerator.from_solver(solver)
   ```

3. Using solver's parameter dictionary with `get_shape_generator_params`:
   ```python
   from torchrdit.solver import create_solver
   from torchrdit.constants import Algorithm
   from torchrdit.shapes import ShapeGenerator
   
   # Create a solver
   solver = create_solver(algorithm=Algorithm.RDIT, rdim=[512, 512], kdim=[7, 7])
   
   # Get parameters from solver and create a shape generator
   params = solver.get_shape_generator_params()
   shape_gen = ShapeGenerator(**params)
   
   # This method is useful when you need to customize parameters
   # before creating the shape generator
   params["tfloat"] = torch.float32  # Change precision if needed
   custom_shape_gen = ShapeGenerator(**params)
   ```

#### Shape Generation Methods

##### generate_circle_mask
```python
def generate_circle_mask(self, center=None, radius=0.1, soft_edge=0.001):
    """Generate a mask for a circle in Cartesian coordinates."""
    # ...
```

Creates a circular mask with the specified center, radius, and edge softness.

##### generate_rectangle_mask
```python
def generate_rectangle_mask(self, center=(0.0, 0.0), width=0.2, height=0.2, angle=0.0, soft_edge=0.001):
    """Generate a mask for a rectangle in Cartesian coordinates."""
    # ...
```

Creates a rectangular mask with the specified center, dimensions, rotation angle, and edge softness.

##### generate_polygon_mask
```python
def generate_polygon_mask(self, polygon_points, center=None, angle=None, invert=False, soft_edge=0.001):
    """Generate a mask for a polygon in Cartesian coordinates."""
    # ...
```

Creates a mask for an arbitrary polygon defined by its vertices.

#### Mask Combination

##### combine_masks
```python
def combine_masks(self, mask1, mask2, operation="union"):
    """Combine two masks using a specified operation."""
    # ...
```

Combines two masks using a boolean operation. Supported operations are:
- `"union"`: Logical OR (maximum) of the masks
- `"intersection"`: Logical AND (minimum) of the masks
- `"difference"`: Absolute difference between the masks
- `"subtract"`: Remove mask2 from mask1

## Examples

### Creating a Circle Mask

```python
import torch
from torchrdit.shapes import ShapeGenerator

# Create coordinate grids
x = torch.linspace(-1, 1, 128)
y = torch.linspace(-1, 1, 128)
X, Y = torch.meshgrid(x, y, indexing='ij')
shape_gen = ShapeGenerator(X, Y, (128, 128))

# Generate a circle mask with hard edges
hard_circle = shape_gen.generate_circle_mask(
    center=(0.2, -0.3),
    radius=0.4,
    soft_edge=0
)

# Generate a circle mask with soft edges
soft_circle = shape_gen.generate_circle_mask(
    center=(0.2, -0.3),
    radius=0.4,
    soft_edge=0.02
)
```

### Creating a Rectangle Mask

```python
# Generate a rectangle mask
rectangle = shape_gen.generate_rectangle_mask(
    center=(0.1, 0.1),
    width=0.5,
    height=0.3,
    angle=45,
    soft_edge=0.01
)
```

### Creating a Polygon Mask

```python
# Create a triangle mask
triangle_points = [(-0.2, -0.2), (0.2, -0.2), (0.0, 0.2)]
triangle = shape_gen.generate_polygon_mask(
    polygon_points=triangle_points,
    soft_edge=0.01
)

# Create a hexagon mask
import numpy as np
n = 6  # hexagon
angles = np.linspace(0, 2*np.pi, n, endpoint=False)
radius = 0.3
hexagon_points = [(radius*np.cos(a), radius*np.sin(a)) for a in angles]
hexagon = shape_gen.generate_polygon_mask(
    polygon_points=hexagon_points,
    center=(0.1, 0.1),
    angle=30
)
```

### Combining Masks

```python
# Create two circular masks
circle1 = shape_gen.generate_circle_mask(center=(-0.1, 0), radius=0.3)
circle2 = shape_gen.generate_circle_mask(center=(0.1, 0), radius=0.3)

# Combine masks using different operations
union = shape_gen.combine_masks(circle1, circle2, operation="union")
intersection = shape_gen.combine_masks(circle1, circle2, operation="intersection")
difference = shape_gen.combine_masks(circle1, circle2, operation="difference")
circle1_minus_circle2 = shape_gen.combine_masks(circle1, circle2, operation="subtract")
```

### Creating Complex Patterns

```python
# Create a pattern of four circles in a square arrangement
c1 = shape_gen.generate_circle_mask(center=[0.2, 0.2], radius=0.1)
c2 = shape_gen.generate_circle_mask(center=[0.2, -0.2], radius=0.1)
c3 = shape_gen.generate_circle_mask(center=[-0.2, 0.2], radius=0.1)
c4 = shape_gen.generate_circle_mask(center=[-0.2, -0.2], radius=0.1)

# Combine all circles
mask = c1
mask = shape_gen.combine_masks(mask, c2, operation='union')
mask = shape_gen.combine_masks(mask, c3, operation='union')
mask = shape_gen.combine_masks(mask, c4, operation='union')

# Add a square in the middle
square = shape_gen.generate_rectangle_mask(width=0.2, height=0.2, angle=0)
final_mask = shape_gen.combine_masks(mask, square, operation='union')
```

### Using Masks in Simulations

```python
from torchrdit.solver import create_solver
from torchrdit.constants import Algorithm
import torch

# Create a solver
solver = create_solver(
    algorithm=Algorithm.RCWA,
    rdim=[512, 512],
    kdim=[7, 7]
)

# Create a shape generator
shape_gen = ShapeGenerator.from_solver(solver)

# Generate a mask
mask = shape_gen.generate_circle_mask(radius=0.3)

# Make the mask differentiable for optimization
mask = mask.clone().detach().requires_grad_(True)

# Apply the mask to a layer
solver.update_er_with_mask(mask=mask, layer_index=0)

# Run the simulation and compute gradients
source = solver.add_source(theta=0, phi=0, pte=1, ptm=0)
results = solver.solve(source)
transmission = results['TRN'][0]
transmission.backward()

# Access gradients for shape optimization
gradient = mask.grad
```

## Common Issues

### Memory Usage

When working with large grid sizes, memory usage can become significant. Consider these tips:
- Use smaller grid sizes during prototyping and increase only when needed
- Release unused tensors to free memory
- If using GPUs with limited memory, consider moving computations to CPU for large grids

### Edge Effects

When using soft edges, be careful with the `soft_edge` parameter:
- Too small values can lead to aliasing effects on coarse grids
- Too large values can cause shapes to lose their definition
- A general guideline is to use `soft_edge` values around 1-5% of the shape's characteristic dimension

### Coordinate Systems

When using non-Cartesian coordinate systems:
- Ensure that lattice vectors are properly defined
- Remember that shape parameters (center, radius, etc.) are in the Cartesian coordinate system
- The coordinate transformation is handled internally by the ShapeGenerator

## See Also
- [Solver Module](Solver) - Core solver functionality
- [Layers Module](Layers) - Layer definitions and operations
- [Utils Module](Utils) - Utility functions

## Keywords
shape, mask, binary mask, photonics, circle, rectangle, polygon, lattice, geometry, structure generation, boolean operations
