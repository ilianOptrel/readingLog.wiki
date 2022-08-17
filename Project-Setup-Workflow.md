Following the Kedro [Standard Development Workflow](https://kedro.readthedocs.io/en/stable/tutorial/spaceflights_tutorial.html#kedro-project-development-workflow).

# 1. Set up the project template

## Install prerequisites
- git
- conda

## Project directory
```
cd ~/
mkdir python_projects
cd python_projects
```
## Create virtual environment
```
conda create --name kedro-environment python=3.7 -y
conda activate kedro-environment
```
## Run kedro
```
pip install kedro
kedro info
kedro new
```
- a project folder gets generated automatically

## Set up environment
```
pip install -r src/requirements.txt
```

## Set up version control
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

## Set up configuration
- delete `conf/base/logging.yml` in order to use kedro's built-in logging config
- add credentials

# 2. Set up the data
- Copy the data into the corresponding folder (e.g. `data/01_raw/`)
- Add the required dependencies to the `src/requirements.txt` file
```
kedro[pandas.CSVDataSet, pandas.ExcelDataSet, pandas.ParquetDataSet]
```
- Test
```
kedro ipython
companies = catalog.load("companies")
companies.head()
exit()
```
- Troubleshooting
   - In case of `NameError: name 'catalog' is not defined` or
   - `WARNING  Kedro extension was registered but couldn't find a Kedro project. Make sure you run '%reload_kedro <path_to_kedro_project>'.`
   - run `%reload_kedro  C:\Users\ilja\python_projects\maque-simulator`

## 3. Create the pipeline
- asdf

## 4. Package the project 
- adf

## Manage dependencies
- Location
   - pip dependencies: `src/requirements.txt`
   - conda dependencies: `src/environment.yml` (needs to be created)
- Add dependencies:
   - add to `requirements.txt`
   - run `pip install -r src/reqirements.txt`