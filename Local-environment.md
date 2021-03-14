# macOS native

### Requirements

- PHP

```
$ brew install php@8.0
$ brew unlink php
$ brew link --overwrite --force php@8.0
```

- composer

```
$ brew install composer
```

- mysql

```
$ brew install mysql@5.7
$ brew services start mysql@5.7
$ echo 'export PATH="/usr/local/opt/mysql@5.7/bin:$PATH"' >> ~/.bash_profile
$ source ~/.bash_profile
```

### Commands

```
$ make
target                         help
------                         ----
help                           Show this help
start                          create, migrate and seed db; install dependencies; run application
test                           run tests in parallel

$ make start

$ make test
```