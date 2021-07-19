# Setup with Vagrant

1. Install Vagrant
```
brew install vagrant
```

2. Clone OtterTune
```
git clone https://github.com/shizy818/ottertune.git
```

3. Initialize the vagrant box
```
cd ottertune/server/website/script/installation
vagrant up
```
![s1](https://github.com/shizy818/ottertune/blob/master/doc/s1.png)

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

2. Start the development server
```
fab start_debug_server
```
Now open up a browser on your host machine and navigate to http://localhost:8000. You should see OtterTune's login page being served from the VM that was setup by Vagrant. Sign in as the test user using the following credentials:

* username: user
* password: abcd123

![s4](https://github.com/shizy818/ottertune/blob/master/doc/s4.png)
![s5](https://github.com/shizy818/ottertune/blob/master/doc/s5.png)

# Development (Postgresql)

1. Install & Config PostgreSql
```
# Add PostgreSQL Apt Repository
wget -q https://www.postgresql.org/media/keys/ACCC4CF8.asc -O - | sudo apt-key add - 

# install postgresql 9.6
sudo apt-get install postgresql-9.6

# client tool psql
sudo -u postgres psql

# change password
postgres=# ALTER USER postgres WITH PASSWORD 'abcd123';

# test connection
psql -U postgres -h 0.0.0.0
```

2. Server Side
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
```

3. Client Side
```

```