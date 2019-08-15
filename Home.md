# Steps for Start(Simple Version)

Assume already installed python3.

## with VSCode

* Install docker extension

* Make a empty folder and 

* 'Cmd + Shift + P' and type 'Docker:Add Docker Files to Workspace...'

* 'Dockerfile', 'docker-compose.yml', 'docker-compose.debug.yml' will be made.


## Make virtualenv and make 'requirements.txt' for easy deployment

* type below on terminal

`python -m pip install virtualenv`

* if you can see warning like 'WARNING: The script virtualenv is installed in '/Users/UserName/Library/Python/3.7/bin' which is not on PATH.' add python path to PATH.

`export PATH=$PATH:/Users/UserName/Library/Python/3.7/bin`

* make virtualenv though this cmd. though this {env_name_what_you_want} folder will be made on you workspace.

`virtualenv {env_name_what_you_want}`

* can activate virtualenv through execute it on terminal.

Mac(linux also maybe...) : {env_name_what_you_want}/bin/activate
Windos : {env_name_what_you_want}/bin/activate.ps1

Mac : `. {workspace_path}/{env_name_what_you_want}/bin/activate`

* you can deactivate virtualenv though this cmd.

`deactivate`

* to export "requirements.txt", type this cmd on terminal.

`python -m pip freeze > requirements.txt`

## Path on "Dockerfile" execute this cmd.

* build docker.

`docker build -t {docker_image_name} .`

* or run docker.

`docker run -d -p 24:24 {docker_image_name}`