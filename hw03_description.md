# Homework 3 - _From Notebooks to Research Packages, Part II_

* **Statistics 159/259, Fall 2025**
* **Due Friday 11/06/2025, 11:59PM PT**
* Prof. F. Pérez and GSIs J. Butler and S. Andrade, Department of Statistics, UC Berkeley.
* This assignment is worth a maximum of **40 points**.
* Assignment type: **individual**.

For this assignment, we will start from the conclusion of HW 2, using again the code from the [LIGO Gravitational Wave Detection Tutorial](https://github.com/losc-tutorial/LOSC_Event_tutorial).

In this assignment we are effectively giving you the solution to HW 2 as a starting point; you will now add a bit more structure, tests, documentation, etc, to complete the picture.

## Deliverables

### [5 points] Repository structure

The repository starts with all the code and data with the same layout as LIGO created it. First, let's organize the input and output files from the main notebook (`LOSC_Event_tutorial.ipynb`). Create three new directories: `data`, `figures`, and `audio`. Move the `.hdf5` files and the `.json` file into the `data` folder. Now, run through the notebook, correcting any cells where the data is loaded to now look in the `data` directory for each file to be loaded. Also, whenever a figure/plot or audio file is saved in the notebook, edit the file path so that the file is saved directly in the `figures` or `audio` directories, respectively.

```{hint}
For editing the data loading paths, consider modifying the paths contained in the variables `fnjson`, `fn_L1`, `fn_H1`, and `fn_template` so that they look in the `data` folder. Remember to also write the csv created in the very last cell directly to the `data` folder as well.
```

### [ 5 points] Installable package

In HW 2 you made `ligotools` usable as a local package that could be imported from the current directory. Now you will make it an *installable* package as discussed in [lecture](https://stat159.berkeley.edu/fall-2025/lectures/packaging/packaging/), with the appropriate `pyproject.toml` file. Use the [mytoy](https://github.com/fperez/mytoy) repository as guiding example for this and next part.

Note: for the authorship, you should list as authors "Ligo Scientific Collaboration (LSC) and `<your name>`".

### [ 5 points ] Add tests to `readligo.py`

You should add at least two small tests that test the output of the functions in `readligo.py`, part of the `ligotools` package.  Make a subfolder within the `ligotools` folder called `tests` and put in there a file called `tests_readligo.py` with your tests given as functions. 

The command `pytest ligotools` should run all those tests.

### [ 5 points ] Create `utils.py`

In the `ligotools` package, make a new module called `utils.py` and move the following functions from the notebook into `utils`: `whiten`, `write_wavfile`, `reqshift`. You will then need to update the notebook to use these functions imported from `ligotools.utils` instead.

### [ 5 points ] Make new plotting utility in `utils.py`

Find the notebook cell that begins with

```
# -- To calculate the PSD of the data, choose an overlap and a window (common to all detectors)
#   that minimizes "spectral leakage" https://en.wikipedia.org/wiki/Spectral_leakage
```

and move its plotting code into a separate utility function, then call that from the notebook.

### [ 5 points ] Add tests to `utils.py`

You should add two separate small tests to the functions in `utils.py`. These should the functions you moved from the notebook (`whiten`, `write_wavfile`, `reqshift`) and the new plotting one you made above.

The command `pytest ligotools` should run all those tests.

### [ 5 points ] MyST

Set up the repository to be a proper MyST one that builds a page for the main notebook and includes a visible Binder link in the build. Be sure can you can view a local copy of your website on the Jupyterhub, as detailed in [Lab 7](https://stat159.berkeley.edu/fall-2025/lab/lab07/lab07/).

### [ 5 points ] GitHub Pages and Actions

Deploy your website to GitHub Pages, ensuring a GitHub Action has been properly setup and configured so that, each time you push to the repo, the website automatically updates. Details on how to complete this are also provided in [Lab 7](https://stat159.berkeley.edu/fall-2025/lab/lab07/lab07/).

### [ 5 points ] Makefile

There should be a `Makefile` with the following targets

- `env`: creates and configures the environment.
- `html`: build the JupyterBook normally (calling `jupyterbook build .`). Note this build can only be viewed if the repository is cloned locally, or with the VNC desktop on the Hub.
- `clean`: clean up the `figures`, `audio`  and `_build` folders.

### [5 points] GitHub repository

In this homework we are going to evaluate the overall workflow using git and GitHub. Be sure that you repository includes:

- Clear commit messages as you make progress on the homework.
- Your repository needs to include all the tags described in the previous items.
- The README.md should include a basic description of the project with the Binder badge on it so you can directly launch Binder from there.
- Not include any other file or folder that those needed for the project. For archiving this you can include a .gitignore file with the files you want git to ignore.
- Add the link to your MyST site to GitHub 
- Complete the `ai_documentation.txt` file with descriptions of how you used AI tools for this assignment, and any prompts and output.
