## REST API

Application provides WEB interface as well as REST API, which allows integration with external client apps.

[REST API documentation](https://github.com/rtrzebinski/simple-memorizer-3/wiki/REST-API)

API only provides basic features at the moment, as development is currently focused on the WEB interface.

## Local environment

Thanks to [Laradock](https://laradock.io) project has a built in local environment with [Docker](https://www.docker.com) support. If you have [Docker](https://www.docker.com) installed you can **easily run and develop application locally** using few simple commands listed below.

### Prerequisites

- [docker](https://www.docker.com/)
- [docker-compose](https://docs.docker.com/compose/)
- [make](https://www.gnu.org/software/make/)
- `sh`

### Commands

To start local environment simply run `$ make start`.

```
simple-memorizer-3 $ make
target                         help
------                         ----
help                           Show this help
clean                          Stop all running docker containers (recommended to run before 'start' command to ensure ports are not taken)
start                          Create and start containers, composer dependencies, db migrate and seed etc. - everything in one command
build                          Build or re-build containers
up                             Start containers
down                           Stop and remove containers, networks, images, and volumes
composer-install               Composer install
composer-update                Composer update
db-create                      Create dev mysql database
db-migrate                     Migrate dev mysql database
db-seed                        Seed dev mysql database
db-fresh                       Create, migrate and seed mysql database
bash                           SSH workspace container (run bash)
test                           Run all unit tests or given test file
test-filter                    Run unit tests of given class or test method
paratest                       Run test with paratest
```
