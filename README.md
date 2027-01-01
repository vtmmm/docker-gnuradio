# Docker containers for GNU Radio

Docker environments for developing and testing GNU Radio flowgraphs and Out-of-Tree (OOT) modules with GUI (GNU Radio Companion / Qt), audio, and optional USB SDR access.

| Directory | GNU Radio | Base OS | Status | Compose service |
| --- | --- | --- | --- | --- |
| `gnuradio-releases/` | **3.10** (PPA) | Ubuntu 24.04 LTS | Recommended | `gr-releases` |
| `gnuradio-releases-39/` | 3.9 (PPA) | Ubuntu 22.04 LTS | Compatibility | `gr-39` |
| `gnuradio-releases-38/` | 3.8 (PPA) | Ubuntu 20.04 | Legacy (OS EOL) | `gr-38` |
| `gnuradio-releases-37/` | 3.7 (PPA, Python 2.7) | Ubuntu 18.04 | Legacy (OS EOL) | `gr-37` |

![Screenshot of three GNU Radios](https://iie.fing.edu.uy/~flarroca/todos_gnuradio.png)

I originally prepared these Dockerfiles to migrate my OOT modules without disturbing the GNU Radio installation on my host PC. Packages commonly needed to compile OOT modules are preinstalled.

## Prerequisites

Install Docker Engine and Compose using [Docker's installation guide](https://docs.docker.com/get-docker/) (for Ubuntu, see the [Ubuntu instructions](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository)).

Clone this repository:

```bash
git clone https://github.com/vtmmm/docker-gnuradio.git
cd docker-gnuradio
```

## Quick start (Docker Compose)

Build and launch GNU Radio 3.10:

```bash
USER_UID=$(id -u) USER_GID=$(id -g) docker compose build gr-releases
docker compose run --rm gr-releases
```

For older versions, select the matching profile or service:

```bash
docker compose --profile gr39 run --rm --build gr-39
docker compose --profile gr38 run --rm --build gr-38
docker compose --profile gr37 run --rm --build gr-37
```

Passing `USER_UID`/`USER_GID` matches the container's `gnuradio` user to your host user so bind-mounted files keep the right ownership (it defaults to `1000:1000`).

## Manual `docker build` / `docker run`

If you prefer plain `docker` commands without Compose:

```bash
docker build \
  --build-arg USER_UID=$(id -u) \
  --build-arg USER_GID=$(id -g) \
  -t gnuradio-docker:3.10 \
  gnuradio-releases

docker run --rm -it \
  --net=host \
  --env="DISPLAY" \
  -v /tmp/.X11-unix:/tmp/.X11-unix:rw \
  -v "$HOME/.Xauthority:/home/gnuradio/.Xauthority:ro" \
  --device /dev/snd \
  --group-add=audio \
  -v persistent:/home/gnuradio/persistent \
  gnuradio-docker:3.10
```

Replace `gnuradio-releases`, `gnuradio-docker:3.10`, and `persistent` with the corresponding directory, tag, and volume name (`persistent-39`, `persistent-38`, `persistent-37`) for the other versions so each keeps its own persistent storage.

## Persisting OOT module installs

You are dropped into a shell as user `gnuradio` (with passwordless `sudo`). Only `/home/gnuradio/persistent` survives after the container exits.

Each image pre-configures `$OOT_PREFIX` (`/home/gnuradio/persistent/local`) in `CMAKE_PREFIX_PATH`, `PYTHONPATH`, `LD_LIBRARY_PATH`, `PKG_CONFIG_PATH`, `GRC_BLOCKS_PATH`, and `PATH`. To keep an OOT module installed across container restarts, clone it inside `~/persistent` and pass the prefix to CMake:

```bash
cd ~/persistent/gr-myoot
mkdir -p build && cd build
cmake -DCMAKE_INSTALL_PREFIX="$OOT_PREFIX" ..
make -j"$(nproc)"
make install
```

## GUI, audio, and USB SDR hardware

* **X11 / Wayland:** The commands above mount `/tmp/.X11-unix` and `$HOME/.Xauthority` into `/home/gnuradio/.Xauthority`. If X11 still rejects connections, run `xhost +local:docker` on the host before starting the container.
* **PulseAudio / PipeWire:** Raw ALSA (`--device /dev/snd`) can conflict with desktop audio servers. In [compose.yaml](compose.yaml), uncomment the `PULSE_SERVER` env var and pulse socket volume mount to route audio through PulseAudio/PipeWire-Pulse.
* **USB SDR devices (without `--privileged`):** Instead of disabling container isolation with `--privileged`, mount `/dev/bus/usb` and allow USB character device major `189`:

  ```bash
  docker run ... \
    -v /dev/bus/usb:/dev/bus/usb \
    --device-cgroup-rule='c 189:* rmw' \
    ...
  ```

  (Equivalent commented lines are included in [compose.yaml](compose.yaml), along with `/dev/dri` for GPU acceleration.)

## Troubleshooting

* **`sudo: setrlimit(RLIMIT_CORE): Operation not permitted`** — harmless inside unprivileged Docker containers; safe to ignore.
* **Missing/404 packages during rebuild after upstream updates** — rebuild without stale Docker layer cache using `docker build --no-cache` (or `docker compose build --no-cache`). There is no need to run `docker system prune -a`.

---

IIE Instituto de Ingeniería Eléctrica  
Facultad de Ingeniería  
Universidad de la República  
Montevideo, Uruguay  
http://iie.fing.edu.uy/investigacion/grupos/artes/
