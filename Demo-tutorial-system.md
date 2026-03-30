All the demos in G-ADOPT are written so that they're easily run and tested, but also accessible for teaching, self-exploration, or presentation on [the website](https://gadopt.org/tutorials/).

# Structure and GitHub workflows
The demos are written as [jupytext](https://jupytext.readthedocs.io/en/latest/)-formatted Python scripts, which have a one-to-one mapping with notebooks. They can be created and edited by hand, or with jupytext itself. Ideally, demos also serve as a self-contained test case, to ensure correctness over time.

As part of our continuous integration workflow, all demos are run as standalone scripts to produce their testing output. For this process, they may run on several cores with MPI if that is beneficial. Many of the demos ensure convergence and preservation of selected diagnostics, but additional/separate tests can be implemented as required.

In parallel with the testing component of the demos is the rendering. This is automatically triggered when new code hits hits the master branch, but may be manually triggered. When rendering the demos, jupytext is called to execute the entire notebook, including special tagged cells that are only active in this mode (used for plotting). The demos run in the same environment as the tests on a single core each, and must therefore be fairly fast to execute. All the rendered notebooks, including plotting data are packaged up in a [GitHub Actions artifact](https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/storing-and-sharing-data-from-a-workflow), including any external figures (e.g. gifs), and two special files: `.pages` and `.diagram.mermaid`.

The `.pages` file becomes `CONTENTS.md` in the `docs/tutorials` directory of [the website repository](https://github.com/g-adopt/g-adopt.github.io) and determines the sidebar content. The `.diagram.mermaid` file governs the flowchart depicting the relationship between demos.

For testing the rendering workflow and the website, the notebook artifact can be downloaded and extracted to `docs/tutorials` of `g-adopt/g-adopt.github.io` locally. This is the easiest way of making significant changes to formatting or the flowchart. Otherwise, pushes to master automatically trigger a rebuild of the website which will download the latest notebook artifact. This ensures that the website is always displaying up-to-date demos.

# Formatting
When writing demos, plotting cells should be tagged with `active-ipynb`. This can be done within cell metadata in the web notebook editor in the right-hand sidebar. Otherwise, these tags can be manually added to a block:
```python
# + tags=["active-ipynb"]
plt.plot(...)
# -
```

See the [[writing tutorials|Writing-tutorials]] page for more information about the formatting of demos.