# Python Virtual Environments with Conda

A short reference of the conda commands I use to create and manage Python environments.

A virtual environment keeps the packages of each project separate. Two projects can then use different versions of the same package without breaking each other.

## Create and use an environment

```bash
conda create -n myenv python=3      # create an environment called "myenv"
conda env list                      # list all environments
conda activate myenv                # switch to the environment
conda deactivate                    # leave the environment
```

## Manage packages

```bash
conda list                          # packages in the active environment
conda install numpy pandas=1.2.1    # install packages (optionally a specific version)
conda upgrade pandas                # upgrade a package
conda remove numpy                  # remove a package
conda install seaborn matplotlib
```

## Share and remove an environment

```bash
conda env export > environment.yaml   # save the environment, so others can recreate it
conda env create -f environment.yaml  # recreate an environment from the file
conda env remove -n myenv             # delete the environment
```

## The same with pip and venv

```bash
python -m venv .venv
source .venv/bin/activate             # Windows: .venv\Scripts\activate
pip install -r requirements.txt
pip freeze > requirements.txt         # save the installed packages
```
