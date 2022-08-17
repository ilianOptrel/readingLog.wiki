# Install prerequisites
- git
- conda

# Create & goto Projects directory
```
cd ~/
mkdir python_projects
cd python_projects
```
# Create virtual environment, install & run kedro
```
conda create --name kedro-environment python=3.7 -y
conda activate kedro-environment
pip install kedro
kedro info
kedro new
```
- a project folder gets generated automatically

# Init git repo
```
cd kedro-project
git init
git add *
git commit -m "Initial commit"
```
- has to be initialized, even if there is already a .gitignore