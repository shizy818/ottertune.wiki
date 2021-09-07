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

1. Server Side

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

2. Client Side

## Create Project/Session

Open http://0.0.0.0:8000, create a new tuning project and session
![s8](https://github.com/shizy818/ottertune/blob/db2/doc/s8.png)

Remember upload code in the session page and paste into file `/ottertune/client/driver/driver_config.py`
![s9](https://github.com/shizy818/ottertune/blob/db2/doc/s9.png)

```python
# Code for uploading new results to the website
UPLOAD_CODE = 'QI0D8Q5MMBIAZB5F1BDW'
```

## Start DB2 community edition container

Install docker.io
```shell
sudo apt install docker.io
```

Start container
```shell
sudo docker run -itd --name mydb2 --privileged=true -p 50000:50000 -e LICENSE=accept -e DB2INST1_PASSWORD=test123 -e DBNAME=testdb -v /home/vagrant/database:/database ibmcom/db2
```

Test jdbc connection (https://mvnrepository.com/artifact/com.ibm.db2.jcc/db2jcc/db2jcc4)
```shell
java -classpath /<path>/db2jcc-db2jcc4.jar com.ibm.db2.jcc.DB2Jcc -user db2inst1 -password test123 -url "jdbc:db2://localhost:50000/testdb"
```

However, JDBC connection might fail. [stackoverflow 68790321](https://stackoverflow.com/questions/54631872/error-opening-socket-to-server-while-connecting-to-database/68790321#68790321)
```shell
[jcc][10512][13714]Failed to create connection.
  SQLCODE: -4499
  SQLSTATE: 08001
  Message: [jcc][t4][2030][11211][4.12.55] A communication error occurred during operations on the connection's underlying socket, socket input stream,
or socket output stream.  Error location: Reply.fill() - insufficient data (-1).  Message: Insufficient data. ERRORCODE=-4499, SQLSTATE=08001
```

Get into container with `sudo docker exec -it mydb2 bash`. Remove ipv6 lines and keep only following in /etc/hosts file.
```shell
127.0.0.1       localhost
172.17.0.2      def55f9a8b0f
```

Restart container
```
sudo docker kill mydb2
sudo docker rm mydb2

sudo docker run -itd --name mydb2 --privileged=true -p 0.0.0.0:50000:50000 -e LICENSE=accept -e DB2INST1_PASSWORD=test123 -e DBNAME=testdb -v /home/vagrant/database:/database ibmcom/db2
```

Wait one minute or two to ensure jdbc connection succeed
```
[jcc][10516][13709]Test Connection Successful.

DB product version = SQL11056
DB product name = DB2/LINUXX8664
DB URL = jdbc:db2://localhost:50000/testdb
DB Drivername = IBM Data Server Driver for JDBC and SQLJ
DB OS Name = Linux
```

### build OltpBench
```
cd ~
git clone https://github.com/oltpbenchmark/oltpbench.git
```

Add db2 JDBC driver dependency in `~/oltpbench/ivy.xml`
```xml
<dependency org="com.ibm.db2.jcc" name="db2jcc" rev="db2jcc4"/>
```

Build oltpbench
```
cd ~/oltpbench
ant bootstrap
# download dependencies
ant resolve
# compile the project
ant build
```

copy `sample_db2tpcc_config.xml`
```shell
cp ~/oltpbench/config/sample_db2tpcc_config.xml ~/oltpbench/config/tpcc_config_db2.xml
```

change config file `~/oltpbench/config/tpcc_config_db2.xml`
```xml
   <!-- Connection details -->
   <dbtype>db2</dbtype>
   <driver>com.ibm.db2.jcc.DB2Driver</driver>
   <DBUrl>jdbc:db2://localhost:50000/tpcc</DBUrl>
   <username>db2inst1</username>
   <password>test123</password>
   <isolation>TRANSACTION_SERIALIZABLE</isolation>
   <scalefactor>2</scalefactor>
   <terminals>2</terminals>
```

load oltpbench into target DBMS(postgresql)
```
# create tcpp database
cd /ottertune/client/driver
fab create_database

# load oltpbench
fab load_oltpbench
```

## Build controller

Create controller config
```
cd /ottertune/client/driver
fab create_controller_config
```

Generated result `/ottertune/client/controller/config/db2_config.json`
```json
{
  "database_type": "db2",
  "database_url": "jdbc:db2://0.0.0.0:50000/tpcc",
  "username": "db2inst1",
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
source "/home/vagrant/.sdkman/bin/sdkman-init.sh"
sdk install gradle 6.4.1

cd /ottertune/client/controller
gradle build
```

## Run loop
```
cd /ottertune/client/driver
fab run_loops:max_iter=10
```