# New Kedro Project
Look at this [guide](https://kedro.readthedocs.io/en/stable/tutorial/spaceflights_tutorial.html#kedro-project-development-workflow) from Kedro.

## Install prerequisites
- git
- conda

## Create & goto Projects directory
```
cd ~/
mkdir python_projects
cd python_projects
```
## Create virtual environment, install & run kedro
```
conda create --name kedro-environment python=3.7 -y
conda activate kedro-environment
pip install kedro
kedro info
kedro new
```
- a project folder gets generated automatically

## Add version control
- Init git repo (has to be initialized, even if there is already a .gitignore)
```
cd kedro-project
git init
git add .
git commit -m "Initial commit"
```
- Create remote repo
   - same name, no readme
- Push to origin
```
git remote set-url origin https://github.com/<username>/<repo-name>.git
git push origin master
```
## set up environment
- run `pip install -r src/requirements.txt`

## Manage dependencies
- Location
   - pip dependencies: `src/requirements.txt`
   - conda dependencies: `src/environment.yml` (needs to be created)
- Add dependencies:
   - add to `requirements.txt`
   - run `pip install -r src/reqirements.txt`