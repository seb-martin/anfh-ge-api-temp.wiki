## Prérequis

Docker nécessite une installation 64 bits quel que soit votre version CentOS.
Le noyau doit être en version 3.10 au minimum.

```sh
uname -r
```

## Yum

Mis à jour de l'utilitaire `yum`.

```sh
sudo yum update yum
```

## Git

Installer `git`.

```sh
sudo yum install git
```

Vérifier l'installation.

```sh
git --version
```

## Docker Engine

Ajouter le repo yum.

```sh
sudo tee /etc/yum.repos.d/docker.repo <<-'EOF'
[dockerrepo]
name=Docker Repository
baseurl=https://yum.dockerproject.org/repo/main/centos/$releasever/
enabled=1
gpgcheck=1
gpgkey=https://yum.dockerproject.org/gpg
EOF
```

Installer le package Docker.

```sh
sudo yum install docker-engine
```

Démarrer le daemon Docker

```sh
sudo service docker start
```

Vérifier que Docker est installé correctement en exécutant une image de test dans un container

```sh
sudo docker run hello-world
```

Démarrer le daemon Docker au boot

```sh
sudo chkconfig docker on
```


## Docker Compose

Installer Docker Compose

```sh
curl -L https://github.com/docker/compose/releases/download/1.5.2/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose
```

Tester l'installation

```sh
docker-compose --version
```

## Références

- [How To Install Git on CentOS 7](https://www.digitalocean.com/community/tutorials/how-to-install-git-on-centos-7)
- [Docker : Installation on CentOS](https://docs.docker.com/engine/installation/centos/)
- [Install Docker Compose](https://docs.docker.com/compose/install/)
