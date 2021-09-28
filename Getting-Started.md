Make sure Python3.8 is installed in your local machine. Create a [virtual environment](https://docs.python.org/3/library/venv.html) for this project.

After cloning this repository and navigating to the root directory (contains .gitignore), activate the virtual environment and run the following commands:
1. `pip install -U pip`
2. `pip install -r requirements.txt`
3. `pre-commit install`
4. `pre-commit autoupdate`
5. `git config core.hookspath .githooks`
6. `cd web` (or however else you can move into the `kisaweb/web` directory with the `manage.py` file)
7. Follow instruction on Facebook Group on how to setup .env.dev file inside kisaweb/web directory
8. `python3 manage.py migrate` (or `py manage.py migrate` for Windows)
9. `python3 manage.py runserver`