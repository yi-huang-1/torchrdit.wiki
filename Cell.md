# Table of Contents

* [torchrdit.cell](#torchrdit.cell)
  * [CellType](#torchrdit.cell.CellType)
  * [ShapeGenerator](#torchrdit.cell.ShapeGenerator)
    * [\_\_init\_\_](#torchrdit.cell.ShapeGenerator.__init__)
    * [generate\_circle\_mask](#torchrdit.cell.ShapeGenerator.generate_circle_mask)
    * [generate\_rectangle\_mask](#torchrdit.cell.ShapeGenerator.generate_rectangle_mask)
    * [generate\_polygon\_mask](#torchrdit.cell.ShapeGenerator.generate_polygon_mask)
    * [combine\_masks](#torchrdit.cell.ShapeGenerator.combine_masks)
  * [Cell3D](#torchrdit.cell.Cell3D)
    * [\_\_init\_\_](#torchrdit.cell.Cell3D.__init__)
    * [get\_circle\_mask](#torchrdit.cell.Cell3D.get_circle_mask)
    * [get\_rectangle\_mask](#torchrdit.cell.Cell3D.get_rectangle_mask)
    * [get\_polygon\_mask](#torchrdit.cell.Cell3D.get_polygon_mask)
    * [combine\_masks](#torchrdit.cell.Cell3D.combine_masks)
    * [add\_materials](#torchrdit.cell.Cell3D.add_materials)
    * [add\_layer](#torchrdit.cell.Cell3D.add_layer)
    * [layers](#torchrdit.cell.Cell3D.layers)
    * [update\_trn\_material](#torchrdit.cell.Cell3D.update_trn_material)
    * [update\_ref\_material](#torchrdit.cell.Cell3D.update_ref_material)
    * [get\_layer\_structure](#torchrdit.cell.Cell3D.get_layer_structure)
    * [get\_layout](#torchrdit.cell.Cell3D.get_layout)
    * [er1](#torchrdit.cell.Cell3D.er1)
    * [er2](#torchrdit.cell.Cell3D.er2)
    * [ur1](#torchrdit.cell.Cell3D.ur1)
    * [ur2](#torchrdit.cell.Cell3D.ur2)
    * [lengthunit](#torchrdit.cell.Cell3D.lengthunit)

<a id="torchrdit.cell"></a>

# torchrdit.cell

This file defines classes for models to be simulated.

<a id="torchrdit.cell.CellType"></a>

## CellType Objects

```python
class CellType()
```

Enumeration of supported cell geometry types in TorchRDIT.

This class defines the types of coordinate systems that can be used for
the unit cell in electromagnetic simulations:

- Cartesian: Standard Cartesian coordinate system with rectangular grid
- Other: Alternative coordinate systems (e.g., for non-rectangular lattices)

These cell types affect how coordinates are interpreted and how the
Fourier transforms are computed in the simulation.

<a id="torchrdit.cell.ShapeGenerator"></a>

## ShapeGenerator Objects

```python
class ShapeGenerator()
```

Class to generate binary shape masks for photonic structures.

This class provides methods to create binary masks representing various geometric 
shapes (circles, rectangles, polygons) that can be used to define material 
distributions in photonic structures. These masks are used in the 
electromagnetic solver to specify regions with different material properties.

The coordinates for these shapes are defined in a real-space coordinate system,
which is mapped to the computational grid defined by rdim.

<a id="torchrdit.cell.ShapeGenerator.__init__"></a>

#### \_\_init\_\_

```python
def __init__(XO: torch.Tensor, YO: torch.Tensor, rdim: Tuple[int, int])
```

Initialize a shape generator with coordinate grids.

**Arguments**:

- `XO` - Tensor containing the x-coordinates of each point in the grid.
  This should be a 2D tensor with the same shape as the computational grid.
- `YO` - Tensor containing the y-coordinates of each point in the grid.
  This should be a 2D tensor with the same shape as the computational grid.
- `rdim` - Dimensions of the real-space grid as (height, width).
  This determines the resolution of the generated masks.
  

**Notes**:

  The XO and YO tensors typically come from a meshgrid operation and
  represent the real-space coordinates corresponding to each grid point.

<a id="torchrdit.cell.ShapeGenerator.generate_circle_mask"></a>

#### generate\_circle\_mask

```python
def generate_circle_mask(center=None, radius=0.1)
```

Generate a binary mask for a circle.

Creates a binary mask (0s and 1s) where points inside the specified circle
are set to 1 and points outside are set to 0. The circle is defined by its
center and radius in the real coordinate system.

**Arguments**:

- `center` - Tuple of (x, y) real coordinates of the circle center.
  If None, the center of the computational domain is used.
- `radius` - Radius of the circle in real units.
  Default is 0.1.
  

**Returns**:

- `torch.Tensor` - Binary mask with 1s inside the circle and 0s outside.
  Has shape self.rdim and device matching self.X_real.
  

**Example**:

    ```python
    # Create a circle in the center with radius 0.2
    generator = ShapeGenerator(X_grid, Y_grid, (512, 512))
    circle_mask = generator.generate_circle_mask(center=(0, 0), radius=0.2)
    ```

<a id="torchrdit.cell.ShapeGenerator.generate_rectangle_mask"></a>

#### generate\_rectangle\_mask

```python
def generate_rectangle_mask(bottom_left=None, top_right=None)
```

Generate a binary mask for a rectangle.

Creates a binary mask (0s and 1s) where points inside the specified rectangle
are set to 1 and points outside are set to 0. The rectangle is defined by its
bottom-left and top-right corners in the real coordinate system.

**Arguments**:

- `bottom_left` - Tuple of (x, y) real coordinates of the bottom-left corner.
  If None, the minimum coordinates in the domain are used.
- `top_right` - Tuple of (x, y) real coordinates of the top-right corner.
  If None, the maximum coordinates in the domain are used.
  

**Returns**:

- `torch.Tensor` - Binary mask with 1s inside the rectangle and 0s outside.
  Has shape self.rdim and dtype torch.uint8.
  

**Example**:

    ```python
    # Create a rectangle from (-0.5, -0.5) to (0.5, 0.5)
    generator = ShapeGenerator(X_grid, Y_grid, (512, 512))
    rect_mask = generator.generate_rectangle_mask(
        bottom_left=(-0.5, -0.5), 
        top_right=(0.5, 0.5)
    )
    ```

<a id="torchrdit.cell.ShapeGenerator.generate_polygon_mask"></a>

#### generate\_polygon\_mask

```python
def generate_polygon_mask(polygon_points, invert=False)
```

Generate a binary mask for an arbitrary polygon.

Creates a binary mask (0s and 1s) where points inside the specified polygon
are set to 1 and points outside are set to 0. The polygon is defined by its
vertices in the real coordinate system.

This method uses matplotlib's Path for efficient point-in-polygon testing,
making it suitable for complex polygons with many vertices.

**Arguments**:

- `polygon_points` - List of (x, y) tuples representing the vertices of the polygon
  in real coordinates. The vertices should be ordered to form a
  valid polygon (either clockwise or counterclockwise).
- `invert` - If True, inverts the mask so that points outside the polygon are 1
  and points inside are 0. Default is False.
  

**Returns**:

- `torch.Tensor` - Binary mask with 1s inside the polygon and 0s outside
  (or the inverse if invert=True). Has shape self.rdim and
  dtype torch.uint8.
  

**Example**:

    ```python
    # Create a triangle mask
    generator = ShapeGenerator(X_grid, Y_grid, (512, 512))
    triangle_points = [(0, 0), (0.5, 0.5), (0, 0.5)]
    triangle_mask = generator.generate_polygon_mask(triangle_points)
    ```

<a id="torchrdit.cell.ShapeGenerator.combine_masks"></a>

#### combine\_masks

```python
def combine_masks(mask1, mask2, operation="union")
```

Combine two binary masks using a specified boolean operation.

This method allows for combining multiple shape masks to create more complex
geometries. The available operations are:

- 'union': Returns points that are in either mask (OR operation)
- 'intersection': Returns points that are in both masks (AND operation)
- 'difference': Returns points that are in either mask but not both (XOR operation)
- 'subtract': Returns points that are in mask1 but not in mask2

**Arguments**:

- `mask1` - First binary mask (torch.Tensor of dtype torch.uint8)
- `mask2` - Second binary mask (torch.Tensor of dtype torch.uint8)
- `operation` - String specifying the boolean operation to perform.
  Must be one of 'union', 'intersection', 'difference', or 'subtract'.
  Default is 'union'.
  

**Returns**:

- `torch.Tensor` - The combined binary mask with the same shape and dtype as the inputs.
  

**Raises**:

- `ValueError` - If an invalid operation is specified.
  

**Example**:

    ```python
    # Create two circle masks and combine them
    generator = ShapeGenerator(X_grid, Y_grid, (512, 512))
    circle1 = generator.generate_circle_mask(center=(-0.2, 0), radius=0.3)
    circle2 = generator.generate_circle_mask(center=(0.2, 0), radius=0.3)

    # Create a mask resembling a figure-8
    figure8 = generator.combine_masks(circle1, circle2, operation="union")

    # Create a lens shape (only where the circles overlap)
    lens = generator.combine_masks(circle1, circle2, operation="intersection")
    ```

<a id="torchrdit.cell.Cell3D"></a>

## Cell3D Objects

```python
class Cell3D()
```

Base class for defining 3D unit cells in electromagnetic simulations.

The Cell3D class provides the foundational structure for defining and managing
the geometric and material properties of a unit cell in TorchRDIT. It handles:

- Setting up the computational grid in real and Fourier space
- Managing material properties and layers
- Creating and manipulating binary shape masks for complex geometries
- Tracking reference and transmission materials
- Providing coordinate transformation utilities

This class serves as a base for the FourierBaseSolver class and provides all the
necessary functionality to define the structure being simulated, including
material layers, shapes, and boundary conditions.

Material properties can be specified either as static values or as wavelength-dependent
(dispersive) models, supporting both simple and complex electromagnetic simulations.

**Attributes**:

- `cell_type` - Type of coordinate system (Cartesian or Other)
  tcomplex, tfloat, tint, nfloat: Data type definitions for consistency
- `layer_manager` - Manager for handling the layers in the structure

<a id="torchrdit.cell.Cell3D.__init__"></a>

#### \_\_init\_\_

```python
def __init__(lengthunit: str = 'um',
             rdim: List[int] = [512, 512],
             kdim: List[int] = [3, 3],
             materiallist: List[MaterialClass] = [],
             t1: torch.Tensor = torch.tensor([[1.0, 0.0]]),
             t2: torch.Tensor = torch.tensor([[0.0, 1.0]]),
             device: Union[str, torch.device] = 'cpu') -> None
```

Initialize a Cell3D object with geometric and material properties.

This constructor sets up the computational grid in both real and Fourier space,
initializes materials, and creates a coordinate system based on the
provided lattice vectors. It also initializes the layer manager for handling
material layers in the structure.

**Arguments**:

- `lengthunit` - Unit of length for all dimensions in the simulation.
  Common values: 'um' (micrometers), 'nm' (nanometers).
  Default is 'um'.
- `rdim` - Dimensions of the real-space grid as [height, width].
  This determines the spatial resolution of the simulation.
  Default is [512, 512].
- `kdim` - Dimensions in Fourier space as [kheight, kwidth].
  This determines the number of Fourier harmonics used in the simulation.
  Default is [3, 3].
- `materiallist` - List of material objects to be used in the simulation.
  Each material should be an instance of MaterialClass.
  Default is an empty list.
- `t1` - First lattice vector defining the unit cell.
  Default is [[1.0, 0.0]] (unit vector in x-direction).
- `t2` - Second lattice vector defining the unit cell.
  Default is [[0.0, 1.0]] (unit vector in y-direction).
- `device` - The device to run computations on ('cpu' or 'cuda').
  Default is 'cpu'.
  

**Raises**:

- `ValueError` - If any of the input parameters have invalid values or formats.
  

**Notes**:

  - The default configuration creates a square unit cell with dimensions 1×1.
  - Air is automatically added as a default material if not included in materiallist.
  - The real space coordinates range from -0.5 to 0.5 (in cell units) and
  are then transformed using the lattice vectors.

<a id="torchrdit.cell.Cell3D.get_circle_mask"></a>

#### get\_circle\_mask

```python
def get_circle_mask(center=(0, 0), radius=20)
```

Generate a binary mask for a circle.

Convenience method that wraps ShapeGenerator.generate_circle_mask.
See that method for detailed documentation.

**Arguments**:

- `center` - Tuple of (x, y) coordinates for the circle center.
  Default is (0, 0).
- `radius` - Radius of the circle in real units.
  Default is 20.
  

**Returns**:

- `torch.Tensor` - Binary mask with 1s inside the circle and 0s outside.

<a id="torchrdit.cell.Cell3D.get_rectangle_mask"></a>

#### get\_rectangle\_mask

```python
def get_rectangle_mask(bottom_left=(50, 50), top_right=(100, 100))
```

Generate a binary mask for a rectangle.

Convenience method that wraps ShapeGenerator.generate_rectangle_mask.
See that method for detailed documentation.

**Arguments**:

- `bottom_left` - Tuple of (x, y) coordinates for the bottom-left corner.
  Default is (50, 50).
- `top_right` - Tuple of (x, y) coordinates for the top-right corner.
  Default is (100, 100).
  

**Returns**:

- `torch.Tensor` - Binary mask with 1s inside the rectangle and 0s outside.

<a id="torchrdit.cell.Cell3D.get_polygon_mask"></a>

#### get\_polygon\_mask

```python
def get_polygon_mask(polygon_points, invert=False)
```

Generate a binary mask for a polygon.

Convenience method that wraps ShapeGenerator.generate_polygon_mask.
See that method for detailed documentation.

**Arguments**:

- `polygon_points` - List of (x, y) tuples representing the vertices of the polygon.
- `invert` - If True, inverts the mask (1s outside, 0s inside).
  Default is False.
  

**Returns**:

- `torch.Tensor` - Binary mask with 1s inside the polygon and 0s outside
  (or the inverse if invert=True).

<a id="torchrdit.cell.Cell3D.combine_masks"></a>

#### combine\_masks

```python
def combine_masks(mask1, mask2, operation="union")
```

Combine two binary masks using a boolean operation.

Convenience method that wraps ShapeGenerator.combine_masks.
See that method for detailed documentation.

**Arguments**:

- `mask1` - First binary mask.
- `mask2` - Second binary mask.
- `operation` - String specifying the boolean operation ('union', 'intersection',
  'difference', or 'subtract'). Default is 'union'.
  

**Returns**:

- `torch.Tensor` - The combined binary mask.

<a id="torchrdit.cell.Cell3D.add_materials"></a>

#### add\_materials

```python
def add_materials(material_list: list = [])
```

Add materials to the solver's material library.

This method adds one or more materials to the solver's internal material
library, making them available for use in layers. Materials can be either
non-dispersive (constant properties) or dispersive (wavelength-dependent).

Materials must be instances of the MaterialClass, which can be created
using the create_material utility function.

**Arguments**:

- `material_list` - List of MaterialClass instances to add to the material library.
  Each material should have a unique name that will be used to
  reference it when creating layers.
  

**Example**:

    ```python
    # Create and add materials
    silicon = create_material(name='silicon', permittivity=11.7)
    sio2 = create_material(name='sio2', permittivity=2.25)

    # Add materials to the solver
    solver.add_materials([silicon, sio2])

    # Now these materials can be used in layers
    solver.add_layer(material_name='silicon', thickness=torch.tensor(0.2))
    ```
  

**Notes**:

  The 'air' material (permittivity=1.0) is automatically added to all
  solvers by default and does not need to be explicitly added.

<a id="torchrdit.cell.Cell3D.add_layer"></a>

#### add\_layer

```python
def add_layer(material_name: Any,
              thickness: torch.Tensor,
              is_homogeneous: bool = True,
              is_optimize: bool = False)
```

Add a new material layer to the structure.

This method adds a layer with specified material and thickness to the
simulation structure. Layers are stacked in the order they are added,
with the first layer added being at the bottom of the stack (closest to
the reference region) and subsequent layers building upward.

The layer can be either homogeneous (uniform material throughout) or
non-homogeneous (patterned, with material distribution defined by a mask).
For non-homogeneous layers, you need to call update_er_with_mask() after
adding the layer to define the material distribution.

**Arguments**:

- `material_name` - Name of the material for this layer, or a MaterialClass instance.
  Must be a material that exists in the material library.
- `thickness` - Thickness of the layer as a torch.Tensor.
  The units are determined by the lengthunit parameter of the solver.
- `is_homogeneous` - Whether the layer has uniform material properties (True) or
  is patterned with a spatial distribution (False).
  Default is True.
- `is_optimize` - Whether this layer's parameters (e.g., thickness) should be
  included in optimization. Set to True if you plan to optimize
  this layer's properties. Default is False.
  

**Raises**:

- `RuntimeError` - If the specified material does not exist in the material library.
  

**Example**:

    ```python
    # Add a homogeneous silicon layer with thickness 0.2 μm
    solver.add_layer(material_name='silicon', thickness=torch.tensor(0.2))

    # Add a patterned layer with silicon as the base material
    solver.add_layer(material_name='silicon', thickness=torch.tensor(0.1), 
                   is_homogeneous=False)

    # Define the pattern using a mask (e.g., a circle of silicon in air)
    mask = solver.get_circle_mask(center=(0, 0), radius=0.25)
    solver.update_er_with_mask(mask=mask, layer_index=1, bg_material='air')
    ```

<a id="torchrdit.cell.Cell3D.layers"></a>

#### layers

```python
@property
def layers()
```

layers.

Returns all created layers in the layer_manager instance.

<a id="torchrdit.cell.Cell3D.update_trn_material"></a>

#### update\_trn\_material

```python
def update_trn_material(trn_material: Any) -> None
```

update_trn_material.

Updates the material of the transmission layer.

**Arguments**:

- `trn_material` _str_ - trn_material
  

**Returns**:

  None:

<a id="torchrdit.cell.Cell3D.update_ref_material"></a>

#### update\_ref\_material

```python
def update_ref_material(ref_material: Any) -> None
```

update_ref_material.

Updates the material of the reflection layer.

**Arguments**:

- `ref_material` _str_ - ref_material

<a id="torchrdit.cell.Cell3D.get_layer_structure"></a>

#### get\_layer\_structure

```python
def get_layer_structure()
```

get_layer_structure.

Prints information of all layers.

<a id="torchrdit.cell.Cell3D.get_layout"></a>

#### get\_layout

```python
def get_layout() -> Tuple[torch.Tensor, torch.Tensor]
```

get_layout.

Returns the layout matrices of the cell.

**Arguments**:

  

**Returns**:

  Tuple[torch.Tensor, torch.Tensor]:

<a id="torchrdit.cell.Cell3D.er1"></a>

#### er1

```python
@property
def er1()
```

er1.
attribute.

<a id="torchrdit.cell.Cell3D.er2"></a>

#### er2

```python
@property
def er2()
```

er2.
attribute.

<a id="torchrdit.cell.Cell3D.ur1"></a>

#### ur1

```python
@property
def ur1()
```

ur1.
attribute.

<a id="torchrdit.cell.Cell3D.ur2"></a>

#### ur2

```python
@property
def ur2()
```

ur2.
attribute.

<a id="torchrdit.cell.Cell3D.lengthunit"></a>

#### lengthunit

```python
@property
def lengthunit()
```

lengthunit.
attribute.

