# Table of Contents

* [torchrdit.algorithm](#torchrdit.algorithm)
  * [SolverAlgorithm](#torchrdit.algorithm.SolverAlgorithm)
    * [solve\_nonhomo\_layer](#torchrdit.algorithm.SolverAlgorithm.solve_nonhomo_layer)
    * [name](#torchrdit.algorithm.SolverAlgorithm.name)
  * [RCWAAlgorithm](#torchrdit.algorithm.RCWAAlgorithm)
    * [solve\_nonhomo\_layer](#torchrdit.algorithm.RCWAAlgorithm.solve_nonhomo_layer)
    * [set\_rdit\_order](#torchrdit.algorithm.RCWAAlgorithm.set_rdit_order)
  * [RDITAlgorithm](#torchrdit.algorithm.RDITAlgorithm)
    * [name](#torchrdit.algorithm.RDITAlgorithm.name)
    * [solve\_nonhomo\_layer](#torchrdit.algorithm.RDITAlgorithm.solve_nonhomo_layer)
    * [set\_rdit\_order](#torchrdit.algorithm.RDITAlgorithm.set_rdit_order)

<a id="torchrdit.algorithm"></a>

# torchrdit.algorithm

<a id="torchrdit.algorithm.SolverAlgorithm"></a>

## SolverAlgorithm Objects

```python
class SolverAlgorithm(ABC)
```

Abstract base class defining the interface for electromagnetic solver algorithms.

This class defines the common interface that all solver algorithm implementations
must adhere to. It follows the Strategy pattern, allowing different algorithms
(RCWA and R-DIT) to be used interchangeably with the same solver interface.

Concrete implementations of this abstract class must implement the required
methods for solving electromagnetic problems, particularly for handling
non-homogeneous layers which is where the algorithms differ most significantly.

<a id="torchrdit.algorithm.SolverAlgorithm.solve_nonhomo_layer"></a>

#### solve\_nonhomo\_layer

```python
@abstractmethod
def solve_nonhomo_layer(layer_index, p_mat, q_mat, w0_mat, v0_mat)
```

Solve equations for non-homogeneous layer.

This abstract method defines the interface for solving the electromagnetic
field equations within a non-homogeneous layer. Different algorithm
implementations (RCWA, R-DIT) will provide different approaches for
this calculation.

**Arguments**:

- `layer_index` - Index of the layer to solve
- `p_mat` - P matrix for the layer
- `q_mat` - Q matrix for the layer
- `w0_mat` - W0 matrix
- `v0_mat` - V0 matrix
  

**Returns**:

  Results of the non-homogeneous layer calculation, typically a
  scattering matrix for the layer.

<a id="torchrdit.algorithm.SolverAlgorithm.name"></a>

#### name

```python
@property
@abstractmethod
def name()
```

Return the name of the algorithm.

This property provides a human-readable identifier for the algorithm.

**Returns**:

- `str` - The name of the algorithm (e.g., 'RCWA', 'R-DIT')

<a id="torchrdit.algorithm.RCWAAlgorithm"></a>

## RCWAAlgorithm Objects

```python
class RCWAAlgorithm(SolverAlgorithm)
```

Rigorous Coupled Wave Analysis (RCWA) algorithm implementation.

This class implements the traditional RCWA method, which solves Maxwell's
equations in the frequency domain by expanding the electromagnetic fields
and material properties in Fourier series and matching boundary conditions
at layer interfaces.

While the TorchRDIT package primarily emphasizes the eigendecomposition-free
R-DIT method for improved performance, this RCWA implementation is provided
for comparison and for cases where RCWA may be preferred.

<a id="torchrdit.algorithm.RCWAAlgorithm.solve_nonhomo_layer"></a>

#### solve\_nonhomo\_layer

```python
def solve_nonhomo_layer(layer_thickness, p_mat_i, q_mat_i, mat_w0, mat_v0,
                        kdim, k_0, **kwargs)
```

RCWA implementation for solving non-homogeneous layer.

This method implements the traditional approach for calculating the scattering
matrix of a non-homogeneous layer using eigenmode decomposition in the
Rigorous Coupled Wave Analysis (RCWA) algorithm.

**Arguments**:

- `layer_thickness` - Thickness of the layer
- `p_mat_i` - P matrix for the layer
- `q_mat_i` - Q matrix for the layer
- `mat_w0` - W0 matrix
- `mat_v0` - V0 matrix
- `kdim` - Dimensions in k-space [kheight, kwidth]
- `k_0` - Wave number
- `**kwargs` - Additional parameters
  

**Returns**:

  Dictionary containing the scattering matrix for the layer

<a id="torchrdit.algorithm.RCWAAlgorithm.set_rdit_order"></a>

#### set\_rdit\_order

```python
def set_rdit_order(rdit_order)
```

Set R-DIT order for compatibility with RDITAlgorithm.

This method is provided for API compatibility with the R-DIT algorithm,
allowing for easy switching between algorithms.

**Arguments**:

- `rdit_order` - The order of the R-DIT algorithm. This parameter has
  minimal effect in the RCWA implementation.

<a id="torchrdit.algorithm.RDITAlgorithm"></a>

## RDITAlgorithm Objects

```python
class RDITAlgorithm(SolverAlgorithm)
```

Rigorous Diffraction Interface Theory (R-DIT) algorithm implementation.

This class implements the eigendecomposition-free R-DIT algorithm, which offers
improved numerical stability and computational efficiency compared to the
traditional RCWA approach. The R-DIT method achieves up to 16.2× speedup
in inverse design applications.

<a id="torchrdit.algorithm.RDITAlgorithm.name"></a>

#### name

```python
@property
def name()
```

Return the name of the algorithm.

**Returns**:

- `str` - The name of the algorithm ('R-DIT')

<a id="torchrdit.algorithm.RDITAlgorithm.solve_nonhomo_layer"></a>

#### solve\_nonhomo\_layer

```python
def solve_nonhomo_layer(layer_thickness, p_mat_i, q_mat_i, mat_w0, mat_v0,
                        kdim, k_0, **kwargs)
```

R-DIT implementation for solving non-homogeneous layer.

This method implements the eigendecomposition-free approach for calculating
the scattering matrix of a non-homogeneous layer using the Rigorous Diffraction
Interface Theory algorithm.

**Arguments**:

- `layer_thickness` - Thickness of the layer
- `p_mat_i` - P matrix for the layer
- `q_mat_i` - Q matrix for the layer
- `mat_w0` - W0 matrix
- `mat_v0` - V0 matrix
- `kdim` - Dimensions in k-space [kheight, kwidth]
- `k_0` - Wave number
- `**kwargs` - Additional parameters
  

**Returns**:

  Dictionary containing the scattering matrix for the layer

<a id="torchrdit.algorithm.RDITAlgorithm.set_rdit_order"></a>

#### set\_rdit\_order

```python
def set_rdit_order(rdit_order)
```

Set the order of the R-DIT algorithm.

The R-DIT order determines the approximation used in the diffraction
interface theory. Higher orders generally provide better accuracy but
may be computationally more expensive.

**Arguments**:

- `rdit_order` - The order of the algorithm (typically 1-10). Higher values
  provide more accurate results at the cost of computational
  efficiency.

