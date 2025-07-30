## Writing tutorials for G-ADOPT

Our [tutorials] are automatically generated out of the demo cases. In order to support execution as
both test cases from the test suite, and as notebooks, they're written as [jupytext
notebooks]. Here's an overview of some of the syntax.

[tutorials]: https://gadopt.org/tutorials/
[jupytext notebooks]: https://jupytext.readthedocs.io/en/latest/formats-scripts.html#the-light-format

### Cells

The fundamental unit of execution in a Jupyter notebook is the *cell*. These can contain either
Python code, or Markdown text for documentation. Cell breaks are determined by blank lines, and
cells that contain only comments are considered to contain Markdown rather than code. For example:

```python
# This is a markdown cell
#
# This is part of the same cell

# This is a code cell, because there's code:
def foo():
    print("Hello world!")
```

For organisation, it may also be useful to group a larger section of text containing newlines
without splitting it into cells. For this, we can use the cell beginning and end delimeters, `# +`
and `# -`, respectively. For example:

```python
# +
# This is now a code cell, which is the default with explicit delimiters
# -

# +
# Now we can include several declarations within a single cell
def foo():
    print("Hi!")

def bar():
	print("I'm in the same cell!")
# -

# + [markdown]
# We have to explicitly tag the cell as markdown if we're doing it this way.
# -
```

### Tags

The other important part of Jupyter notebooks and our interaction with them is the idea of *cell
tags*. We can tag a given cell with particular metadata that changes how it's treated. The most
common tag we use is `active-ipynb`. A cell tagged with this is **inactive** when run as a text
script, but active when run as a notebook (such as rendering for tutorials). The main use case here
is for plotting or other visualisation. Because we don't want this to execute when run as a script,
it's commented out by default. For example:

```python
# + tags=["active-ipynb"]
# import matplotlib.pyplot as plt
# plt.plot(x)
# -
```

The opposite effect to this can be achieved by `active-py`: these cells are active in the text
script, but commented out in the notebook. This tag's behaviour is better covered by the `exercise`
and `skip-execution` tags.

When running tutorials that contain interactive exercises, we may want to add content that isn't
visible by default. We may also want to include partial code that would lead to an execution
error, so it should be skipped. The `exercise` tag can be added to a cell to remove it when it is
rendered for the website. For example:

```python
# + [markdown] tags=["exercise"]
# Now you try! This is some text that won't appear on gadopt.org, but will appear in a notebook!
# -
```

Tags can also be combined, so we could add a partial solution to an exercise that shouldn't be
executed. If we're also intending to run this as a script, we might even include the `active-ipynb`
tag! Here's an example of "broken" code that will appear in the notebook, but not be executed by
default. Note that it is uncommented, so the script will also be "broken" in the same way.

```python
# + tags=["exercise", "skip-execution"]
def foo():
	...
# -

```
