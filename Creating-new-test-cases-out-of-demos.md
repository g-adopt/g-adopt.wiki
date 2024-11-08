## A guide to turning your new demo into a test case

The following page is a guide to turning an existing demo case into a test case that will be automatically run by the GitHub Actions CI on the G-ADOPT repository. There are a few different cases to consider which require different modifications to the existing test setup. We'll refer to the subdirectories under the `demos` directory as demo categories, noting that there will be cases where a new demo does not fit in an existing category. 

### Simplest case - creating a new test in an existing directory

In order to have your test run as part of the GitHub CI, it must contain an entry in `makefiles.cases.inc` under its corresponding demo category. For instance, a to add new test named `new_test` in the `mantle_convection` category add `new_test` to the end of the line starting with `mc_test_names`:
```
mc_test_names := base_case 2d_compressible_ALA ... new_test
```
An ideally formatted test will contain a `.py` file with the same name as the directory containing it, and will write data to a file named `params.log` using the in-built `ParameterLog` class. If this is the case, add the test name (containing its demo category directory) to the `cases` dict in `test_all.py`, along with any extra parameters to check:
```
cases = {
    ...
    f"{mc_path}/new_test": {"extra_checks": ["new_param"]},
    ...
}
```
Once this is complete, `generate_expected.py mantle_convection/new_test` can be used to create the expected output that the CI system will check against. Add that to the repository, finally create a makefile in the new test directory allowing the test to be run independently of the CI system. The makefile for `mantle_convection/new_test` should look like this:
```
all: params.log

current_dir := $(notdir $(patsubst %/,%,$(CURDIR)))
test_class := $(notdir $(patsubst %/,%,$(dir $(CURDIR))))
ncpus := 4

params.log: new_test.py
	echo "running $<" >&2
	/usr/bin/time --format="$@ finished in %E" tsp -L mantle_convection -f python3 $<

clean:
	rm -f *.pvd *.vtu *.pvtu *.h5 params.log
	rm -rf output

check: params.log
	python3 -m pytest ../../test_all.py -k $(test_class)/$(current_dir)
```
Note that most existing tests have a makefile that matches this structure, meaning all that is required would be to copy an existing makefile and modify the file name after the colon on line 5 and the test category after `tsp -L` on line 7. Once this is complete, the directory structure for the new/modified files should look like this.
```
demos/
|-- Makefile
|-- makefile.cases.inc
|-- mantle_convection
|   `-- new_test
|       |-- new_test.py
|       |-- Makefile
|       `-- expected.pkl
`-- test_all.py
```
Note that the makefile in the `mantle_convection` directory does not need to be modified, it will pick up the changes from the other modifications.

### Non-standard layouts
In some cases, e.g. adjoint tests with forward and inverse tests, the generic `test_all.py` entry and `makefile` shown above will not work. To have a case like this included correctly in the GitHub CI, a custom test will need to be included in the test directory:
```
|-- mantle_convection
|   `-- new_test
|       |-- new_test_fowrard.py
|       |-- new_test_adjoint.py
|       |-- Makefile
|       `-- test_new_test.py
```
This test needs to contain at least one function with a name starting with `test_` that contains at least one `assert` such that `pytest` will report failure correctly. Ideally, tests would be able to be reused and marked with the `@pytest.mark.parameterize` decorator such that `pytest` can create one test for each case tested within the directory.
```
import pytest
from pathlib import Path

cases = [("forward", 1e-7), ("adjoint", 5e-7)]

@pytest.mark.parametrize("name,tolerance", cases)
def test_new_test(name, tolerance):
    with open(Path(__file__).parent.resolve() / f"new_test_{name}_out.txt", "r") as f:
        functional_values = [float(x) for x in f.readlines()]

    assert functional_values[-1] < functional_tolerance

```
The makefile included within the test directory must enforce the order in which the individual tests need to run, and must ensure the correct pytest test is run after the tests have completed.
```
all: new_test_adjoint_out.txt

new_test_adjoint_out.txt: new_test_adjoint.py new_test_demo_checkpoint.h5
	echo "running $<" >&2
	/usr/bin/time --format="$@ finished in %E" tsp -L mantle_convection -f python3 $<

new_test_demo_checkpoint.h5: new_test_forward.py
	echo "running $<" >&2
	/usr/bin/time --format="$@ finished in %E" tsp -L mantle_convection -f python3 $<

clean:
	rm -rf *.h5 *.pvd solutions solution visualisation_vtk optimisation_checkpoint

check:
        python3 -m pytest test_new_test.py
```
Adding the test to the `$(mc_test_names)` array in `makefile.cases.inc` is still required:
```
mc_test_names := base_case 2d_compressible_ALA ... new_test
```