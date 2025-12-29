<!-- markdownlint-disable first-line-heading -->
<p align="center">
  <a href="https://hub.docker.com/r/mgldvd/slim-python3-uv" target="_blank"><img src="https://raw.githubusercontent.com/Mgldvd-Docker/slim-python3-uv/refs/heads/master/.github/assets/mgldvd-docker-banner.png" alt="Mgldvd-Docker" height="auto" /></a>
</p>

# slim Python3 + uv Docker Image

<p float="left">
  <img src="https://cdn.svgporn.com/logos/docker.svg" height="40" title="docker">
  <img src="https://www.svgrepo.com/show/304556/three-dots.svg" height="30" title="dots">
  <img src="https://cdn.svglogos.dev/logos/python.svg" height="40" title="python">
  <img src="https://www.svgrepo.com/show/304556/three-dots.svg" height="30" title="dots">
  <img src="https://svgl.app/library/uv.svg" height="40" title="uv">
</p>

**Docker + Python 3 + uv**

This repo builds the `mgldvd/slim-python3-uv` Docker image on top of `python:3-slim`, adding Bash tooling and uv.

- **GitHub**: https://github.com/Mgldvd-Docker/slim-python3-uv
- **Docker Hub**: https://hub.docker.com/r/mgldvd/slim-python3-uv

## 🧭 Overview

![demo](https://raw.githubusercontent.com/Mgldvd-Docker/slim-python3-uv/refs/heads/master/.github/assets/video.gif)

Single Dockerfile using slim and Python 3 with uv preinstalled, published by the GitHub Actions workflow on `deploy/hub`.

### 📦 Packages installed via `apk add`

- `bash`
- `sudo`
- `curl`
- `ca-certificates`
- `neovim`
- `coreutils`
- `git`
- `uv` - https://docs.astral.sh/uv/

### 🔧 Added tooling

- uv installed via the official installer and linked at `/usr/local/bin/uv`
- Non-root user `master` with passwordless sudo
- Bash profile with a custom prompt, `ll` helper, and `vim` alias to `nvim`
- Working directory `/app` owned by `master`

## 🏷️ Image Tags

| Tag | Description |
| --- | --- |
| `latest` | Most recent successful build on `deploy/hub` |

## ☁️ Docker Hub

### 🚀 Quick start

```sh
docker run --rm -it -v "$PWD:/app" mgldvd/slim-python3-uv bash
```

### 🧪 Python requests example

Inside the container:

```sh
uv init requests-demo

cd requests-demo

uv add requests
```

```sh
cat <<'PY' > main.py
import requests


def main() -> None:
  response = requests.get("https://httpbin.org/json", timeout=5)
  print(response.json()["slideshow"]["title"])


if __name__ == "__main__":
  main()
PY
```

```sh
uv run main.py
```

<br>
<br>

## 🏗️ Building Locally

Clone the project and build the image using the provided Dockerfile:

```sh
git clone https://github.com/Mgldvd-Docker/slim-python3-uv.git

cd slim-python3-uv
```

```sh
docker build -t mgldvd/slim-python3-uv:local .
```

Run the container to verify the build:

```sh
docker run --rm -it -v "$PWD:/app" mgldvd/slim-python3-uv:local bash
```

### 🏗️ Building Locally (python 3.11)

```sh
# build
docker build -t mgldvd/slim-python3.11-uv:local -f Dockerfile.python3-11 .
# run
docker run --rm -it -v "$PWD:/app" mgldvd/slim-python3.11-uv:local bash
```

<br>
<br>

### 🐳 Docker Compose

Use the bundled [compose.yml](https://raw.githubusercontent.com/Mgldvd-Docker/slim-python3-uv/refs/heads/master/compose.yml) to launch an interactive shell with your local `app/` directory mounted into the container:

```sh
mkdir app
```

```sh
wget https://raw.githubusercontent.com/Mgldvd-Docker/slim-python3-uv/refs/heads/master/compose.yml
```

or create file: `compose.yml`

```yml
services:
    app:
        image: mgldvd/slim-python3-uv
        command: bash
        volumes:
            - ./app:/app
        stdin_open: true
        tty: true
        restart: "no"
```

```sh
docker compose run --rm app
```

To keep the container running in the background instead, start it detached and exec into it when needed:

```sh
docker compose up -d
docker compose exec app bash
```

<br>
<br>

## 📤 Publishing Workflow

The GitHub Actions workflow at `.github/workflows/docker-publish.yml` automates image publication. It performs the following steps:

1. Checks out the repository.
2. Prepares Docker Buildx for multi-platform builds.
3. Authenticates against Docker Hub using repository secrets.
4. Generates OCI metadata, including links back to GitHub and Docker Hub.
5. Builds the image and pushes the multi-arch `latest` tag.

### 🔐 Required Secrets

Add the following secrets in the GitHub repository settings before running the workflow:

- `DOCKERHUB_USERNAME`: Docker Hub account name (for example `mgldvd`).
- `DOCKERHUB_TOKEN`: Docker Hub access token with permission to push the repository.

### ▶️ Triggering a Publish

Push commits to the `deploy/hub` branch or run the workflow manually from the GitHub Actions tab to build and publish a new image version.

## 🤝 Contributing

Issues and pull requests are welcome. Please open a discussion in the GitHub repository if you plan substantial changes so proposals can be coordinated with the publishing workflow.
