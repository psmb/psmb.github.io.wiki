## Prerequisites

The most painless way to run our stack is to have the latest version of Ubuntu installed on your laptop. If you don't like Ubuntu, you may use any other version of Linux that runs Docker without problem.

If you have Windows or Mac machine and don't want to install Linux on it, you can try using boot2docker or Docker Toolbox to run docker, but this way of working will have serious limitations. Think twice, it may be easier to dual but Linux in the long run...

## Install with Docker

1. Install Docker [Docker-maintained Package Installation for Ubuntu](https://docs.docker.com/installation/ubuntulinux/#ubuntu-trusty-1404-lts-64-bit)
2. Install docker-compose
 * Download the binary file to user folder (to avoid permission issues): `curl -L https://github.com/docker/compose/releases/download/1.1.0/docker-compose-`uname -s`-`uname -m` > ~/docker-compose`
 * Move to bin: `sudo mv ~/docker-compose /usr/local/bin/docker-compose`
 * Make executable: `sudo chmod +x /usr/local/bin/docker-compose`
3. Create a directory where your project files will be. By convention `/home/username/docker/project-name`
4. Copy contents of https://github.com/psmb/SfiDistr/blob/master/docker-compose.yml and adjust environment variable `REPOSITORY_URL` to the repository url of the project you are installing (e.g. "https://github.com/psmb/SfiDistr") and `VIRTUAL_HOST` to all host names by which you want your container to be accessible (e.g. "sfi,www.sfi,dev.sfi").
5. For local development:
  * Add local domain name (e.g. `sfi` instead of `sfi.ru`) to `/etc/hosts` and point it to `127.0.0.1`
  * Define custom local port for web container to run on. E.g. `- 88888:80` to run on port 8888. This port needs to be different for every local project.
  * You may also want to adjust ssh container's port number.
6. To be able to login to your ssh docker container you need to follow this guide at least up to step 4: https://help.github.com/articles/generating-ssh-keys/
7. Run `sudo docker-compose up -d` from the same directory and wait some minutes before all needed images are downloaded and started (about 10 min on good connection).
8. To run Flow commands, ssh into the container with `ssh -p1122 www@localhost`
9. To import website data:
  * Enter ssh container (see steps 6,8).
  * Generate ssh key from within ssh container and add it to Github (just as you did for the key with which you access the ssh container itself in step 6)
  * Ask server admin to include your Github username to allowed list and to reboot the ssh container on server
  * TODO: write how to sync files with Ansible

###Install manually with Composer

1. Configure your LAMP stack, setup the database, Redis and so on
2. Run `git clone https://github.com/psmb/SfiDistr.git`
3. Run `composer install` 
4. Update `Configuraion/Settings.yaml` with relevant configuraion.
5. See step (7) of previous method.
