# Hosting Without Docker

You can run the Sub Rosa Server Emulator directly on your system without using Docker.

## 1. Download the Server

Go to the [Releases](https://github.com/MrNatanael/SubrosaServerEmulator/releases) page and download the appropriate binary for your platform.

## 2. Generate the Configuration

Run the downloaded binary once:

```bash
./SubrosaServerEmulator
```

The server will automatically generate a `config.json` file.

## 3. Configure the Server

Edit `config.json` according to the [Config.json](Hosting-Config-Json) guide.

## 4. Start the Server

Restart the server after configuring `config.json` so the changes take effect.

## 5. Connect to the Server

To connect to your master server, follow the appropriate [Installation](Installation) guide.
