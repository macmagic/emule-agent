# `emule` agent for Claude Code

A Claude Code subagent that searches and downloads files on an aMule instance through its **amuleapi** web UI / REST API (`/api/v1`), plus `amule-cli`, the command-line client the agent uses.

> [!IMPORTANT]
> **This works with [aMule](https://www.amule.org/), not with the original eMule.**
> It relies on the **amuleapi** REST API (`/api/v1`) served by recent aMule builds (tested with the [ngosang/docker-amule](https://github.com/ngosang/docker-amule) image, aMule 3.2.0).
> The original eMule for Windows (and its mods) has a different web interface with no such API; it has **not been tested** and is **not expected to work**.
> Both programs use the same ed2k and Kad networks, so with aMule you search and download the same files.

## Contents

```
emule-agent/
├── README.md
├── LICENSE                    # MIT
├── .env.example               # configuration template
├── bin/amule-cli              # Python 3 client (standard library only)
├── bin/amule-cli-docker       # the same client, run in a container (no Python on the host)
└── .claude/agents/emule.md    # subagent definition
```

## Requirements

- **Python 3.9 or later**: `amule-cli` is a Python script. If you cannot or do not want to install it, **Docker** is enough (see [No Python: the client in Docker](#no-python-the-client-in-docker)).
- [Claude Code](https://claude.com/claude-code).
- **aMule** (not the original eMule, see above) with the **amuleapi** web UI / API reachable over HTTP, and its web password. **Recommended: the [ngosang/docker-amule](https://github.com/ngosang/docker-amule) Docker image** (`ngosang/amule`, web UI on port 4711), which is what this project is built and tested against.

### Python

Check the installed version:

```bash
python3 --version   # must be 3.9 or later
```

If it is missing or older, install it:

| System | Command |
|---|---|
| Debian / Ubuntu | `sudo apt install python3` |
| Fedora | `sudo dnf install python3` |
| Arch | `sudo pacman -S python` |
| macOS (Homebrew) | `brew install python` |
| Windows | Download it from [python.org](https://www.python.org/downloads/) or use WSL |

The client only uses the Python standard library, so **no `pip install` or virtual environment is needed**. It runs with the system `python3` thanks to the script's first line (`#!/usr/bin/env python3`).

## Getting started

### 1. Clone and install the client

```bash
git clone https://github.com/macmagic/emule-agent.git
cd emule-agent
mkdir -p ~/.local/bin
ln -s "$PWD/bin/amule-cli" ~/.local/bin/amule-cli
```

If you are going to run the client in Docker, link `bin/amule-cli-docker` instead (see [No Python: the client in Docker](#no-python-the-client-in-docker)); the remaining steps are the same.

With the symlink, a `git pull` updates the client, and the client finds the repo's `.env`. Check that `~/.local/bin` is in your `PATH` (`echo $PATH`). If it is not, add this to `~/.bashrc`:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

### 2. Configure `.env`

```bash
cp .env.example .env
chmod 600 .env
```

Edit `.env` with your aMule URL and its web password. What to put in `AMULE_URL` depends on where aMule and the client run: see [Scenarios](#scenarios).

```dotenv
AMULE_URL=http://192.168.1.10:4711
AMULE_PASSWORD=your_password
```

`.env` is listed in `.gitignore`: it is never committed.

The client looks for its configuration in this order (the first one that defines a value wins):

1. Environment variables `AMULE_URL` and `AMULE_PASSWORD`.
2. `.env` at the repo root (when `amule-cli` is a symlink to `bin/amule-cli` or is run from the repo).
3. `~/.config/amule-cli/.env` (useful if you copy the script instead of linking it).

If `AMULE_URL` is not set, `http://localhost:4711` is used.

### 3. Test the client

```bash
amule-cli status                         # ed2k/Kad connection, speeds, free space
amule-cli search "ubuntu 24.04" --file-type disc_image --wait 15 --limit 5
amule-cli forget <search_id>             # delete the test search
```

If `status` returns JSON with `"ec_connected": true`, everything works.

### 4. Install the agent

For all your projects:

```bash
mkdir -p ~/.claude/agents
cp .claude/agents/emule.md ~/.claude/agents/
```

Or for a single project: copy the `.claude/agents/` folder into that project.

Start a new Claude Code session (agents are loaded at startup) and check with `/agents` that `emule` is listed.

### 5. Use it

Just ask Claude:

- "Search eMule for the movie X"
- "Download episode 1x09 of the show Y"
- "How are the eMule downloads going?"
- "Add this link: ed2k://|file|...|/"

## Scenarios

`AMULE_URL` is always the aMule web URL **as seen from where the client runs**. `AMULE_PASSWORD` is that web UI's password (in the `ngosang/amule` Docker image, the `WEBUI_PWD` variable).

### Where aMule runs

| aMule runs on… | `AMULE_URL` | Notes |
|---|---|---|
| The same machine, installed natively (amuled + amuleapi) | `http://localhost:4711` | This is the default: you can leave it out. |
| The same machine, in Docker | `http://localhost:4711` | The container must publish the port (`-p 4711:4711`). |
| Another machine on your network (NAS, server) | `http://NAS_IP:4711` | Port 4711 published and open in its firewall. |
| Behind a reverse proxy on a subpath | `https://example.com/amule` | The client appends `/api/v1` itself. Use HTTPS if it leaves your network. |

The recommended way to run aMule is the [ngosang/docker-amule](https://github.com/ngosang/docker-amule) image; see its README for every option. Minimal `docker-compose.yml` example with the web UI enabled:

```yaml
services:
  amule:
    image: ngosang/amule
    container_name: amule
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/Madrid
      - GUI_PWD=remote_gui_password
      - WEBUI_PWD=web_password          # = AMULE_PASSWORD
    ports:
      - "4711:4711"       # web UI / API (used by amule-cli)
      - "4712:4712"       # remote connection (aMuleGUI)
      - "4662:4662"       # ed2k TCP
      - "4665:4665/udp"   # ed2k global searches
      - "4672:4672/udp"   # ed2k UDP / Kad
    volumes:
      - ./config:/home/amule/.aMule
      - ./incoming:/incoming
      - ./temp:/temp
    restart: unless-stopped
```

### Where the client (and Claude Code) runs

| Claude Code runs on… | Client | `AMULE_URL` |
|---|---|---|
| Your machine, with Python 3.9+ | `bin/amule-cli` | As in the table above. |
| Your machine, without Python but with Docker | `bin/amule-cli-docker` | As in the table above (it uses the host network, so `localhost` is your machine). |
| A container (devcontainer, Docker), with aMule on the host | `bin/amule-cli` inside the container | `http://host.docker.internal:4711`. On Linux, start the container with `--add-host=host.docker.internal:host-gateway`. |
| A container on the same Docker network as aMule | `bin/amule-cli` inside the container | `http://amule:4711` (the service name). |
| Anywhere, with aMule on another machine | Whichever applies | `http://NAS_IP:4711` |

Inside a container, instead of `.env` you can pass the configuration as environment variables (`-e AMULE_URL=… -e AMULE_PASSWORD=…` or `env_file:` in compose), which take precedence.

### No Python: the client in Docker

`bin/amule-cli-docker` runs the same `amule-cli` in a `python:3-alpine` container, with the same arguments. It only needs Docker.

```bash
ln -s "$PWD/bin/amule-cli-docker" ~/.local/bin/amule-cli   # instead of linking bin/amule-cli
amule-cli status
```

- It mounts the repo read-only (so it finds `.env`) and `~/.config/amule-cli` to keep the session cookie.
- It uses `--network host`: `localhost` inside the container is your machine. On Docker Desktop (macOS/Windows) host networking behaves differently; if `localhost` does not answer, use `http://host.docker.internal:4711`.
- It runs as your user, not as root, so the files it creates stay yours.
- `AMULE_CLI_IMAGE` lets you use another Python image (for example `python:3.12-slim`).
- The first run pulls the image (about 50 MB), and each call is a bit slower than the native client.

## Agent rules

- **It only downloads what you explicitly ask for.** When in doubt (several versions, languages or qualities), it shows you the options.
- **Castilian Spanish audio first**: it discards `Latino`, `VOSE` and similar; if there is no viable Castilian release, it does not download and asks you.
- **Quality**: 4K Dolby Vision > 4K HDR > 4K > 1080p HDR/DV > 1080p > 720p; within the same tier, REMUX/BluRay > WEB-DL > WEBRip. Never CAM/TS.
- **Sources**: a candidate is viable with 3 or more complete sources. It picks the best quality that has a viable candidate and offers the higher tier as an alternative if it only has 1–2 sources.
- It deletes the searches it starts when it is done.

You can adjust all of this by editing `emule.md` (for example, to prefer another audio language).

## `amule-cli` reference

| Command | What it does |
|---|---|
| `status` | Connection status, speeds and free space |
| `search "text" [options]` | Searches and lists results. Options: `--type global\|local\|kad\|all`, `--file-type video\|audio\|picture\|text\|program\|archive\|disc_image`, `--ext mkv`, `--min-size 700M`, `--max-size 10G`, `--min-sources N`, `--wait S`, `--limit N`, `--sort sources\|size\|name`, `--json` |
| `results ID` | Reads a search's results again |
| `more ID` / `stop ID` / `forget ID` | Extend, stop or delete a search |
| `searches` | Lists open searches |
| `download HASH [...]` | Queues search results (optional `--category N`) |
| `link "ed2k://..."` | Adds ed2k or magnet links |
| `downloads [--all] [--json]` | Download queue (`--all` includes completed ones) |
| `pause HASH` / `resume HASH` | Pause or resume a download |
| `raw METHOD path [json]` | Direct API call |

The session is stored in `~/.config/amule-cli/cookie`, and the client logs in again only when it expires.

## Warnings

- amuleapi **bans the IP for 5 minutes** after 30 401 responses within one minute. If the password is wrong, fix it before trying again.
- The API travels over unencrypted HTTP: use it only inside your local network (or behind an HTTPS reverse proxy).

## Uninstall

```bash
rm ~/.local/bin/amule-cli ~/.claude/agents/emule.md
rm -r ~/.config/amule-cli          # session cookie (and .env, if you put it there)
docker image rm python:3-alpine    # only if you used amule-cli-docker
```

## Acknowledgements

- [**ngosang/docker-amule**](https://github.com/ngosang/docker-amule) by [@ngosang](https://github.com/ngosang): the aMule Docker image this project is built and tested against, which serves the amuleapi web UI / REST API that `amule-cli` talks to. Thanks!
- [**aMule**](https://github.com/amule-org/amule) and its contributors, for the client itself.

## License

[MIT](LICENSE)
