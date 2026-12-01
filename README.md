# Asterisk Lab with Docker Compose

Basic **Asterisk (PJSIP)** environment deployed with Docker Compose for local voice and video call testing.

## Prerequisites

* **Docker** and **Docker Compose** installed.
* Required ports allowed in the local firewall (if enabled):
  * `5060/udp` (SIP signaling)
  * `10000-10100/udp` (RTP media for audio and video)

## Project Structure

```text
.
├── compose.yml
└── config/
    ├── extensions.conf
    ├── pjsip.conf
    └── rtp.conf
```

## Project Initialization

### 1. Start the container

Run the Asterisk service in detached mode:

```bash
docker compose up -d --build
```

### 2. Check container status and logs

Verify that the container is running and inspect the startup logs:

```bash
docker ps
```

```bash
docker logs -f asterisk
```

## Useful Management Commands

### Access the Asterisk CLI

```bash
docker exec -it asterisk bash
```

```bash
asterisk -rvvv
```

### List registered endpoints

```bash
pjsip show endpoints
```

### Reload configurations without restarting the container

```bash
pjsip reload
```

```bash
dialplan reload
```

### Stop or restart the environment

```bash
# Stop and remove the container
docker compose down

# Restart the service
docker compose up -d --build
```