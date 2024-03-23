Make sure Python **3.8** is installed on your local machine.

It will not work with Python 3.11 or higher

Create a [virtual environment](https://docs.python.org/3/library/venv.html) for this project.
- Make a new virtual environment in current directory: `python3.8 -m venv [venv-name]`
    - [venv-name] is conventionally `env` or `venv`. But, you can use whatever name you want.

After cloning this repository and navigating to the root directory (contains .gitignore), activate the virtual environment and run the following commands:
1. `pip3.8 install -U pip`
2. `pip3.8 install -r requirements.txt`
3. `pre-commit install`
4. `pre-commit autoupdate`
5. `git config core.hookspath .githooks`
6. `git checkout [branch-name]`
    - `[branch-name]` is the branch you would like to work on (e.g. `feat/36/faq`)
6. `cd web` (or however else you can move into the `kisaweb/web` directory with the `manage.py` file)
7. Acquire the `env.dev` file from Slack and place in the current directory ( `kisaweb/web` ) directory
    - Prepend a `.` to the `env.dev` file to make it `.env.dev`. This will make it a hidden file (will not show up in file explorer).
8. `python3.8 manage.py migrate` (or `py manage.py migrate` for Windows)
    - Will apply all the existing migrations to the database (It will basically create all the tables in the database for each app).
9. `python3.8 manage.py runserver`

If you fail in one of those steps, please restart this procedure in a different folder of your computer, and try to collect as many logs as possible. If you again face with a similar issue, feel free to request a help in the `#help` channel of the slack workspace.