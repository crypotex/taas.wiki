## Deploy application locally

In order to build, deploy and test application locally follow [Tartu Agility Arenguselts](http://taas.readthedocs.org/en/latest/developer/guide.html) documentation web page.

## Deploy application on server

In order to build our application, we wrote Bash script, which is responsible for doing all the modification steps. It completes following tasks:
- Updates source code from the git repository. Currently branch is develop, because our server is in develop mode.
- Removes all compiled python files. These prevents HTTP server from using already compiled files.
- Applies database migrations. These updates MySQL database with new or/and updated tables.
- Separates static files, such as images, javascript, html from python code. These helps to serve static files separately from the main project.
- As we use Nginx as our HTTP server, it is also restarted after updating project data.
- We use uWSGI socket for HTTP server and Django communication. It is restarted as well.

Our test server is located on the following address:
`http://broneering.taas.ee`

This is the script, which we use:
```
#!/bin/bash
# -*- coding: utf-8; indent-tabs-mode: nil; tab-width: 4; -*-
set -e

HOME_DIR="/home/deployer"
project_name="taas"

if [ "$(whoami)" != "deployer" ]; then
    echo "Please execute this script as deployer user."
    exit 1
fi

PROJECT_DIR="$HOME_DIR/$project_name"

if [ ! -d "$PROJECT_DIR" ]; then
    echo "Project $PROJECT_DIR doesn't exist, aborting."
    exit
fi

ENV_DIR="$HOME_DIR/$project_name/venv"

if [ ! -d "$ENV_DIR" ]; then
    echo "Virtual environment $ENV_DIR doesn't exist, aborting."
    exit
fi

echo "[+] Changing working directory to $PROJECT_DIR..." && echo
cd "$PROJECT_DIR"

echo "[+] Checking out master branch..." && echo
git checkout master > /dev/null

echo "[+] Pulling updates for the master branch..." && echo
git pull origin master > /dev/null

echo "[+] Removing .pyc files..." && echo
find . -name "*.pyc" -exec rm -rf {} \;

echo "[+] Installing project dependencies..." && echo
$ENV_DIR/bin/python /home/deployer/taas/setup.py install > /dev/null

echo "[+] Compiling translation files..." && echo
$ENV_DIR/bin/python /home/deployer/taas/manage.py compilemessages > /dev/null

echo "[+] Applying database migrations..." && echo
$ENV_DIR/bin/python /home/deployer/taas/manage.py migrate --noinput > /dev/null

echo "[+] Collecting static files..." && echo
$ENV_DIR/bin/python /home/deployer/taas/manage.py collectstatic --noinput > /dev/null

echo "[+] Restaring Nginx service..." && echo
sudo service nginx restart > /dev/null

echo "[+] Restarting uWSGI service..." && echo
sudo service uwsgi restart > /dev/null

echo "[+] Restarting Celery supervisor..." && echo
sudo supervisorctl restart taas-celery > /dev/null
```