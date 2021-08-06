# Developer Installation

In order to contribute to Grama, you will need to follow these instructions.

## Uninstall any local `py-grama` copy

```
pip uninstall py-grama
```
This is only necessary if you have previously installed a version of py-grama as a user. If you have a version of grama installed and are trying to run tests while developing, the pip installed package will be running instead, leaving your code inaccessible to be tested.

## Create a fork

Click the `Fork` button (on the top-right of the py_grama [GitHub page](https://github.com/zdelrosario/py_grama)) to create your own "forked" copy of the repository. See [this guide](https://guides.github.com/activities/forking/) for more assistance on forking

## Install locally

Clone your forked copy to your computer.

Note 1: We recommend [Anaconda Python](https://www.anaconda.com/distribution/) as your distribution, as it takes care of many of the dependencies for Grama.

Note 2: Make sure to use the `req-both.txt` requirements file; a developer install requires additional packages to run the test suite.

```bash
git clone git@github.com:${USERNAME}/py_grama.git
cd py_grama/
pip install -r req-both.txt
pip install .
```

Where ${USERNAME} is your GitHub username.

## Add to your PYTHONPATH
Adding `py_grama` to your PYTHONPATH will allow for local importing of `py_grama` throughout your system. In order to make this change follow these [instructions](https://bic-berkeley.github.io/psych-214-fall-2016/using_pythonpath.html)

## Gotcha's!

### Working in Windows
If you are running into errors while running Grama in your command line, you may find it helpful to use the [Ubuntu for Windows](https://ubuntu.com/tutorials/ubuntu-on-windows) terminal instead.
