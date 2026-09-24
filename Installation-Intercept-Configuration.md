# Intercept Configuration

> [!WARNING]
> Make sure this file is configured correctly. Incorrect values will prevent the game from connecting.

The `intercept.cfg` file contains **two lines**:

1. **Web server IP** — The IP address of the web server emulator.
2. **Web server port** — The port on which the web server emulator is listening.

The order of these values is important. **Do not swap them.**

When Sub Rosa launches, it connects to the configured web server emulator. The web server then provides the address of the master server to the game.

## Self-Hosting

If you are self-hosting the master server, use the following values from `config.json`:

* `master_public_ip`
* `web_server_listen_port`

See the [Config.json](Hosting-Config-Json) guide for more information about these settings.

Your `intercept.cfg` should be configured as follows:

```text
master_public_ip
web_server_listen_port
```

For example:

```text
192.168.1.100
8080
```

Make sure the values are in the correct order. The game will not work if the IP and port are swapped or incorrectly configured.