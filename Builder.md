# Table of Contents

* [torchrdit.builder](#torchrdit.builder)
  * [flip\_config](#torchrdit.builder.flip_config)
  * [SolverBuilder](#torchrdit.builder.SolverBuilder)
    * [\_\_init\_\_](#torchrdit.builder.SolverBuilder.__init__)
    * [with\_algorithm](#torchrdit.builder.SolverBuilder.with_algorithm)
    * [with\_algorithm\_instance](#torchrdit.builder.SolverBuilder.with_algorithm_instance)
    * [with\_precision](#torchrdit.builder.SolverBuilder.with_precision)
    * [with\_wavelengths](#torchrdit.builder.SolverBuilder.with_wavelengths)
    * [with\_length\_unit](#torchrdit.builder.SolverBuilder.with_length_unit)
    * [with\_real\_dimensions](#torchrdit.builder.SolverBuilder.with_real_dimensions)
    * [with\_k\_dimensions](#torchrdit.builder.SolverBuilder.with_k_dimensions)
    * [with\_materials](#torchrdit.builder.SolverBuilder.with_materials)
    * [add\_material](#torchrdit.builder.SolverBuilder.add_material)
    * [with\_lattice\_vectors](#torchrdit.builder.SolverBuilder.with_lattice_vectors)
    * [with\_fff](#torchrdit.builder.SolverBuilder.with_fff)
    * [with\_device](#torchrdit.builder.SolverBuilder.with_device)
    * [with\_rdit\_order](#torchrdit.builder.SolverBuilder.with_rdit_order)
    * [add\_layer](#torchrdit.builder.SolverBuilder.add_layer)
    * [from\_config](#torchrdit.builder.SolverBuilder.from_config)
    * [build](#torchrdit.builder.SolverBuilder.build)

<a id="torchrdit.builder"></a>

# torchrdit.builder

<a id="torchrdit.builder.flip_config"></a>

#### flip\_config

```python
def flip_config(config: Dict[str, Any]) -> Dict[str, Any]
```

Create a flipped version of the configuration (reversed layers).

**Arguments**:

- `config` _Dict[str, Any]_ - Original configuration
  

**Returns**:

  Dict[str, Any]: Flipped configuration

<a id="torchrdit.builder.SolverBuilder"></a>

## SolverBuilder Objects

```python
class SolverBuilder()
```

Builder for creating and configuring solver instances.

<a id="torchrdit.builder.SolverBuilder.__init__"></a>

#### \_\_init\_\_

```python
def __init__()
```

Initialize the builder with default values.

<a id="torchrdit.builder.SolverBuilder.with_algorithm"></a>

#### with\_algorithm

```python
def with_algorithm(algorithm_type: Algorithm) -> 'SolverBuilder'
```

Set the algorithm type.

<a id="torchrdit.builder.SolverBuilder.with_algorithm_instance"></a>

#### with\_algorithm\_instance

```python
def with_algorithm_instance(algorithm: SolverAlgorithm) -> 'SolverBuilder'
```

Set a specific algorithm instance directly.

<a id="torchrdit.builder.SolverBuilder.with_precision"></a>

#### with\_precision

```python
def with_precision(precision: Precision) -> 'SolverBuilder'
```

Set the precision.

<a id="torchrdit.builder.SolverBuilder.with_wavelengths"></a>

#### with\_wavelengths

```python
def with_wavelengths(lam0: Union[float, np.ndarray]) -> 'SolverBuilder'
```

Set the wavelengths to be solved.

<a id="torchrdit.builder.SolverBuilder.with_length_unit"></a>

#### with\_length\_unit

```python
def with_length_unit(unit: str) -> 'SolverBuilder'
```

Set the length unit.

<a id="torchrdit.builder.SolverBuilder.with_real_dimensions"></a>

#### with\_real\_dimensions

```python
def with_real_dimensions(rdim: List[int]) -> 'SolverBuilder'
```

Set the dimensions in real space.

<a id="torchrdit.builder.SolverBuilder.with_k_dimensions"></a>

#### with\_k\_dimensions

```python
def with_k_dimensions(kdim: List[int]) -> 'SolverBuilder'
```

Set the dimensions in k space.

<a id="torchrdit.builder.SolverBuilder.with_materials"></a>

#### with\_materials

```python
def with_materials(materials: List[Any]) -> 'SolverBuilder'
```

Set the list of materials.

<a id="torchrdit.builder.SolverBuilder.add_material"></a>

#### add\_material

```python
def add_material(material: Any) -> 'SolverBuilder'
```

Add a single material to the list.

<a id="torchrdit.builder.SolverBuilder.with_lattice_vectors"></a>

#### with\_lattice\_vectors

```python
def with_lattice_vectors(t1: torch.Tensor,
                         t2: torch.Tensor) -> 'SolverBuilder'
```

Set the lattice vectors.

<a id="torchrdit.builder.SolverBuilder.with_fff"></a>

#### with\_fff

```python
def with_fff(use_fff: bool) -> 'SolverBuilder'
```

Set whether to use Fast Fourier Factorization.

<a id="torchrdit.builder.SolverBuilder.with_device"></a>

#### with\_device

```python
def with_device(device: Union[str, torch.device]) -> 'SolverBuilder'
```

Set the computation device.

<a id="torchrdit.builder.SolverBuilder.with_rdit_order"></a>

#### with\_rdit\_order

```python
def with_rdit_order(order: int) -> 'SolverBuilder'
```

Set the RDIT order (only used for RDIT algorithm).

<a id="torchrdit.builder.SolverBuilder.add_layer"></a>

#### add\_layer

```python
def add_layer(layer_config: Dict[str, Any]) -> 'SolverBuilder'
```

Add a layer configuration to be added after solver creation.

<a id="torchrdit.builder.SolverBuilder.from_config"></a>

#### from\_config

```python
def from_config(config: Union[str, Dict[str, Any]],
                flip: bool = False) -> 'SolverBuilder'
```

Configure the builder from a config file or dictionary.

<a id="torchrdit.builder.SolverBuilder.build"></a>

#### build

```python
def build()
```

Build and return the configured solver.

**Returns**:

  Union[RCWASolver, RDITSolver]: The configured solver instance

