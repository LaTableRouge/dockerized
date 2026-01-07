# Traefik Dockerized

A simple Docker development environment with Traefik, MariaDB, Redis, and MailDev.

## What is this?

This project provides a complete local development environment using Docker, similar to **Laragon** (Windows) or **WAMP** (Windows), but cross-platform and containerized. Instead of installing web servers, databases, and other tools directly on your machine, everything runs in isolated Docker containers. This means you get a clean, consistent development environment that works the same way on macOS, Linux, and Windows, without polluting your system with multiple service installations. Just like Laragon or WAMP give you Apache/Nginx, MySQL, and PHP in one package, this setup gives you Traefik (reverse proxy), MariaDB, Redis, and MailDev (email testing) - all ready to use with a single `docker-compose up` command.

## Requirements

- [Docker](https://www.docker.com/)
- [Docker Compose](https://docs.docker.com/compose/)
- [Git](https://git-scm.com/)

## Installation

Update your hosts:

- macOS: `nano /etc/hosts`
- Linux (Debian-based): `vim /etc/hosts`

And add:

```
127.0.0.1 local.maildev.fr traefik.lh
```

Clone the repository and run:

```sh
$ docker-compose up -d
```

## Local Interfaces Access

- [Traefik interface](http://traefik.lh)
- [MailDev interface](http://local.maildev.fr)

## Services Usage

### Redis

```sh
$ docker-compose exec redis bash
$ redis-cli
```

### MariaDB

MariaDB is available on `localhost:3317` or inside the container as `dockerize_mariadb` with credentials:

- **User:** root
- **Password:** root

To connect using a MySQL/MariaDB client (Sequel Ace, TablePlus, MySQL Workbench, etc.), use these connection settings:

- **Host:** `127.0.0.1`
- **Port:** `3317` (⚠️ Important: use 3317, not 3306)
- **Username:** `root`
- **Password:** `root`

> **Note:** If you get a connection error, make sure:
>
> - Docker Desktop is running
> - The containers are up: `docker-compose ps`
> - You're using port **3317**, not 3306

## Resources

- [Traefik](https://containo.us/traefik/)
- [Traefik Documentation](https://docs.traefik.io/)
- [Docker](https://www.docker.com/)
- [Docker Compose](https://docs.docker.com/compose/)
- [MailDev](https://github.com/maildev/maildev)
