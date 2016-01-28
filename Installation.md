# Alliance Framework

Alliance — is a scalable TypeScript framework with an environment which make it possible to create shells, run the server with live-reload, etc.

## Installation

Install environment with the following command:
```bash
$ npm install alliance -g
```

## Create new project

Create an application with the following commands:
```bash
$ cd /var/www/myapp
$ alliance init
```

Then, we can fire up the server with our application:

```bash
$ alliance run --build
```

Server options:

* `--path` — application path. can be useful if application running not from the project working directory.
* `--port` — server port
* `--build` — build project before running
* `--debug` — run server with live-reload and debug output
* `--config` — path to custom configuration file

Example:

```bash
$ alliance run --port 9000 --path /var/www/myapp
```