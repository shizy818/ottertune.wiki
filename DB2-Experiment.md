# Prerequisit
Install [virtualBox](https://www.virtualbox.org/wiki/Downloads) or VMWare

# Setup with Vagrant

1. Install Vagrant
```
brew install vagrant
```

2. Clone OtterTune
```
git clone -b db2 https://github.com/shizy818/ottertune.git
```

3. Initialize the vagrant box
```
cd ottertune/server/website/script/installation
vagrant up
```
![s1](https://github.com/shizy818/ottertune/blob/master/doc/s1.png)

> If any error, check log file `vm_build.log`. Fix `boostrap.sh` script and rerun with `vagrant provision`.

4. Connect to the vagrant box
```
vagrant ssh
```
![s2](https://github.com/shizy818/ottertune/blob/master/doc/s2.png)

# Development (Test Website)

1. Reload database with fake data 
```
cd /ottertune/server/website
fab create_test_website
```
![s3](https://github.com/shizy818/ottertune/blob/master/doc/s3.png)

2. Edit ALLOWED_HOSTS (Optional)

Modify file `/ottertune/server/website/website/settings/credentials.py`

```python
ALLOWED_HOSTS = ['0.0.0.0', '9.30.211.248']
```

3. Start the development server

```
fab start_debug_server
```
Now open up a browser on your host machine and navigate to http://localhost:8000. You should see OtterTune's login page being served from the VM that was setup by Vagrant. Sign in as the test user using the following credentials:

* username: user
* password: abcd123

![s4](https://github.com/shizy818/ottertune/blob/master/doc/s4.png)
![s5](https://github.com/shizy818/ottertune/blob/master/doc/s5.png)

# Development (Postgresql)

## Server Side

```
cd /ottertune/server/website/

# migrate the Django models into the database
python3 manage.py makemigrations website
python3 manage.py migrate

# start website server
bash django.sh

# start celery
bash celery.sh

# start celery beat
bash beat.sh

# make sure rabbitmq ready
sudo systemctl restart rabbitmq-server
```

## Client Side

### Create Project/Session

Open http://0.0.0.0:8000, create a new tuning project and session
![s6](https://github.com/shizy818/ottertune/blob/master/doc/s6.png)

Remember upload code in the session page and paste into file `/ottertune/client/driver/driver_config.py`
![s7](https://github.com/shizy818/ottertune/blob/master/doc/s7.png)

```python
# Code for uploading new results to the website
UPLOAD_CODE = 'X3AAP3ODP2I32ZBM3YPB'
```

### Install & Config PostgreSql

```
# Create the file repository configuration:
sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'

# Import the repository signing key:
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -

# Update the package lists:
sudo apt-get update

# install postgresql 9.6
sudo apt-get install -y postgresql-9.6
```

Change postgresql password
```shell
# client tool psql
sudo -u postgres psql
postgres=# ALTER USER postgres WITH PASSWORD 'abcd123';
postgres=# \q
```

Modify config file `sudo vi /etc/postgresql/9.6/main/postgresql.conf`
```python
listen_addresses = '*'
```

Add 1 line at the end of file `/etc/postgresql/9.6/main/pg_hba.conf`
```python
host all all 0.0.0.0/0 trust
```

Restart & test
```
# restart postgresql
sudo /etc/init.d/postgresql restart

# test connection
psql -U postgres -h 0.0.0.0
```

### build OltpBench
```
cd ~
git clone https://github.com/oltpbenchmark/oltpbench.git

cd oltpbench
ant bootstrap
# download dependencies
ant resolve
# compile the project
ant build
```

change config file `~/oltpbench/config/tpcc_config_postgres.xml`
```xml
    <!-- Connection details -->
    <dbtype>postgres</dbtype>
    <driver>org.postgresql.Driver</driver>
    <DBUrl>jdbc:postgresql://localhost:5432/tpcc</DBUrl>
    <username>postgres</username>
    <password>abcd123</password>
    <isolation>TRANSACTION_READ_COMMITTED</isolation>
```

load oltpbench into target DBMS(postgresql)
```
# create tcpp database
cd /ottertune/client/driver
fab create_database

psql -U postgres -h 0.0.0.0
postgres=# grant all privileges on database tpcc to postgres;
postgres=# \q

# load oltpbench
fab load_oltpbench
```

## Build controller

Create controller config
```
cd /ottertune/client/driver
fab create_controller_config
```

Generated result `/ottertune/client/controller/config/postgres_config.json`
```json
{
  "database_type": "postgres",
  "database_url": "jdbc:postgresql://0.0.0.0:5432/tpcc",
  "username": "postgres",
  "password": "abcd123",
  "upload_code": "DEPRECATED",
  "upload_url": "DEPRECATED",
  "workload_name": "tpcc"
}
```

Start build
```
# install sdkman & gradle
curl -s "https://get.sdkman.io" | bash
source "/root/.sdkman/bin/sdkman-init.sh"
sdk install gradle 6.4.1

cd /ottertune/client/controller
gradle build
```

## Run loop
```
cd /ottertune/client/driver
fab run_loops:max_iter=10
```