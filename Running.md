There are many ways to run gimmeasearx, such as with Docker or through a systemd service.

## Running with Docker or Podman

```sh
docker build -t gimmeasearx .
docker run --name gimmesearx -d -ti -p 8080:8080 gimmeasearx
```

The docker instance should be up and running. You can access it via [localhost:8080](http://localhost:8080).

## Running as openrc-service

```
$ go build gimmeasearx.go
$ sed -i "s|TEMPLATE_DIR|$PWD|" services/openrc/openrc-service
# cp gimmeasearx /usr/local/bin
# cp services/openrc/openrc-service /etc/init.d/gimmeasearx
```
You can change the port via the `PORT` environment variable.
The instance should be up and running. You can access it via [localhost:8080](http://localhost:8080).

## Running with systemd

```
$ go build gimmeasearx.go
$ sed -i "s|TEMPLATE_DIR|$PWD|" services/systemd/gimmeasearx.service
# cp gimmeasearx /usr/bin
# cp services/systemd/gimmeasearx.service /usr/lib/systemd/system
# systemctl enable --now gimmeasearx
```
The instance should be up and running. You can access it via [localhost:8080](http://localhost:8080).