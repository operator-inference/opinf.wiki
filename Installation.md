This page describes how to install the package locally.
To check if the package is installed, run the following in the command line.

```shell
$ pip freeze | grep rom-operator-inference
```

## Recommended: Latest Release

We recommend installing `rom_operator_inference` from [the Python Package Index](https://pypi.org/) with [`pip`](https://pypi.org/project/pip/).
This installs the [latest release](https://github.com/Willcox-Research-Group/rom-operator-inference-Python3/releases).

```shell
$ python3 -m pip install --user rom-operator-inference
```

## Latest Commit to Master Branch

The following command installs the latest version from the master branch, which may or may not be associated with [an official release](https://github.com/Willcox-Research-Group/rom-operator-inference-Python3/releases).
This requires [`git`](https://git-scm.com/).

```shell
$ python3 -m pip install git+https://github.com/Willcox-Research-Group/rom-operator-inference-Python3.git
```

## Source Code

The final option is to download the entire repository (including tests, etc.) and install it from source.
This requires [`git`](https://git-scm.com/).

```shell
$ git clone https://github.com/Willcox-Research-Group/rom-operator-inference-Python3.git
$ python3 -m pip install rom-operator-inference-Python3
```