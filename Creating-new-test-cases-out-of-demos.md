## A guide to turning your new demo into a test case

The following page is a guide to turning an existing demo case into a test case that will be automatically run by the GitHub Actions CI on the G-ADOPT repository. There are a few different cases to consider which require different modifications to the existing test setup. We'll refer to the subdirectories under the `demos` directory as demo categories, noting that there will be cases where a new demo does not fit in an existing category.

### Simplest case - creating a new test in an existing directory

The simplest form of test writes data to a file named `params.log` using the in-built `ParameterLog` class. If this is the case, add the test name (containing its demo category directory) to the `cases` dict in `demos/test_all.py`, along with any extra parameters to check other than the default RMS velocity `u_rms`:
```python
cases = {
    ...
    f"{mc_path}/new_test": {"extra_checks": ["new_param"]},
    ...
}
```
Once this is complete, `generate_expected.py mantle_convection/new_test` can be used to create the expected output that the CI system will check against. This will create a file called `expected.pkl` in your test directory, which you can add to the repository. Finally, create a `meta.py` file in the new test directory, allowing the test to be run with `doit` and as part of the CI system. The new file `mantle_convection/new_test/meta.py` could look like this:

```python
entrypoint = "new_test.py"
notebook = "new_test.ipynb"
outputs = ["params.log"]
pytest = "auto"
```

This states that `new_test.py` should be run to generate `params.log`, which is part of the `test_all.py` system for validating correctness. To convert to a notebook for rendering on gadopt.org, output to `new_test.ipynb`. More complex arrangements of local pytest files, dependencies or even cross-test ordering can be achieved through the `meta.py` file.

### Non-standard layouts
In some cases, e.g. adjoint tests with forward and inverse tests, the generic `test_all.py` entry and `meta.py` shown above will not work. To have a case like this included correctly in the GitHub CI, a custom test will need to be included in the test directory:
```
|-- mantle_convection
|   `-- new_test
|       |-- meta.py
|       |-- new_test_fowrard.py
|       |-- new_test_adjoint.py
|       `-- test_new_test.py
```
This test needs to contain at least one function with a name starting with `test_` that contains at least one `assert` such that `pytest` will report failure correctly. Ideally, tests would be able to be reused and marked with the `@pytest.mark.parameterize` decorator such that `pytest` can create one test for each case tested within the directory.
```python
import pytest
from pathlib import Path

cases = [("forward", 1e-7), ("adjoint", 5e-7)]

@pytest.mark.parametrize("name,tolerance", cases)
def test_new_test(name, tolerance):
    with open(Path(__file__).parent.resolve() / f"new_test_{name}_out.txt", "r") as f:
        functional_values = [float(x) for x in f.readlines()]

    assert functional_values[-1] < functional_tolerance
```

The `meta.py` included within the test directory must enforce the order in which the individual tests need to run, and indicate that there is a local test file. Unlike the simple case, we define explicit *steps*. Ordering between steps is achieved by the `deps` key: the `artifact` should refer to one of the `outputs` of the dependency. Because the notebooks must also be run in order, there is a `notebook` under `deps` to specify this.

```python
steps = {
    "forward": {
        "entrypoint": "adjoint_forward.py",
        "notebook": "adjoint_forward.ipynb",
        "cores": 2,
        "outputs": ["adjoint-demo-checkpoint-state.h5"],
    },
    "adjoint": {
        "entrypoint": "adjoint.py",
        "notebook": "adjoint.ipynb",
        "cores": 1,
        "deps": [
            {
                "case": "demos/mantle_convection/adjoint",
                "step": "forward",
                "artifact": "adjoint-demo-checkpoint-state.h5",
                "notebook": "adjoint_forward.ipynb",
            },
        ],
        "outputs": ["functional.txt"],
    },
}
pytest = "local"
```

Changing the location of the test file was as simple as specifying `pytest = "local"` (rather than `"auto"`).

### Running locally
This infrastructure is set up primarily for CI runs: ensuring all the tests and demos run, and provide correct answers. However, for local testing it is often convenient to leverage the same tools. To run all the steps of a given case (from the repository root), we use `doit` (which is installed alongside G-ADOPT):

```sh
$ doit batch_mode=no run_case:demos/mantle_convection/adjoint:*
```

To check that the test in the current directory is correct, ignoring previous results (i.e. unconditionally re-run), we can use the `check` task with the `always-execute` and `seek-file` flags. Here, we define the variable `GADOPT_ROOT` to be the path of the repository checkout so that we correctly refer to the task name of the current directory:

```sh
$ GADOPT_ROOT="$(while true; do if [ -d "g-adopt" ]; then echo "$(pwd)/g-adopt"; exit; fi; if [ "$(pwd)" = "/" ]; then exit 1; fi; cd ..; done)"
$ doit batch_mode=no run --always-execute --seek-file "check:$(realpath -m --relative-to="$GADOPT_ROOT" .)"
```
