---
title: "Progress Tracking and Reporting"
category: "Utility Components"
tags: ["progress", "monitoring", "feedback", "observer pattern", "console", "progress bar"]
related: ["Solver"]
complexity: "beginner"
---

# Observer Module

## Overview
The `torchrdit.observers` module provides implementations of the Observer pattern for tracking and reporting progress during electromagnetic simulations. These observers can be attached to solvers to receive notifications about various stages of the calculation process, allowing for real-time feedback during potentially long-running simulations.

## Key Features
- Implementation of the Observer design pattern for solver progress tracking
- Console output for detailed progress information
- Progress bar visualization using tqdm (optional)
- Event-based notification system
- Compatible with all solver types (RCWA, RDIT)

## Usage
```python
from torchrdit.solver import create_solver
from torchrdit.observers import ConsoleProgressObserver, TqdmProgressObserver

# Create a solver
solver = create_solver()

# Add observers
verbose_observer = ConsoleProgressObserver(verbose=True)
progress_observer = TqdmProgressObserver()
solver.add_observer(verbose_observer)
solver.add_observer(progress_observer)

# Run the simulation - progress will be reported
source = solver.add_source(theta=0, phi=0, pte=1.0, ptm=0.0)
results = solver.solve(source)
```

## Main Components

### ConsoleProgressObserver
Prints progress information to the console. Useful for detailed tracking of solver stages.

### TqdmProgressObserver
Displays a progress bar using the tqdm library (if available).

## Common Issues
- If tqdm is not installed, TqdmProgressObserver will not be available
- In Jupyter notebooks, console output may not update in real-time

## See Also
- [Solver Module](Solver) - Core solver functionality that generates the events
- [Utils Module](Utils) - Utility functions and tools

## Keywords
observer pattern, progress tracking, console output, progress bar, tqdm, simulation monitoring
