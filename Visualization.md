# Table of Contents

* [torchrdit.viz](#torchrdit.viz)
  * [plot2d](#torchrdit.viz.plot2d)
  * [plot\_layer](#torchrdit.viz.plot_layer)
  * [display\_fitted\_permittivity](#torchrdit.viz.display_fitted_permittivity)
  * [display\_dispersive\_profile](#torchrdit.viz.display_dispersive_profile)

<a id="torchrdit.viz"></a>

# torchrdit.viz

Helper functions for plotting and visualization.

<a id="torchrdit.viz.plot2d"></a>

#### plot2d

```python
def plot2d(data: Any,
           layout: Any,
           func='abs',
           outline=None,
           fig_ax=None,
           cbar=True,
           cmap='magma',
           outline_alpha=0.5,
           title='',
           labels=('x', 'y'))
```

Function plots 2D structure or field data.

This function plot a 2D matrix using matplotlib.

**Arguments**:

- `data` _Union[torch.Tensor, np.ndarray]_ - 2D data to plot.
- `layout` _Union[torch.Tensor, np.ndarray]_ - Mesh grid data including X and Y.
- `func` _str, optional_ - Functions for the complex data.('abs', 'real' or 'imag'). Defaults to 'abs'.
- `outline` _Union[torch.Tensor, np.ndarray], optional_ - Outline data. Defaults to None.
- `fig_ax` __type_, optional_ - Handler of matplotlib. Defaults to None.
- `cbar` _bool, optional_ - If enable colorbar. Defaults to True.
- `cmap` _str, optional_ - Choose colormap for colorbar. Defaults to 'magma'.
- `outline_alpha` _float, optional_ - Alpha value of outline if applicable. Defaults to 0.5.
- `title` _str, optional_ - Title of the plot. Defaults to ''.
- `labels` _tuple, optional_ - Lables of x and y axes. Defaults to ('x', 'y').
  

**Returns**:

  matplotlib.axes

<a id="torchrdit.viz.plot_layer"></a>

#### plot\_layer

```python
def plot_layer(sim,
               layer_index: int = 0,
               frequency_index: int = 0,
               fig_ax=None,
               func='real',
               cmap='BuGn',
               labels=('x', 'y'),
               title='')
```

plot_layer.

Plot the pattern of the specified layer.

**Arguments**:

- `layer_index` _int_ - layer_index
- `batch_index` _int_ - batch_index
- `frequency_index` _int_ - frequency_index
  fig_ax:
  func:
  cmap:
  labels:
  title:

<a id="torchrdit.viz.display_fitted_permittivity"></a>

#### display\_fitted\_permittivity

```python
def display_fitted_permittivity(sim, fig_ax)
```

display_fitted_permittivity.

Displays information about the dispersive permittivity.

<a id="torchrdit.viz.display_dispersive_profile"></a>

#### display\_dispersive\_profile

```python
def display_dispersive_profile(material, lengthunit: str = 'um')
```

display_dispersive_profile.

Plot the original and fitted dispersive profile.

**Arguments**:

- `lengthunit` _str_ - lengthunit

