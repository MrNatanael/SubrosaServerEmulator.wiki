# Hosting With Docker

The easiest way to host the Sub Rosa Server Emulator is using the provided Docker configuration.

## 1. Clone the Repository

Clone the repository and enter its directory:

```bash
git clone https://github.com/MrNatanael/SubrosaServerEmulator.git
cd SubrosaServerEmulator
```

## 2. Configure the Server

Inside the `docker` directory, create a copy of `default.config.json` named `config.json`:

```bash
cd docker
cp default.config.json config.json
```

Edit `config.json` according to the [Config.json](Hosting-Config-Json) guide.

## 3. Start the Server

Once the configuration is complete, start the server with:

```bash
docker-compose up -d
```

## 4. Connect to the Server

To connect to your master server, follow the appropriate [Installation](Installation) guide.