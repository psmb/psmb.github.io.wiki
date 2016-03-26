Replace all upper-case placeholders to relevant values (e.g. `GITHUB_REPO_URL_HERE` -> `https://github.com/psmb/SfiDistr`)

```
dbdata:
  image: busybox:latest
  command: echo dbdata
  volumes:
    - /var/lib/mysql

redis:
  image: redis

db:
  image: million12/mariadb:latest
  expose:
    - '3306'
  volumes_from:
    - dbdata
  environment:
    MARIADB_PASS: pass
  restart: always

webdata:
  image: busybox:latest
  command: echo webdata
  volumes:
    - /data
    - ./Persistent:/data/www/shared/Data/Persistent

web:
  image: dimaip/neos-bare:latest
  ports:
    - 'WEB_SERVER_PORT_HERE:80'
  links:
    - db:db
    - redis:redis
  volumes_from:
    - webdata
  environment:
    VIRTUAL_HOST: 'DOMAIN,dev.DOMAIN,next.DOMAIN'
    REPOSITORY_URL: 'GITHUB_REPO_URL_HERE'
  restart: always

ssh:
  image: million12/php-app-ssh:php-70
  ports:
    - 'SSH_PORT_HERE:22'
  links:
    - db:db
    - web:web
    - redis:redis
  volumes_from:
    - webdata
  environment:
    IMPORT_GITHUB_PUB_KEYS: YOUR_GITHUB_NAME_HERE
  restart: always
```