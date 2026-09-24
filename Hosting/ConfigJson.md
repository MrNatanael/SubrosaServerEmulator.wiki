# Config.json

The `config.json` file contains the configuration parameters required to run a master server.

## Parameters

* `master_listen_ip`
  The IP address the master server will listen on. When running inside Docker, set this to `0.0.0.0`.

* `master_public_ip`
  The public IP address of the server. This is the address that clients will use to connect to the master server.

* `web_server_listen_ip`
  The IP address the web server will listen on. When running inside Docker, set this to `0.0.0.0`.

* `master_listen_port`
  The port the master server will listen on. If you change this port while running inside Docker, make sure to update the corresponding port in `docker-compose.yml`.

* `web_server_listen_port`
  The port the web server will listen on.

* `log_level`
  Sets the minimum log level that will be displayed:

  * `0` — Debug
  * `1` — Info
  * `2` — Warning
  * `3` — Error
