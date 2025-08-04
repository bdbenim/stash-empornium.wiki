## Docker

It is recommended to use Docker to run stash-empornium rather than directly running the Python files, as this minimizes issues with dependencies. The following commands can be used to download the image and run the container:

```bash
docker pull bdbenim/stash-empornium:latest
docker run \
--name stash-empornium \
-p 9932:9932 \
--mount type=bind,src=/path/to/config,target=/config \
--mount type=bind,src=/path/to/save/torrents,target=/torrents \
--mount type=bind,src=/media,target=/media \
bdbenim/stash-empornium:latest
```

This will download and run the latest version of stash-empornium using port 9932 and give it access to the paths described in the `--mount` options.

> [!NOTE]
> Make sure that the target for your `/media` mount matches what stash sees. You may have to change the target, not just
> the source, to achieve this.

You can configure additional mount points by copying the same syntax as above. This may be useful if your stash library
uses multiple directory locations. When in doubt, refer to the File Info tab of the scene in stash to get the file path
as stash sees it:

![Screenshot illustrating the file info tab of a scene in stash](https://github.com/bdbenim/stash-empornium/assets/97994155/2491dfee-fbbf-405f-96cc-0759a8bd0062)

## Docker Compose

The preferred method of installation for stash-empornium is using Docker Compose. This enables bundling Redis with stash-empornium, which is an optional but useful feature.

To get started, create a file called `compose.yaml` with the following contents:

```yaml
services:
  stash-empornium:
    image: "bdbenim/stash-empornium:latest"
    ports:
      - "9932:9932"
    volumes:
      - /path/to/config:/config
      - /path/to/save/torrents:/torrents
      - /media:/media
  redis:
    image: "redis:alpine"
```

Then, to start the application, simply run

```bash
docker compose up
```

This will pull the latest images of stash-empornium and redis and run them with the settings defined in `compose.yaml`, namely the port and path mappings. These must be configured in the same way as described above to suit your setup.

## Without Using Docker

The backend can also be run directly by installing its dependencies and running the python script.

### Backend Dependencies

- Python3
  - flask
    - bootstrap-Flask
    - Flask-WTF
    - Flask-SQLAlchemy
    - Flask-Migrate
  - requests
  - vcsi
  - configupdater
  - cairosvg
  - pyimgbox
  - Pillow
  - tomlkit
  - waitress (optional)
  - redis (optional)
- ffmpeg
- mktorrent **or** [mkbrr](https://github.com/autobrr/mkbrr)
- mediainfo (optional)

As you can see, there is a relatively long list of dependencies, which is why using Docker is recommended. If installing directly on your machine, it may be wise to use a [virtual environment](https://docs.python.org/3/library/venv.html) to prevent conflicts with existing python modules on your system.

Run the following commands to install the backend and dependencies (may vary slightly by OS):

```bash
git clone https://github.com/bdbenim/stash-empornium.git
cd stash-empornium
pip install -r requirements.txt
sudo apt-get install -y ffmpeg mktorrent mediainfo
```

## Windows

Currently, Windows is not well supported by stash-empornium. This will hopefully change in the future, but for now, it is recommended to use Linux. If you are not able to run this app on a Linux machine, then your best chance of success will be to use the [Windows Subsystem for Linux](https://learn.microsoft.com/en-us/windows/wsl/install).

If you would like to see this working on Windows, consider [contributing](https://github.com/bdbenim/stash-empornium/blob/main/CONTRIBUTING.md) to the repository.
