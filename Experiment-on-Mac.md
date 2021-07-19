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

4. Connect to the vagrant box
```
vagrant ssh
```

# Development (Test Website)

1. Reload database with fake data 
```
cd /ottertune/server/website
fab create_test_website
```

2. Start the development server
```
fab start_debug_server
```
Now open up a browser on your host machine and navigate to http://localhost:8000. You should see OtterTune's login page being served from the VM that was setup by Vagrant. Sign in as the test user using the following credentials:

* username: user
* password: abcd123


