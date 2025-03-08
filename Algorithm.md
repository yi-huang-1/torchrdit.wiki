# Table of Contents

* [torchrdit.algorithm](#torchrdit.algorithm)
  * [SolverAlgorithm](#torchrdit.algorithm.SolverAlgorithm)
    * [solve\_nonhomo\_layer](#torchrdit.algorithm.SolverAlgorithm.solve_nonhomo_layer)
    * [name](#torchrdit.algorithm.SolverAlgorithm.name)
  * [RCWAAlgorithm](#torchrdit.algorithm.RCWAAlgorithm)
    * [solve\_nonhomo\_layer](#torchrdit.algorithm.RCWAAlgorithm.solve_nonhomo_layer)
    * [set\_rdit\_order](#torchrdit.algorithm.RCWAAlgorithm.set_rdit_order)
  * [RDITAlgorithm](#torchrdit.algorithm.RDITAlgorithm)
    * [solve\_nonhomo\_layer](#torchrdit.algorithm.RDITAlgorithm.solve_nonhomo_layer)
    * [set\_rdit\_order](#torchrdit.algorithm.RDITAlgorithm.set_rdit_order)

<a id="torchrdit.algorithm"></a>

# torchrdit.algorithm

<a id="torchrdit.algorithm.SolverAlgorithm"></a>

## SolverAlgorithm Objects

```python
class SolverAlgorithm(ABC)
```

Abstract base class defining the interface for solver algorithms.

<a id="torchrdit.algorithm.SolverAlgorithm.solve_nonhomo_layer"></a>

#### solve\_nonhomo\_layer

```python
@abstractmethod
def solve_nonhomo_layer(layer_index, p_mat, q_mat, w0_mat, v0_mat)
```

Solve equations for non-homogeneous layer.

<a id="torchrdit.algorithm.SolverAlgorithm.name"></a>

#### name

```python
@property
@abstractmethod
def name()
```

Return the name of the algorithm.

<a id="torchrdit.algorithm.RCWAAlgorithm"></a>

## RCWAAlgorithm Objects

```python
class RCWAAlgorithm(SolverAlgorithm)
```

Rigorous Coupled Wave Analysis algorithm implementation.

<a id="torchrdit.algorithm.RCWAAlgorithm.solve_nonhomo_layer"></a>

#### solve\_nonhomo\_layer

```python
def solve_nonhomo_layer(layer_thickness, p_mat_i, q_mat_i, mat_w0, mat_v0,
                        kdim, k_0, **kwargs)
```

RCWA implementation for solving non-homogeneous layer.

<a id="torchrdit.algorithm.RCWAAlgorithm.set_rdit_order"></a>

#### set\_rdit\_order

```python
def set_rdit_order(rdit_order)
```

Set RDIT order for compatibility.

<a id="torchrdit.algorithm.RDITAlgorithm"></a>

## RDITAlgorithm Objects

```python
class RDITAlgorithm(SolverAlgorithm)
```

Recursive Differential implementation of T-Matrix algorithm.

<a id="torchrdit.algorithm.RDITAlgorithm.solve_nonhomo_layer"></a>

#### solve\_nonhomo\_layer

```python
def solve_nonhomo_layer(layer_thickness, p_mat_i, q_mat_i, mat_w0, mat_v0,
                        kdim, k_0, **kwargs)
```

RDIT implementation for solving non-homogeneous layer.

<a id="torchrdit.algorithm.RDITAlgorithm.set_rdit_order"></a>

#### set\_rdit\_order

```python
def set_rdit_order(rdit_order)
```

Set RDIT order.

