## A guide to turning your new demo into a test case

The following page is a guide to turning an existing demo case into a test case that will be automatically run by the GitHub Actions CI on the G-ADOPT repository. There are a few different cases to consider which require different modifications to the existing test setup. We'll refer to the subdirectories under the `demos` directory as demo categories, noting that there will be cases where a new demo does not fit in an existing category. 

### Simplest case - creating a new test in an existing directory

In order to have your test run as part of the GitHub CI, it must contain an entry in `makefiles.cases.inc` under its corresponding demo category. For instance, a to add new test named `new_test` in the `mantle_convection` category add `new_test` to the end of the line starting with `mc_test_names`:
```make
mc_test_names := base_case 2d_compressible_ALA ... new_test
```
An ideally formatted test will contain a `.py` file with the same name as the directory containing it, and will write data to a file named `params.log` using the in-built `ParameterLog` class. If this is the case, add the test name (containing its demo category directory) to the `cases` dict in `test_all.py`, along with any extra parameters to check other than the default RMS velocity `u_rms`:
```python
cases = {
    ...
    f"{mc_path}/new_test": {"extra_checks": ["new_param"]},
    ...
}
```
Once this is complete, `generate_expected.py mantle_convection/new_test` can be used to create the expected output that the CI system will check against. This will create a file called `expected.pkl` in your test directory. Add that to the repository, finally create a Makefile in the new test directory allowing the test to be run independently of the CI system. The Makefile for `mantle_convection/new_test` should look like this:
```make
include ../../../rules.mk

.PHONY: all clean check

all: params.log

params.log : category := mantle_convection
params.log: base_case.py
	$(run-python)

clean:
	rm -f *.pvd *.vtu *.pvtu *.h5 params.log
	rm -rf output

check: params.log
	python3 -m pytest $(CURDIR)/../../test_all.py -k $(test_class)/$(current_dir)
```
Note that most existing tests have a Makefile that closely matches this structure. The Makefile from e.g. `base_case` can be copied into the `new_test` directory and only the name of the file on line 7 will need to be modified. The `rules.mk` file in the top-directory of G-ADOPT defines the `run-python` macro, which handles the necessary setup for Github Actions CI (launching under task-spooler and reporting timing) automatically. Once this is complete, the directory structure for the new/modified files should look like this.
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
Note that the Makefile in the `mantle_convection` directory does not need to be modified, it will pick up the changes from the other modifications.

### Non-standard layouts
In some cases, e.g. adjoint tests with forward and inverse tests, the generic `test_all.py` entry and `Makefile` shown above will not work. To have a case like this included correctly in the GitHub CI, a custom test will need to be included in the test directory:
```
|-- mantle_convection
|   `-- new_test
|       |-- new_test_fowrard.py
|       |-- new_test_adjoint.py
|       |-- Makefile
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
The Makefile included within the test directory must enforce the order in which the individual tests need to run. The `check` target must ensure the correct pytest test is run after the tests have completed.
```make
include ../../../rules.mk

.PHONY: all clean check

all: new_test_adjoint_out.txt

new_test_adjoint_out.txt : category := mantle_convection
new_test_adjoint_out.txt: new_test_adjoint.py new_test_demo_checkpoint.h5
	$(run-python)

new_test_demo_checkpoint.h5 : category := mantle_convection
new_test_demo_checkpoint.h5: ncpus := 2
new_test_demo_checkpoint.h5: new_test_forward.py
	$(run-python)

clean:
	rm -rf new_test_adjoint.txt *.h5 *.pvd solutions solution visualisation_vtk optimisation_checkpoint

check: new_test_adjoint.txt
	python3 -m pytest

```
Adding the test to the `$(mc_test_names)` array in `makefile.cases.inc` is still required:
```make
mc_test_names := base_case 2d_compressible_ALA ... new_test
```
### Adding tests for a new demo category
In addition to the above, if a new demo category is being added for testing, a few more changes to the test setup are required. First, the Makefile system needs to know what the new category is and where to find it. To do this, add a new section for it in `makefile.cases.inc`:
```make
new_cat_test_names := new_test
new_cat_demo_names := new_test
new_cat_dir := new_category
new_cat_demos := $(addprefix $(new_cat_dir)/,$(new_cat_demo_names))
new_cat_cases := $(addprefix $(new_cat_dir)/,$(new_cat_test_names))
```
And add `new_cat_test_names` and `new_cat_demo_names` to the `$(all_cases)` array:
```
all_cases := $(sort $(mc_demos) $(mc_cases) ... $(new_cat_demos) $(new_cat_tests))
```
Next, in `demos/Makefile` add `$(new_cat_cases)` and `$(new_cat_dir)` to the `.PHONY` target, and `$(new_cat_cases)` to the `all` target:
```
include makefile.cases.inc

.PHONY: all convert_demos clean generate $(mc_cases) ... $(new_cat_cases) $(mc_dir) ... $(new_cat_dir)

all: $(mc_cases) $(mm_cases) $(gia_cases) $(extra_cases)
```
Next, a Makefile needs to be added to the `demos/new_category` directory. If all of the tests follow the standard layout above, then the following Makefile, which can be copied from existing category directories, can be used. The only changes required are the `cases` variable on line 2 and the test directory on the final line:
```make
include ../makefile.cases.inc
cases := $(notdir $(new_cat_cases))

.PHONY: all $(cases) clean check

all: $(cases)

$(cases):
	$(MAKE) -C $@ $(MAKECMDGOALS)

clean:
	@$(foreach case, $(cases), \
		$(MAKE) -C $(case) $(MAKECMDGOALS); \
	)

check: $(cases)
	python -m pytest $(CURDIR)/../test_all.py -k $(new_cat_dir)
```
If the tests are not in a standard layout, it is recommended to use `pytest` ability to traverse subdirectories rather than `make`. If every case has its own custom tests, then simply having `make check` run `python -m pytest` should be sufficient. If the category contains a mixture of cases with standard tests and custom tests a `pytest` command that runs all appropriate tests may be more difficult to construct.