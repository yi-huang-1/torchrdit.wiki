# Table of Contents

* [torchrdit.solver](#torchrdit.solver)
  * [SolverObserver](#torchrdit.solver.SolverObserver)
    * [update](#torchrdit.solver.SolverObserver.update)
  * [SolverSubjectMixin](#torchrdit.solver.SolverSubjectMixin)
    * [\_\_init\_\_](#torchrdit.solver.SolverSubjectMixin.__init__)
    * [add\_observer](#torchrdit.solver.SolverSubjectMixin.add_observer)
    * [remove\_observer](#torchrdit.solver.SolverSubjectMixin.remove_observer)
    * [notify\_observers](#torchrdit.solver.SolverSubjectMixin.notify_observers)
  * [create\_solver\_from\_config](#torchrdit.solver.create_solver_from_config)
  * [create\_solver](#torchrdit.solver.create_solver)
  * [FourierBaseSolver](#torchrdit.solver.FourierBaseSolver)
    * [algorithm](#torchrdit.solver.FourierBaseSolver.algorithm)
    * [algorithm](#torchrdit.solver.FourierBaseSolver.algorithm)
    * [lam0](#torchrdit.solver.FourierBaseSolver.lam0)
    * [lam0](#torchrdit.solver.FourierBaseSolver.lam0)
    * [add\_source](#torchrdit.solver.FourierBaseSolver.add_source)
    * [solve](#torchrdit.solver.FourierBaseSolver.solve)
    * [update\_er\_with\_mask](#torchrdit.solver.FourierBaseSolver.update_er_with_mask)
    * [update\_er\_with\_mask\_extern\_NV](#torchrdit.solver.FourierBaseSolver.update_er_with_mask_extern_NV)
    * [update\_layer\_thickness](#torchrdit.solver.FourierBaseSolver.update_layer_thickness)
    * [expand\_dims](#torchrdit.solver.FourierBaseSolver.expand_dims)
  * [RCWASolver](#torchrdit.solver.RCWASolver)
    * [set\_rdit\_order](#torchrdit.solver.RCWASolver.set_rdit_order)
  * [RDITSolver](#torchrdit.solver.RDITSolver)
    * [set\_rdit\_order](#torchrdit.solver.RDITSolver.set_rdit_order)
  * [get\_solver\_builder](#torchrdit.solver.get_solver_builder)
  * [create\_solver\_from\_builder](#torchrdit.solver.create_solver_from_builder)

<a id="torchrdit.solver"></a>

# torchrdit.solver

This file defines all operations related to solver computations.

<a id="torchrdit.solver.SolverObserver"></a>

## SolverObserver Objects

```python
class SolverObserver()
```

Interface for observers that track solver progress.

<a id="torchrdit.solver.SolverObserver.update"></a>

#### update

```python
def update(event_type: str, data: dict) -> None
```

Called when the solver notifies of an event.

**Arguments**:

- `event_type` - The type of event that occurred
- `data` - Additional data related to the event

<a id="torchrdit.solver.SolverSubjectMixin"></a>

## SolverSubjectMixin Objects

```python
class SolverSubjectMixin()
```

Mixin class that allows a solver to notify observers of progress.

<a id="torchrdit.solver.SolverSubjectMixin.__init__"></a>

#### \_\_init\_\_

```python
def __init__()
```

Initialize the observer list.

<a id="torchrdit.solver.SolverSubjectMixin.add_observer"></a>

#### add\_observer

```python
def add_observer(observer: SolverObserver) -> None
```

Add an observer to the notification list.

**Arguments**:

- `observer` - The observer to add

<a id="torchrdit.solver.SolverSubjectMixin.remove_observer"></a>

#### remove\_observer

```python
def remove_observer(observer: SolverObserver) -> None
```

Remove an observer from the notification list.

**Arguments**:

- `observer` - The observer to remove

<a id="torchrdit.solver.SolverSubjectMixin.notify_observers"></a>

#### notify\_observers

```python
def notify_observers(event_type: str, data: dict = None) -> None
```

Notify all observers of an event.

**Arguments**:

- `event_type` - The type of event that occurred
- `data` - Additional data related to the event (default: None)

<a id="torchrdit.solver.create_solver_from_config"></a>

#### create\_solver\_from\_config

```python
def create_solver_from_config(
        config: Union[str, Dict[str, Any]],
        flip: bool = False) -> Union["RCWASolver", "RDITSolver"]
```

Create a solver from a configuration file or dictionary.

<a id="torchrdit.solver.create_solver"></a>

#### create\_solver

```python
def create_solver(
    algorithm: Algorithm = Algorithm.RDIT,
    precision: Precision = Precision.SINGLE,
    lam0: np.ndarray = np.array([1.0]),
    lengthunit: str = 'um',
    rdim: List[int] = [512, 512],
    kdim: List[int] = [3, 3],
    materiallist: List[Any] = [],
    t1: torch.Tensor = torch.tensor([[1.0, 0.0]]),
    t2: torch.Tensor = torch.tensor([[0.0, 1.0]]),
    is_use_FFF: bool = True,
    device: Union[str,
                  torch.device] = 'cpu') -> Union["RCWASolver", "RDITSolver"]
```

Create a solver with the given parameters.

<a id="torchrdit.solver.FourierBaseSolver"></a>

## FourierBaseSolver Objects

```python
class FourierBaseSolver(Cell3D, SolverSubjectMixin)
```

Base Class of Fourier Domain Solver.

This class serves as the foundation for Fourier-based electromagnetic solvers,
providing common functionality and interface for derived solver implementations.

<a id="torchrdit.solver.FourierBaseSolver.algorithm"></a>

#### algorithm

```python
@property
def algorithm()
```

Get the current algorithm.

<a id="torchrdit.solver.FourierBaseSolver.algorithm"></a>

#### algorithm

```python
@algorithm.setter
def algorithm(algorithm)
```

Set the algorithm to use.

<a id="torchrdit.solver.FourierBaseSolver.lam0"></a>

#### lam0

```python
@property
def lam0() -> np.ndarray
```

Get the free space wavelength array.

**Returns**:

  Array of free space wavelengths used in the simulation

<a id="torchrdit.solver.FourierBaseSolver.lam0"></a>

#### lam0

```python
@lam0.setter
def lam0(value: Union[float, np.ndarray]) -> None
```

Set the free space wavelength array.

**Arguments**:

- `value` - New wavelength value(s) to set
  

**Raises**:

- `ValueError` - If the input type is not float or numpy.ndarray

<a id="torchrdit.solver.FourierBaseSolver.add_source"></a>

#### add\_source

```python
def add_source(theta: float,
               phi: float,
               pte: float,
               ptm: float,
               norm_te_dir: str = 'y') -> dict
```

Create and return a source configuration.

Configures the incident electromagnetic wave source for simulation.

**Arguments**:

- `theta` - Incident angle (polar angle) in degrees
- `phi` - Azimuthal angle in degrees
- `pte` - TE polarization amplitude
- `ptm` - TM polarization amplitude
- `norm_te_dir` - Direction of normal component for TE wave ('x', 'y', or 'z')
  

**Returns**:

  Dictionary containing source parameters

<a id="torchrdit.solver.FourierBaseSolver.solve"></a>

#### solve

```python
def solve(source: dict, **kwargs) -> dict
```

Solve the electromagnetic problem using the configured algorithm.

This function prepares the parameters and calls the solving method
for all frequencies.

**Arguments**:

- `source` - Source configuration dictionary
- `**kwargs` - Additional parameters that may be required by specific solvers
  

**Returns**:

  Dictionary containing the solution results

<a id="torchrdit.solver.FourierBaseSolver.update_er_with_mask"></a>

#### update\_er\_with\_mask

```python
def update_er_with_mask(mask: torch.Tensor,
                        layer_index: int,
                        bg_material: str = 'air',
                        method: str = 'FFT') -> None
```

update_er_with_mask.

To update the layer permittivity (or permeability) distribution in a specified layer.

**Arguments**:

- `mask` _torch.Tensor_ - mask, the new binary pattern mask to be updated.
- `layer_index` _int_ - layer_index
- `bg_material` _str_ - bg_material, the background material of the pattern (mask == 0).
- `method` _str_ - method of computing Toeplitz matrix. ['FFT': for all cell type; 'Analytical': only for Cartesian]
  

**Returns**:

  None:

<a id="torchrdit.solver.FourierBaseSolver.update_er_with_mask_extern_NV"></a>

#### update\_er\_with\_mask\_extern\_NV

```python
def update_er_with_mask_extern_NV(mask: torch.Tensor,
                                  nv_vectors: tuple,
                                  layer_index: int,
                                  bg_material: str = 'air',
                                  method: str = 'FFT') -> None
```

update_er_with_mask.

To update the layer permittivity (or permeability) distribution in a specified layer.

**Arguments**:

- `mask` _torch.Tensor_ - mask, the new binary pattern mask to be updated.
- `layer_index` _int_ - layer_index
- `bg_material` _str_ - bg_material, the background material of the pattern (mask == 0).
- `method` _str_ - method of computing Toeplitz matrix. ['FFT': for all cell type; 'Analytical': only for Cartesian]
  

**Returns**:

  None:

<a id="torchrdit.solver.FourierBaseSolver.update_layer_thickness"></a>

#### update\_layer\_thickness

```python
def update_layer_thickness(layer_index: int, thickness: torch.Tensor)
```

update_layer_thickness.

Update the thickness of the specified layer.

**Arguments**:

- `layer_index` _int_ - layer_index
- `thickness` _torch.Tensor_ - thickness

<a id="torchrdit.solver.FourierBaseSolver.expand_dims"></a>

#### expand\_dims

```python
def expand_dims(mat: torch.Tensor) -> Optional[torch.Tensor]
```

Function that expands the input matrix to a standard output dimension without layer information:
(n_freqs, n_harmonics, n_harmonics)

**Arguments**:

- `mat` _torch.Tensor_ - input tensor matrxi

<a id="torchrdit.solver.RCWASolver"></a>

## RCWASolver Objects

```python
class RCWASolver(FourierBaseSolver)
```

RCWASolver.

This is the implemented solver class for RCWA.

<a id="torchrdit.solver.RCWASolver.set_rdit_order"></a>

#### set\_rdit\_order

```python
def set_rdit_order(rdit_order)
```

Set RDIT order.

<a id="torchrdit.solver.RDITSolver"></a>

## RDITSolver Objects

```python
class RDITSolver(FourierBaseSolver)
```

RDITSolver.

This is the implemented solver class for R-DIT.

<a id="torchrdit.solver.RDITSolver.set_rdit_order"></a>

#### set\_rdit\_order

```python
def set_rdit_order(rdit_order)
```

Set RDIT order.

<a id="torchrdit.solver.get_solver_builder"></a>

#### get\_solver\_builder

```python
def get_solver_builder()
```

Get a solver builder for creating a solver with a fluent interface.

<a id="torchrdit.solver.create_solver_from_builder"></a>

#### create\_solver\_from\_builder

```python
def create_solver_from_builder(
    builder_config: Callable[['SolverBuilder'], 'SolverBuilder']
) -> Union["RCWASolver", "RDITSolver"]
```

Create a solver from a builder configuration.

