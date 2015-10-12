The procedure for building the application is simple. Ideally it should be just a matter of running a script. If additional steps are needed to build the application, they should be clearly explained and easy to follow. If the application requires deployment, it should also be very simple to deploy the application.

Our test server is located on the following address:
`http://46.101.229.73:8080/`

In order to update our project we just run following script on the server:
```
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

echo "[+] Applying database migrations..." && echo
$ENV_DIR/bin/python /home/deployer/taas/manage.py migrate --noinput > /dev/null

echo "[+] Compiling grunt files..."
grunt build > /dev/null

echo "[+] Collecting static files..." && echo
$ENV_DIR/bin/python /home/deployer/taas/manage.py collectstatic --noinput > /dev/null

echo "[+] Restaring Nginx service..." && echo
sudo service nginx restart > /dev/null

echo "[+] Restarting uWSGI service..." && echo
sudo service uwsgi restart > /dev/null
```