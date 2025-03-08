# Table of Contents

* [torchrdit.cell](#torchrdit.cell)
  * [ShapeGenerator](#torchrdit.cell.ShapeGenerator)
    * [generate\_circle\_mask](#torchrdit.cell.ShapeGenerator.generate_circle_mask)
    * [generate\_rectangle\_mask](#torchrdit.cell.ShapeGenerator.generate_rectangle_mask)
    * [generate\_polygon\_mask](#torchrdit.cell.ShapeGenerator.generate_polygon_mask)
    * [combine\_masks](#torchrdit.cell.ShapeGenerator.combine_masks)
  * [Cell3D](#torchrdit.cell.Cell3D)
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

<a id="torchrdit.cell.ShapeGenerator"></a>

## ShapeGenerator Objects

```python
class ShapeGenerator()
```

Class to generate binary shape masks

<a id="torchrdit.cell.ShapeGenerator.generate_circle_mask"></a>

#### generate\_circle\_mask

```python
def generate_circle_mask(center=None, radius=0.1)
```

Generate a binary mask for a circle based on real coordinates.

**Arguments**:

- `center` _tuple_ - Real coordinates of the circle center (x, y).
- `radius` _float_ - Radius of the circle in real units.
  

**Returns**:

- `torch.Tensor` - Binary mask for the circle.

<a id="torchrdit.cell.ShapeGenerator.generate_rectangle_mask"></a>

#### generate\_rectangle\_mask

```python
def generate_rectangle_mask(bottom_left=None, top_right=None)
```

Generate a binary mask for a rectangle based on real coordinates.

**Arguments**:

- `bottom_left` _tuple_ - Real coordinates of the bottom-left corner (x, y).
- `top_right` _tuple_ - Real coordinates of the top-right corner (x, y).
  

**Returns**:

- `torch.Tensor` - Binary mask for the rectangle.

<a id="torchrdit.cell.ShapeGenerator.generate_polygon_mask"></a>

#### generate\_polygon\_mask

```python
def generate_polygon_mask(polygon_points, invert=False)
```

Generate a binary mask for a polygon based on real coordinates.

**Arguments**:

- `polygon_points` _list of tuples_ - List of real coordinates of the polygon vertices [(x1, y1), (x2, y2), ...].
- `invert` _bool_ - If True, inverts the mask to fill the outside region.
  

**Returns**:

- `torch.Tensor` - Binary mask for the polygon.

<a id="torchrdit.cell.ShapeGenerator.combine_masks"></a>

#### combine\_masks

```python
def combine_masks(mask1, mask2, operation="union")
```

Combines two binary masks using a specified boolean operation.

**Arguments**:

- `mask1` _torch.Tensor_ - First binary mask.
- `mask2` _torch.Tensor_ - Second binary mask.
- `operation` _str_ - Boolean operation ('union', 'intersection', 'difference', 'subtract').
  

**Returns**:

- `torch.Tensor` - The combined mask.

<a id="torchrdit.cell.Cell3D"></a>

## Cell3D Objects

```python
class Cell3D()
```

Base class of unit cell

<a id="torchrdit.cell.Cell3D.add_materials"></a>

#### add\_materials

```python
def add_materials(material_list: list = [])
```

add_materials.

**Arguments**:

- `material_list` _list_ - material_list

<a id="torchrdit.cell.Cell3D.add_layer"></a>

#### add\_layer

```python
def add_layer(material_name: Any,
              thickness: torch.Tensor,
              is_homogeneous: bool = True,
              is_optimize: bool = False)
```

add_layer.

Add a new layer to the layer_manager instance.

**Arguments**:

- `material_name` _str_ - material_name
- `thickness` _torch.Tensor_ - thickness
- `is_homogeneous` _bool_ - is_homogeneous
- `is_optimize` _bool_ - is_optimize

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

