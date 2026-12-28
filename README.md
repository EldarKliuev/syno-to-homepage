# syno-to-homepage

Small FastAPI service that reads data from a Synology NAS and exposes it as simple JSON, so a [Homepage](https://gethomepage.dev) dashboard can show how many virtual machines are running and how much CPU and RAM they are assigned.

## Quick start

```bash
cp .env.example .env   # set the NAS address, user and password
docker compose up -d --build
```

The API listens on port 22727. Interactive docs: http://localhost:22727/docs

## Homepage widget

Add this to `services.yaml`, replacing `HOST` with the address of the machine running the service:

```yaml
- Synology:
    - Virtual machines:
        widget:
          type: customapi
          url: http://HOST:22727/api/v1/virtualization/homepage
          mappings:
            - field: data.runningcount
              label: Running
            - field: data.runningcpu
              label: vCPU
            - field: data.runningram
              label: RAM
```

The endpoint returns totals for running machines only. RAM is passed through in the unit the Synology API reports:

```json
{"data": {"runningram": 12288, "runningcpu": 6, "runningcount": 3}}
```

## API

All paths start with `/api/v1`.

| Method | Path | Description |
|---|---|---|
| GET | `/virtualization/homepage` | Totals for running VMs |
| GET | `/virtualization/guests` | All VMs |
| GET | `/filestation/info` | File Station information |
| GET | `/filestation/shares` | Shared folders |
| GET | `/filestation/list` | Files in a folder |
| GET | `/filestation/search` | File search |
| POST | `/filestation/login`, `/filestation/logout` | Session check and logout |

`GET /health` is used by the Docker health check.

## Configuration

| Variable | Default | Description |
|---|---|---|
| `SYNOLOGY_URL` | required | NAS address, for example `https://192.168.1.100:5001` |
| `SYNOLOGY_USER` | required | NAS user |
| `SYNOLOGY_PASSWORD` | required | NAS password |
| `SYNOLOGY_VERIFY_SSL` | `false` | Verify the NAS certificate |

## Security

The service has no authentication of its own: anyone who can reach port 22727 can list files and VMs with the configured account. Keep it on a trusted network and use a NAS user with the minimum rights it needs.

## Stack

Python 3.13, FastAPI, httpx, pydantic-settings, Docker.
