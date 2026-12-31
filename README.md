# stack

RGB agent stack.

Intended for local home server deployment.

Services are exposed on all host network interfaces, not just localhost. 

## Requirements

- Podman 4.3.1
- podman-compose 1.0.3

## Deployment

The stack runs on a host with rootless `podman` and `podman-compose` installed.

1. Create directory for the repository.

```sh
sudo mkdir -p /opt/containers/stack
sudo chown "$USER":"$USER" /opt/containers/stack
```

2. Clone the repository.

```sh
git clone https://github.com/rgbagent/stack.git /opt/containers/stack
```

3. Create the environment file

Create a local `.env` file in the repository root:

```sh
nano /opt/containers/stack/.env
```

with the content:

```
OPENCODE_VERSION=2.7.0
OPENCODE_PASSWORD=your-strong-password
```

set permissions

```sh
chmod 600 /opt/containers/stack/.env
```

**NOTE** Replace "your-strong-password" with a strong password.

4. Create datta folder.

Create `data` folder (and subfolders) for the **OpenCode** agent.

```sh
mkdir -p data/opencode/{config,share,state,projects}
```

It will be mounted inside the container.

5. Start the stack

Run from any directory:

```sh
podman-compose -f /opt/containers/stack/compose.yml -p stack up -d
```

6. Stop the stack

To stop the stack compose, run:

```sh
podman-compose -f /opt/containers/stack/compose.yml -p stack down
```

This removes the containers and project network but preserves persistent application data.

7. Monitor OpenCode

Follow live logs:

```sh
podman logs -f opencode
```

Check resource usage:

```sh
podman stats opencode
```

Check container status:

```sh
podman ps -a --filter name=opencode
```

8. Update the images.

To upate and to pull new image versions, run:

```sh
podman-compose -f /opt/containers/stack/compose.yml -p stack pull
```

And restart the stack:

```sh
podman-compose -f /opt/containers/stack/compose.yml -p stack restart
```
