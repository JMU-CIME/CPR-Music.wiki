1. https://sqlitebrowser.org/
1. vscode
1. python 3.8 (not 3.9 or 3.10)
1. node 16.8+ (but < 17), preferably via installed via nvm or (on windows, which maybe happens automatically) chocolatey
    ```
    curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash
    exec $SHELL
    nvm install 16
    nvm use 16
    ```
1. sqlite
1. [git](https://git-scm.com/downloads)
1. [GitHub Desktop](https://desktop.github.com/)
1. Fork project repositories
    1. https://github.com/JMU-CIME/CPR-Music-Backend
    1. https://github.com/JMU-CIME/CPR-Music
1. clone the forks
1. start with the backend
    1. open a terminal (git bash, Terminal, command prompt, powershell)
        * press <kbd>windows</kbd> + <kbd>R</kbd> this should bring up the `Run Dialog` and type `cmd` and press <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>enter</kbd> to open the command prompt
    1. Navigate to the backend repo (clone)
        1. `cd <place where you cloned it`
        1. `dir` to show the contents 
        1. or maybe cd .. from there?
        1. create a venv with `python -m venv venv-musiccpr`
        1. cd down into the cloned repo again (CPR-Music, or whatever)
    1. activate venv `..\venv-musiccpr\Scripts\activate.bat`
    1. install requirements `pip install -r requirements/local.txt` (this may take a while)
        1. might need to run `pip install --upgrade pip` before
    1. possibly fix base.py
        1. `DATABASE_URL=sqlite:///db.sqlite`
    1. `python manage.py migrate`
    1. `python manage.py createsuperuser`
    1. `python manage.py runserver`
1. now the front end
    1. cd into the project
    1. `npm i` (this will install the dependencies listed in `package.json` (and any of their dependencies, and so on)
    1. Create a file in the root of the frontend repository called `.env.local` (there should  already be `.env.production` and `.env.development`). In this file, have contents like: 
        ```
        SECRET=anythingyouwantexceptImNotSureWhatSymbolsAreOKInHere
        NEXTAUTH_URL="http://localhost:3000"
        ```
    1. `npm run dev`

## Fix for too new node version on windows

`choco install nodejs.install --version 16.13.0 --allow-downgrade` from [slack](https://lab-lab-lab.slack.com/archives/C03840V096Y/p1655259313927359?thread_ts=1655216949.529019&cid=C03840V096Y)

## Action Items
1. Form opinion about usefulness of WSL

## v0 login for testing (back over in https://tele.band)
1. student: `860f629b`
1. teacher:
    * `stewarmc@jmu.edu`
    * `J66aXbDYq7wHp6Ln2!VeF2CKrVGpwCV3N_NihpV_sApZ8kv2rok8cuLiZHrnAPmF`