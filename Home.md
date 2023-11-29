# Python Environment Installation

**Update and Upgrade**
``` 
sudo apt update && sudo apt upgrade
```

**Install necessary tools**
```
sudo apt-get install -y make build-essential libssl-dev zlib1g-dev \
libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev \
libncursesw5-dev xz-utils tk-dev libffi-dev liblzma-dev python3-openssl
```

**pyenv installation**
```
curl https://pyenv.run | bash
export PATH="$HOME/.pyenv/bin:$PATH"
eval "$(pyenv init -)"
eval "$(pyenv virtualenv-init -)"
$exec "$SHELL"

pyenv install 3.9.15
pyenv global 3.9.15
python3 -m venv .venv
```

**Activate python virtual environment**
```
source .venv/bin/activate
```

**Install python modules and libraries**
```
pip install jupyter papermill scipy numpy pandas openpyxl \
psycopg2-binary scikit-learn imbalanced-learn matplotlib \
plotnine seaborn jupyterlab flask_bcrypt python-dotenv
```

**Install poetry**
```
curl -sSL https://install.python-poetry.org | python3 -

export PATH="/home/@username/.local/bin:$PATH"
```

**Install Jupyter notebook**
```
sudo apt update
poetry add jupyter
```

**Install MySQL**
```
sudo apt update
sudo apt install mysql-server
```

**Install Postgresql**
```
sudo apt update
sudo apt install postgresql postgresql-contrib
```

**Install Ploomber**
```
sudo apt update
sudo apt install postgresql postgresql-contrib
```






