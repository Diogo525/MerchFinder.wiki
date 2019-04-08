- Docker configuration in Ubuntu 16.04
```
sudo apt-get update

sudo apt-get install apt-transport-https ca-certificates curl gnupg-agent software-properties-common

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"

sudo apt-get update

sudo apt-get install docker-ce docker-ce-cli containerd.io

sudo systemctl status docker
```

- To allow the use of docker commands without sudo, execute the command:
```
sudo usermod -aG docker <login-username>
```

Finally logout and login again into the user account.

- To test if the installation was successful, run:
```
docker run hello-world
```