# Table of Contents

* [torchrdit.layers](#torchrdit.layers)
  * [Layer](#torchrdit.layers.Layer)
    * [\_\_init\_\_](#torchrdit.layers.Layer.__init__)
    * [\_\_str\_\_](#torchrdit.layers.Layer.__str__)
    * [thickness](#torchrdit.layers.Layer.thickness)
    * [thickness](#torchrdit.layers.Layer.thickness)
    * [material\_name](#torchrdit.layers.Layer.material_name)
    * [material\_name](#torchrdit.layers.Layer.material_name)
    * [is\_homogeneous](#torchrdit.layers.Layer.is_homogeneous)
    * [is\_dispersive](#torchrdit.layers.Layer.is_dispersive)
    * [is\_dispersive](#torchrdit.layers.Layer.is_dispersive)
    * [is\_optimize](#torchrdit.layers.Layer.is_optimize)
    * [is\_optimize](#torchrdit.layers.Layer.is_optimize)
    * [is\_solved](#torchrdit.layers.Layer.is_solved)
    * [is\_solved](#torchrdit.layers.Layer.is_solved)
  * [LayerBuilder](#torchrdit.layers.LayerBuilder)
    * [create\_layer](#torchrdit.layers.LayerBuilder.create_layer)
    * [update\_thickness](#torchrdit.layers.LayerBuilder.update_thickness)
    * [update\_material\_name](#torchrdit.layers.LayerBuilder.update_material_name)
    * [set\_optimize](#torchrdit.layers.LayerBuilder.set_optimize)
    * [get\_layer\_instance](#torchrdit.layers.LayerBuilder.get_layer_instance)
    * [set\_dispersive](#torchrdit.layers.LayerBuilder.set_dispersive)
  * [HomogeneousLayer](#torchrdit.layers.HomogeneousLayer)
    * [\_\_init\_\_](#torchrdit.layers.HomogeneousLayer.__init__)
    * [\_\_str\_\_](#torchrdit.layers.HomogeneousLayer.__str__)
  * [GratingLayer](#torchrdit.layers.GratingLayer)
    * [\_\_init\_\_](#torchrdit.layers.GratingLayer.__init__)
    * [\_\_str\_\_](#torchrdit.layers.GratingLayer.__str__)
  * [HomogeneousLayerBuilder](#torchrdit.layers.HomogeneousLayerBuilder)
  * [GratingLayerBuilder](#torchrdit.layers.GratingLayerBuilder)
  * [LayerDirector](#torchrdit.layers.LayerDirector)
    * [build\_layer](#torchrdit.layers.LayerDirector.build_layer)
  * [LayerManager](#torchrdit.layers.LayerManager)
    * [add\_layer](#torchrdit.layers.LayerManager.add_layer)
    * [replace\_layer\_to\_homogeneous](#torchrdit.layers.LayerManager.replace_layer_to_homogeneous)
    * [replace\_layer\_to\_grating](#torchrdit.layers.LayerManager.replace_layer_to_grating)
    * [update\_layer\_thickness](#torchrdit.layers.LayerManager.update_layer_thickness)
    * [update\_trn\_layer](#torchrdit.layers.LayerManager.update_trn_layer)
    * [update\_ref\_layer](#torchrdit.layers.LayerManager.update_ref_layer)
    * [ref\_material\_name](#torchrdit.layers.LayerManager.ref_material_name)
    * [trn\_material\_name](#torchrdit.layers.LayerManager.trn_material_name)
    * [is\_ref\_dispersive](#torchrdit.layers.LayerManager.is_ref_dispersive)
    * [is\_trn\_dispersive](#torchrdit.layers.LayerManager.is_trn_dispersive)
    * [nlayer](#torchrdit.layers.LayerManager.nlayer)

<a id="torchrdit.layers"></a>

# torchrdit.layers

This file defines all classes about layers.

<a id="torchrdit.layers.Layer"></a>

## Layer Objects

```python
class Layer(metaclass=ABCMeta)
```

Layer.
This is the base class of Layer objects. This class is abstract.

<a id="torchrdit.layers.Layer.__init__"></a>

#### \_\_init\_\_

```python
@abstractmethod
def __init__(thickness: float = 0.0,
             material_name: str = '',
             is_optimize: bool = False,
             **kwargs) -> None
```

Initialize the Layer instance.

**Arguments**:

- `thickness` _float_ - Thickness of the layer.
- `material_name` _str_ - Name of the material.
- `is_optimize` _bool_ - Flag indicating if the layer is optimized.
- `**kwargs` - Additional keyword arguments.

<a id="torchrdit.layers.Layer.__str__"></a>

#### \_\_str\_\_

```python
@abstractmethod
def __str__() -> str
```

Return a string representation of the layer.

<a id="torchrdit.layers.Layer.thickness"></a>

#### thickness

```python
@property
def thickness() -> float
```

Return the thickness of the layer.

<a id="torchrdit.layers.Layer.thickness"></a>

#### thickness

```python
@thickness.setter
def thickness(thickness: float)
```

Update the thickness of the layer.

**Arguments**:

- `thickness` _float_ - Thickness of the layer.

<a id="torchrdit.layers.Layer.material_name"></a>

#### material\_name

```python
@property
def material_name() -> str
```

Return the name of the material.

<a id="torchrdit.layers.Layer.material_name"></a>

#### material\_name

```python
@material_name.setter
def material_name(material_name: str)
```

Update the name of the material.

**Arguments**:

- `material_name` _str_ - Name of the material.

<a id="torchrdit.layers.Layer.is_homogeneous"></a>

#### is\_homogeneous

```python
@property
def is_homogeneous() -> bool
```

Return the homogeneity flag of the layer.

<a id="torchrdit.layers.Layer.is_dispersive"></a>

#### is\_dispersive

```python
@property
def is_dispersive() -> bool
```

Return the dispersive flag of the layer.

<a id="torchrdit.layers.Layer.is_dispersive"></a>

#### is\_dispersive

```python
@is_dispersive.setter
def is_dispersive(is_dispersive: bool)
```

Set the dispersive flag of the layer.

**Arguments**:

- `is_dispersive` _bool_ - Dispersive flag.

<a id="torchrdit.layers.Layer.is_optimize"></a>

#### is\_optimize

```python
@property
def is_optimize() -> bool
```

Return the optimization flag of the layer.

<a id="torchrdit.layers.Layer.is_optimize"></a>

#### is\_optimize

```python
@is_optimize.setter
def is_optimize(is_optimize: bool)
```

Set the optimization flag of the layer.

**Arguments**:

- `is_optimize` _bool_ - Optimization flag.

<a id="torchrdit.layers.Layer.is_solved"></a>

#### is\_solved

```python
@property
def is_solved() -> bool
```

Return the solved flag of the layer.

<a id="torchrdit.layers.Layer.is_solved"></a>

#### is\_solved

```python
@is_solved.setter
def is_solved(is_solved: bool)
```

Set the solved flag of the layer.

**Arguments**:

- `is_solved` _bool_ - Solved flag.

<a id="torchrdit.layers.LayerBuilder"></a>

## LayerBuilder Objects

```python
class LayerBuilder(metaclass=ABCMeta)
```

LayerBuilder.
This is the base class of the layer builder. This class is abstract.

<a id="torchrdit.layers.LayerBuilder.create_layer"></a>

#### create\_layer

```python
@abstractmethod
def create_layer()
```

create_layer.
abstractmethod of creating layer.

<a id="torchrdit.layers.LayerBuilder.update_thickness"></a>

#### update\_thickness

```python
def update_thickness(thickness)
```

update_thickness.
abstractmethod of updating layer thickness.

**Arguments**:

  thickness:

<a id="torchrdit.layers.LayerBuilder.update_material_name"></a>

#### update\_material\_name

```python
def update_material_name(material_name)
```

update_material_name.
abstractmethod of updating material type.

**Arguments**:

  material_name:

<a id="torchrdit.layers.LayerBuilder.set_optimize"></a>

#### set\_optimize

```python
def set_optimize(is_optimize)
```

set_optimize.
abstractmethod of setting layer to be optimized.

**Arguments**:

  is_optimize:

<a id="torchrdit.layers.LayerBuilder.get_layer_instance"></a>

#### get\_layer\_instance

```python
def get_layer_instance()
```

get_layer_instance.
abstractmethod of getting layer object.

<a id="torchrdit.layers.LayerBuilder.set_dispersive"></a>

#### set\_dispersive

```python
def set_dispersive(is_dispersive)
```

set_dispersive.
abstractmethod of set meterial dispersive.

**Arguments**:

  is_dispersive:

<a id="torchrdit.layers.HomogeneousLayer"></a>

## HomogeneousLayer Objects

```python
class HomogeneousLayer(Layer)
```

HomogeneousLayer.
This class represents a homogeneous layer.

<a id="torchrdit.layers.HomogeneousLayer.__init__"></a>

#### \_\_init\_\_

```python
def __init__(thickness: float = 0.0,
             material_name: str = '',
             is_optimize: bool = False,
             **kwargs) -> None
```

Initialize the HomogeneousLayer instance.

**Arguments**:

- `thickness` _float_ - Thickness of the layer.
- `material_name` _str_ - Name of the material.
- `is_optimize` _bool_ - Flag indicating if the layer is optimized.
- `**kwargs` - Additional keyword arguments.

<a id="torchrdit.layers.HomogeneousLayer.__str__"></a>

#### \_\_str\_\_

```python
def __str__() -> str
```

Return a string representation of the homogeneous layer.

<a id="torchrdit.layers.GratingLayer"></a>

## GratingLayer Objects

```python
class GratingLayer(Layer)
```

GratingLayer.
This class represents a grating layer.

<a id="torchrdit.layers.GratingLayer.__init__"></a>

#### \_\_init\_\_

```python
def __init__(thickness: float = 0.0,
             material_name: str = '',
             is_optimize: bool = False,
             **kwargs) -> None
```

Initialize the GratingLayer instance.

**Arguments**:

- `thickness` _float_ - Thickness of the layer.
- `material_name` _str_ - Name of the material.
- `is_optimize` _bool_ - Flag indicating if the layer is optimized.
- `**kwargs` - Additional keyword arguments.

<a id="torchrdit.layers.GratingLayer.__str__"></a>

#### \_\_str\_\_

```python
def __str__() -> str
```

Return a string representation of the grating layer.

<a id="torchrdit.layers.HomogeneousLayerBuilder"></a>

## HomogeneousLayerBuilder Objects

```python
class HomogeneousLayerBuilder(LayerBuilder)
```

HomogeneousLayerBuilder.
This class defines the builder for HomogeneousLayer.

<a id="torchrdit.layers.GratingLayerBuilder"></a>

## GratingLayerBuilder Objects

```python
class GratingLayerBuilder(HomogeneousLayerBuilder)
```

GratingLayerBuilder.
This class defines the builder for GratingLayer.

<a id="torchrdit.layers.LayerDirector"></a>

## LayerDirector Objects

```python
class LayerDirector()
```

LayerDirector.
This class defines the director class for layer builders.

<a id="torchrdit.layers.LayerDirector.build_layer"></a>

#### build\_layer

```python
def build_layer(layer_type,
                thickness,
                material_name,
                is_optimize=False,
                is_dispersive=False) -> Layer
```

build_layer.
This function runs the actual building process for different types of layers.

**Arguments**:

  layer_type:
  thickness:
  material_name:
  is_optimize:
  is_dispersive:
  

**Returns**:

  Layer:

<a id="torchrdit.layers.LayerManager"></a>

## LayerManager Objects

```python
class LayerManager()
```

LayerManager.

A class to manage layer instances.

<a id="torchrdit.layers.LayerManager.add_layer"></a>

#### add\_layer

```python
@tensor_params_check(check_start_index=2, check_stop_index=2)
def add_layer(layer_type,
              thickness,
              material_name,
              is_optimize=False,
              is_dispersive=False)
```

add_layer.
This function adds new layer object to the layer manager.

**Arguments**:

  layer_type:
  thickness:
  material_name:
  is_optimize:
  is_dispersive:

<a id="torchrdit.layers.LayerManager.replace_layer_to_homogeneous"></a>

#### replace\_layer\_to\_homogeneous

```python
def replace_layer_to_homogeneous(layer_index)
```

replace_layer_to_homogeneous.
This fucntion change the type of the layer to homogenous.

**Arguments**:

  layer_index:

<a id="torchrdit.layers.LayerManager.replace_layer_to_grating"></a>

#### replace\_layer\_to\_grating

```python
def replace_layer_to_grating(layer_index)
```

replace_layer_to_grating.
This fucntion change the type of the layer to grating.

**Arguments**:

  layer_index:

<a id="torchrdit.layers.LayerManager.update_layer_thickness"></a>

#### update\_layer\_thickness

```python
@tensor_params_check(check_start_index=2, check_stop_index=2)
def update_layer_thickness(layer_index, thickness)
```

update_layer_thickness.
This function updates the thickness of the layer.

**Arguments**:

  layer_index:
  thickness:

<a id="torchrdit.layers.LayerManager.update_trn_layer"></a>

#### update\_trn\_layer

```python
def update_trn_layer(material_name: str, is_dispersive: bool)
```

update_trn_layer.
This function updates the transmission layer.

**Arguments**:

- `material_name` _str_ - material_name
- `is_dispersive` _bool_ - is_dispersive

<a id="torchrdit.layers.LayerManager.update_ref_layer"></a>

#### update\_ref\_layer

```python
def update_ref_layer(material_name: str, is_dispersive: bool)
```

update_ref_layer.
This function updates the reflection layer.

**Arguments**:

- `material_name` _str_ - material_name
- `is_dispersive` _bool_ - is_dispersive

<a id="torchrdit.layers.LayerManager.ref_material_name"></a>

#### ref\_material\_name

```python
@property
def ref_material_name() -> str
```

ref_material_name.
returns the material name of the reflection layer.

**Arguments**:

  

**Returns**:

  str:

<a id="torchrdit.layers.LayerManager.trn_material_name"></a>

#### trn\_material\_name

```python
@property
def trn_material_name() -> str
```

trn_material_name.
returns the material name of the transmission layer.

**Arguments**:

  

**Returns**:

  str:

<a id="torchrdit.layers.LayerManager.is_ref_dispersive"></a>

#### is\_ref\_dispersive

```python
@property
def is_ref_dispersive() -> bool
```

is_ref_dispersive.
returns whether reflection layer material is dispersive.

**Arguments**:

  

**Returns**:

  bool:

<a id="torchrdit.layers.LayerManager.is_trn_dispersive"></a>

#### is\_trn\_dispersive

```python
@property
def is_trn_dispersive() -> bool
```

is_trn_dispersive.
returns whether transmission layer material is dispersive.

**Arguments**:

  

**Returns**:

  bool:

<a id="torchrdit.layers.LayerManager.nlayer"></a>

#### nlayer

```python
@property
def nlayer() -> int
```

nlayer.
return number of layers in the model.

**Arguments**:

  

**Returns**:

  int:

