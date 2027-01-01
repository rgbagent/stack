# stack

RGB agent stack.

Designed for self-hosting on a home server.

**Powered by:**
- [OpenCode](https://github.com/anomalyco/opencode)
- [OmniRoute](https://github.com/cheaper-inference/OmniRoute)

## Contents

- [Requirements](#requirements)
- [Install](#install)
- [Setup](#setup)
- [Run](#run)
- [Stop](#stop)
- [Update](#update)
- [Monitor](#monitor)
- [Troubleshooting](#troubleshooting)

## Requirements

- `podman`		(tested on: `4.3.1`)
- `podman-compose`	(tested on: `1.0.3`)

Intended to be run in the rootless mode.

## Install

1. Prepare and create directory for the repository.

```sh
sudo mkdir -p /opt/containers/stack
sudo chown "$USER":"$USER" /opt/containers/stack
```

2. Clone the repository.

```sh
git clone https://github.com/rgbagent/stack.git /opt/containers/stack
```

## Setup

1. Create data directories for **OpenCode**.

```sh
mkdir -p /opt/containers/stack/data/opencode/{config,share,state,projects}
```

2. Create data directory for **OmniRoute**.

```sh
mkdir -p /opt/containers/stack/data/omniroute
```

Since **OmniRoute** runs as the **non-root** bun user (**UID** `1000`). 

Set the data directory ownership before the first launch:

```sh
podman unshare chown -R 1000:1000 /opt/containers/stack/data/omniroute
```

3. Set **OpenCode** environment variables in the `.env` file before running compose.

```/opt/containers/stack/.env
OPENCODE_VERSION=2.7.0
OPENCODE_PASSWORD=super-secret
```

## Run

The services exposed at:
- **OpenCode** server: `http://0.0.0.0:4096`
- **OmniRoute** web interface (`OMNIROUTE_HEADLESS=0`): `http://0.0.0.0:20128`

By default **OmniRoute** runs in the headless mode.

To override it and access the web interface, use `OMNIROUTE_HEADLESS=0`.

### First launch

On the first launch, provide the intial **OmniRoute** password and disable the headless mode (to configure it in the web interface):

```sh
INITIAL_PASSWORD='your-password' OMNIROUTE_HEADLESS=0 podman-compose -f /opt/containers/stack/compose.yml -p stack up -d
```

### Regular run

After [the first launch](#first-launch) start compose as usual:

```sh
podman-compose -f /opt/containers/stack/compose.yml -p stack up -d
```

## Stop

To stop the stack (remove containers and network):

```sh
podman-compose -f /opt/containers/stack/compose.yml -p stack down
```

## Update

```sh
podman-compose -f /opt/containers/stack/compose.yml -p stack pull
```

Make sure to update `OPENCODE_VERSION` in `.env` file.
Or provide `OPENCODE_VERSION` along with the command.

Update can be performed while the compose is running.
Requires relaunch to apply new image versions.

## Monitor

Live logs:

```sh
podman logs -f opencode
podman logs -f omniroute
```

Check resource usage:

```sh
podman stats opencode omniroute
```

Check container status:

```sh
podman ps -a --filter name=opencode
podman ps -a --filter name=omniroute
```

## Troubleshooting

### Firewall

If you cannot access the web interfaces or the server, check whether your firewall allows the exposed ports.

For example, with `ufw` firewall:

```sh
sudo ufw allow 4096/tcp
sudo ufw allow 20128/tcp
sudo ufw allow 20132/tcp
```

- `4096` — **OpenCode** Web interface.
- `20128` — **OmniRoute** Dashboard.
- `20132` — **OmniRoute** WebSocket connection.

### Bind

1. Generate **OmniRoute** API key in the web interface at: `http://localhost:20128/dashboard/api-manager`

2. Add it to `/opt/containers/stack/.env` file as `OMNIROUTE_API_KEY`

3. Add **OmniRoute** as a provider to **OpenCode** config file:

```/opt/containers/stack/data/opencode/config.json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "omniroute/auto",
  "providers": {
    "omniroute": {
      "name": "OmniRoute",
      "package": "@opencode/ai/providers/openai-compati>
      "settings": {
        "baseURL": "http://omniroute:20129/v1",
        "apiKey": "{env:OMNIROUTE_API_KEY}"
      },
      "discovery": {
        "format": "openai"
      }
    }
  }
}
```

It should auto discover all available **OmniRoute** models within **10 minutes** (auto refresh interval).
