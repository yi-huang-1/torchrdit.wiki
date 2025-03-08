# Table of Contents

* [torchrdit.materials](#torchrdit.materials)
  * [MaterialClass](#torchrdit.materials.MaterialClass)
    * [\_\_init\_\_](#torchrdit.materials.MaterialClass.__init__)
    * [isdispersive\_er](#torchrdit.materials.MaterialClass.isdispersive_er)
    * [er](#torchrdit.materials.MaterialClass.er)
    * [ur](#torchrdit.materials.MaterialClass.ur)
    * [name](#torchrdit.materials.MaterialClass.name)
    * [fitted\_data](#torchrdit.materials.MaterialClass.fitted_data)
    * [data\_format](#torchrdit.materials.MaterialClass.data_format)
    * [data\_unit](#torchrdit.materials.MaterialClass.data_unit)
    * [supported\_formats](#torchrdit.materials.MaterialClass.supported_formats)
    * [get\_permittivity](#torchrdit.materials.MaterialClass.get_permittivity)
    * [load\_dispersive\_er](#torchrdit.materials.MaterialClass.load_dispersive_er)
    * [from\_nk\_data](#torchrdit.materials.MaterialClass.from_nk_data)
    * [from\_data\_file](#torchrdit.materials.MaterialClass.from_data_file)
    * [clear\_cache](#torchrdit.materials.MaterialClass.clear_cache)
    * [\_\_str\_\_](#torchrdit.materials.MaterialClass.__str__)
    * [\_\_repr\_\_](#torchrdit.materials.MaterialClass.__repr__)

<a id="torchrdit.materials"></a>

# torchrdit.materials

This file defines the material class to manage all materials.

<a id="torchrdit.materials.MaterialClass"></a>

## MaterialClass Objects

```python
class MaterialClass()
```

Class of materials used in the RCWA solver.

This class implements a proxy pattern for handling material data with different
units and formats. The material data can be dispersive (wavelength/frequency dependent)
or non-dispersive (fixed values).

**Attributes**:

- `name` _str_ - Name of the material
- `er` _torch.Tensor_ - Permittivity tensor (complex for dispersive materials)
- `ur` _torch.Tensor_ - Permeability tensor
- `isdispersive_er` _bool_ - Whether the material has dispersive permittivity
- `data_format` _str_ - Format of the material data ('freq-eps', 'wl-eps', etc.)
- `data_unit` _str_ - Unit of the material data ('thz', 'um', etc.)

<a id="torchrdit.materials.MaterialClass.__init__"></a>

#### \_\_init\_\_

```python
def __init__(name: str = 'material1',
             permittivity: float = 1.0,
             permeability: float = 1.0,
             dielectric_dispersion: bool = False,
             user_dielectric_file: str = '',
             data_format: str = 'freq-eps',
             data_unit: str = 'thz',
             max_poly_fit_order: int = 10,
             data_proxy: Optional[MaterialDataProxy] = None) -> None
```

Initialize the MaterialClass instance.

**Arguments**:

- `name` - Name of the material.
- `permittivity` - Relative permittivity (used for non-dispersive materials).
- `permeability` - Relative permeability.
- `dielectric_dispersion` - If the permittivity of material is dispersive.
- `user_dielectric_file` - Path of the user-defined dispersive dielectric data.
- `data_format` - Format of the user-defined data ('freq-eps', 'wl-eps', 'freq-nk', or 'wl-nk').
- `data_unit` - Unit of frequency or wavelength in the data file.
- `max_poly_fit_order` - Max polynomial fit order for dispersive data.
- `data_proxy` - Custom data proxy instance (uses shared proxy if None).
  

**Raises**:

- `ValueError` - If dispersive material is missing a data file,
  if the data file doesn't exist, or if the data format is invalid.

<a id="torchrdit.materials.MaterialClass.isdispersive_er"></a>

#### isdispersive\_er

```python
@property
def isdispersive_er() -> bool
```

Whether the material has dispersive permittivity.

<a id="torchrdit.materials.MaterialClass.er"></a>

#### er

```python
@property
def er() -> torch.Tensor
```

Permittivity tensor of the material.

<a id="torchrdit.materials.MaterialClass.ur"></a>

#### ur

```python
@property
def ur() -> torch.Tensor
```

Permeability tensor of the material.

<a id="torchrdit.materials.MaterialClass.name"></a>

#### name

```python
@property
def name() -> str
```

Name of the material.

<a id="torchrdit.materials.MaterialClass.fitted_data"></a>

#### fitted\_data

```python
@property
def fitted_data() -> Dict[str, Any]
```

Fitted profile data for dispersive materials.

<a id="torchrdit.materials.MaterialClass.data_format"></a>

#### data\_format

```python
@property
def data_format() -> str
```

Format of the material data.

<a id="torchrdit.materials.MaterialClass.data_unit"></a>

#### data\_unit

```python
@property
def data_unit() -> str
```

Unit of the material data.

<a id="torchrdit.materials.MaterialClass.supported_formats"></a>

#### supported\_formats

```python
@property
def supported_formats() -> List[str]
```

List of supported data formats.

<a id="torchrdit.materials.MaterialClass.get_permittivity"></a>

#### get\_permittivity

```python
def get_permittivity(wavelengths: np.ndarray,
                     wavelength_unit: str = 'um') -> torch.Tensor
```

Get the material's permittivity at specified wavelengths.

This is a standardized interface that handles both dispersive and
non-dispersive materials.

**Arguments**:

- `wavelengths` - Array of wavelengths to calculate permittivity at
- `wavelength_unit` - Unit of the provided wavelengths
  

**Returns**:

  Permittivity tensor at the specified wavelengths
  

**Raises**:

- `ValueError` - If the wavelengths are out of the available data range

<a id="torchrdit.materials.MaterialClass.load_dispersive_er"></a>

#### load\_dispersive\_er

```python
def load_dispersive_er(lam0: np.ndarray, lengthunit: str = 'um') -> None
```

Load the dispersive profile and fit with the wavelengths to be simulated.

**Arguments**:

- `lam0` - Wavelengths to simulate
- `lengthunit` - Length unit used in the solver
  

**Raises**:

- `ValueError` - If wavelengths are out of the available data range

<a id="torchrdit.materials.MaterialClass.from_nk_data"></a>

#### from\_nk\_data

```python
@classmethod
def from_nk_data(cls,
                 name: str,
                 n: float,
                 k: float = 0.0,
                 permeability: float = 1.0) -> 'MaterialClass'
```

Create a material from refractive index and extinction coefficient.

**Arguments**:

- `name` - Name of the material
- `n` - Refractive index
- `k` - Extinction coefficient
- `permeability` - Relative permeability
  

**Returns**:

  Instantiated MaterialClass with permittivity derived from n and k

<a id="torchrdit.materials.MaterialClass.from_data_file"></a>

#### from\_data\_file

```python
@classmethod
def from_data_file(cls,
                   name: str,
                   file_path: str,
                   data_format: str = 'wl-eps',
                   data_unit: str = 'um',
                   permeability: float = 1.0,
                   max_poly_fit_order: int = 10) -> 'MaterialClass'
```

Create a dispersive material from a data file.

**Arguments**:

- `name` - Name of the material
- `file_path` - Path to the data file
- `data_format` - Format of the data file ('freq-eps', 'wl-eps', etc.)
- `data_unit` - Unit of the data in the file ('thz', 'um', etc.)
- `permeability` - Relative permeability
- `max_poly_fit_order` - Maximum polynomial order for fitting
  

**Returns**:

  Instantiated dispersive MaterialClass
  

**Raises**:

- `ValueError` - If the file doesn't exist or has an invalid format

<a id="torchrdit.materials.MaterialClass.clear_cache"></a>

#### clear\_cache

```python
def clear_cache() -> None
```

Clear the permittivity cache to free memory.

<a id="torchrdit.materials.MaterialClass.__str__"></a>

#### \_\_str\_\_

```python
def __str__() -> str
```

String representation of the material.

<a id="torchrdit.materials.MaterialClass.__repr__"></a>

#### \_\_repr\_\_

```python
def __repr__() -> str
```

Detailed representation of the material.

