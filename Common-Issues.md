# Common Issues
Here are some simple fixes to common issues in and around using G-ADOPT.

## Matplotlib locks
This has occurred to a few of us that when running firedrake on NCI's gadi, we get an error like

```
TimeoutError: Lock error: Matplotlib failed to acquire the following lock file:
    /jobfs/95688198.gadi-pbs/xdg/matplotlib/fontlist-v330.json.matplotlib-lock
This maybe due to another process holding this lock file.  If you are sure no
other Matplotlib process is running, remove this file and try again.
```

The error message indicates that multiple processes are trying to access the same lock file which is simply because multiple processes are trying to import matplotlib simultaneously. The lock is used to prevent multiple processes from writing to the cache simultaneously.

A combination of these two before running the firedrake script should prevent the issue

```
export MPLCONFIGDIR=${PBS_JOBFS}/MPL_DIR
mpiexec --map-by ppr:1:node -np $PBS_NNODES  python3 -c "import matplotlib.pyplot as plt"
```

It may simply be sufficient to run the following on a login node, and then ensure `export MPLCONFIGDIR=$HOME/.config/matplotlib` is set in your job script:
```
MPLCONFIGDIR=$HOME/.config/matplotlib python3 -c "import matplotlib.pyplot"
```

## Checkpoint loading fails on extruded meshes (March 2026)

After the finat `TensorProductElement` family change ([firedrake-fiat b0646c25](https://github.com/firedrakeproject/fiat/commit/b0646c25), [firedrake 1bd729aca](https://github.com/firedrakeproject/firedrake/commit/1bd729aca)), loading old checkpoint files that contain CG or DG functions on extruded meshes fails with:

```
AssertionError  (checkpointing.py, line 1502)
```

This happens because `TensorProductElement` now reports the common sub-element family (e.g. `"Lagrange"`) instead of `"TensorProductElement"`. The checkpointing code uses this family to decide whether a function needs DG embedding for storage. Old files used DG embedding for these elements, but the new code considers them native and expects direct storage, so the assertion fails on load.

See [firedrakeproject/firedrake#4998](https://github.com/firedrakeproject/firedrake/issues/4998) for the upstream issue.

**Workaround:** Import [this patch](https://gist.github.com/sghelichkhani/fd992062adaa02dd5aa2960634621259) before loading the checkpoint. It monkey-patches `CheckpointFile.load_function` to skip the broken assertion while keeping the rest of the loading logic intact.

```python
import patch_checkpoint_load  # import before opening the file
from firedrake import CheckpointFile

with CheckpointFile("old_file.h5", "r") as f:
    mesh = f.load_mesh("firedrake_default_extruded")
    T = f.load_function(mesh, "Temperature")
```

To permanently fix old files, load them with the patch applied, then re-save. The new files will store CG tensor product functions natively without the unnecessary DG embedding.