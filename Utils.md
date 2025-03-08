# Table of Contents

* [torchrdit.utils](#torchrdit.utils)
  * [tensor\_params\_check](#torchrdit.utils.tensor_params_check)
  * [EigComplex](#torchrdit.utils.EigComplex)
  * [create\_material](#torchrdit.utils.create_material)
  * [blockmat2x2](#torchrdit.utils.blockmat2x2)
  * [init\_smatrix](#torchrdit.utils.init_smatrix)
  * [redhstar](#torchrdit.utils.redhstar)
  * [operator\_blur](#torchrdit.utils.operator_blur)
  * [operator\_proj](#torchrdit.utils.operator_proj)
  * [blur\_filter](#torchrdit.utils.blur_filter)
  * [to\_diag\_util](#torchrdit.utils.to_diag_util)

<a id="torchrdit.utils"></a>

# torchrdit.utils

This file defines some helper function.

<a id="torchrdit.utils.tensor_params_check"></a>

#### tensor\_params\_check

```python
def tensor_params_check(func: Optional[FuncType] = None,
                        check_start_index: int = 1,
                        check_stop_index: int = 1) -> FuncType
```

tensor_params_check. This function is used for checking input parameters.

**Arguments**:

- `func` _Optional[FuncType]_ - func, fucntions to be checked.
- `check_start_index` _int_ - check_start_index, index of the first parameter to be checked.
- `check_stop_index` _int_ - check_stop_index, index of the last parameter to be checked.
  

**Returns**:

  FuncType:

<a id="torchrdit.utils.EigComplex"></a>

## EigComplex Objects

```python
class EigComplex(torch.autograd.Function)
```

EigComplex.
This class are used for differentiable eigen-decomposition.
Reference: https://doi.org/10.1038/s42005-021-00568-6

<a id="torchrdit.utils.create_material"></a>

#### create\_material

```python
def create_material(name: str = 'material1',
                    permittivity: float = 1.0,
                    permeability: float = 1.0,
                    dielectric_dispersion: bool = False,
                    user_dielectric_file: str = None,
                    data_format: str = 'freq-eps',
                    data_unit: str = 'thz',
                    max_poly_fit_order: int = 10)
```

create_material.
This function returns material objects for solver.

**Arguments**:

- `name` _str_ - name of the material.
- `permittivity` _float_ - permittivity of the material (if non-dispersive)
- `permeability` _float_ - permeability of the material (if non-dispersive)
- `dielectric_dispersion` _bool_ - dielectric_dispersion (true if meterial is dispersive)
- `user_dielectric_file` _str_ - user_dielectric_file (valid for dispersive material)
- `data_format` _str_ - data_format ['freq-eps', 'wl-eps', 'freq-nk', 'wl-nk']
- `data_unit` _str_ - data_unit, unit of the frequency of wavelength
- `max_poly_fit_order` _int_ - max_poly_fit_order, max polynomial fitting order

<a id="torchrdit.utils.blockmat2x2"></a>

#### blockmat2x2

```python
def blockmat2x2(mlist: list)
```

Concatnates block matrices from the given 2 x 2 list.

**Arguments**:

- `mlist` _list_ - list with tensors.
  
  X = [xa, xb;
  xc,  xd]

<a id="torchrdit.utils.init_smatrix"></a>

#### init\_smatrix

```python
def init_smatrix(shape: Tuple,
                 dtype: torch.dtype,
                 device: Union[str, torch.device] = 'cpu')
```

init_smatrix.
This function initializes and returns a scattering matrix

**Arguments**:

- `shape` _Tuple_ - shape
- `dtype` _torch.dtype_ - dtype
- `device` _Union[str, torch.device]_ - device

<a id="torchrdit.utils.redhstar"></a>

#### redhstar

```python
def redhstar(smat_a: dict,
             smat_b: dict,
             tcomplex: torch.dtype = torch.complex64) -> dict
```

redhstar.
This fucntion returns the Redheffer star product of two s-matrices.

**Arguments**:

- `smat_a` _dict_ - smat_a
- `smat_b` _dict_ - smat_b
- `tcomplex` _torch.dtype_ - tcomplex
  

**Returns**:

  dict:

<a id="torchrdit.utils.operator_blur"></a>

#### operator\_blur

```python
def operator_blur(rho: torch.Tensor,
                  radius: int = 2,
                  num_blur: int = 1,
                  device: torch.device = torch.device('cpu'),
                  tfloat: torch.dtype = torch.float32) -> torch.Tensor
```

operator_blur.
Blur operator implemented via two-dimensional convolution

**Arguments**:

- `rho` _torch.Tensor_ - rho
- `radius` _int_ - radius
- `num_blur` _int_ - num_blur
- `device` _torch.device_ - device
- `tfloat` _torch.dtype_ - tfloat
  

**Returns**:

  torch.Tensor:

<a id="torchrdit.utils.operator_proj"></a>

#### operator\_proj

```python
def operator_proj(rho: torch.Tensor,
                  eta: float = 0.5,
                  beta: int = 100,
                  num_proj: int = 1) -> torch.Tensor
```

operator_proj.
This function makes the density projection.

**Arguments**:

- `rho` _torch.Tensor_ - rho
- `eta` _float_ - eta, the center of the projection between 0 and 1.
- `beta` _int_ - beta, strength of the projection.
- `num_proj` _int_ - num_proj, number of projections to be applied.
  

**Returns**:

  torch.Tensor:

<a id="torchrdit.utils.blur_filter"></a>

#### blur\_filter

```python
def blur_filter(rho: torch.Tensor,
                radius: int = 2,
                num_blur: int = 1,
                beta: int = 100,
                eta: float = 0.5,
                num_proj: int = 1,
                device: torch.device = torch.device('cpu'),
                tfloat: torch.dtype = torch.float32)
```

blur_filter.
This function makes the blur filtering and projections.

**Arguments**:

- `rho` _torch.Tensor_ - rho
- `radius` _int_ - radius
- `num_blur` _int_ - num_blur
- `beta` _int_ - beta, strength of the projection.
- `eta` _float_ - eta, the center of the projection between 0 and 1.
- `num_proj` _int_ - num_proj, number of projections to be applied.
- `device` _torch.device_ - device
- `tfloat` _torch.dtype_ - tfloat

<a id="torchrdit.utils.to_diag_util"></a>

#### to\_diag\_util

```python
def to_diag_util(input_mat: torch.Tensor, kdim: List[int]) -> torch.Tensor
```

Convert a vector to a diagonal matrix.

**Arguments**:

- `input_mat` _torch.Tensor_ - Input matrix/vector to be converted to diagonal
- `kdim` _List[int]_ - Dimensions in k space [kH, kW]
  

**Returns**:

- `torch.Tensor` - Diagonal matrix representation

