## Configuration File

Standard configuration is handled via the `config/config.toml` file. This page will walk through the configuration options as of `v0.24.0`.

### Backend

These settings mainly relate to the how the backend itself functions, although there are some torrent-related settings in this section as well which may move in a future version.

```toml
[backend]
## name of a file in templates/ dir
default_template = "fakestash-v3"
## List of directories where torrents are placed
## Multiple directories can be specified in this format:
## torrent_directories = ["/torrents", "/downloads"]
torrent_directories = ["/torrents"]
## port that the backend listens on
port = 9932
## jinja template for title
## see README.md for available variables
title_template = "{% if studio %}[{{studio}}] {% endif %}{{ (performers|length == 0 and '' or performers|length == 1 and performers[0] or performers|length == 2 and performers[0] ~ ' & ' ~ performers[1] or performers[:-1]|join(', ') ~ ' & ' ~ performers[-1]) | safe }}{% if performers %} - {% endif %}{{title}} {% if date %}({{date}}) {% endif %}[{{resolution}}]"
# Date format for title release - https://strftime.org/ for reference
date_format = "%Y-%m-%d"
## Set to 'true' to enable anonymous uploading
anon = false
## Where to save media for torrents with more than one file:
# media_directory = "/torrents"
## How to move files to media_directory. Must be 'copy', 'hardlink', or 'symlink'
move_method = "copy"
## Log level [DEBUG | INFO | WARNING | ERROR | CRITICAL]
log_level = "INFO"
## Hide personal data such as announce URLs in logs
sanitize_logs = true

[templates]
fakestash-v3 = "Stash / Fake video player v3 (by warblcoffin)"
r18 = "R18 Ripoff (by warblcoffin)"
tushy = "Tushy video page lookalike (by dickon)"
```

Most of these settings are fairly self-explanatory.

`torrent_directories` tells the backend where to save generated `.torrent` files. This can be useful for torrent clients that auto-add torrents from a certain directory, or just to have a local copy to upload/add the torrent manually.

`media_directory` tells the backend where to put multi-file torrents, such as for scenes with included screens or gallery in the torrent, or (eventually, in a future release) megapack torrents.

### Images

This section provides image-related settings.

```toml
[images]
## Dimensions of generated contact sheets
contact_sheet_layout = "3x6"
## Number of screenshots to generate
num_screens = 10
## Upload a GIF preview of the scene
use_preview = false
## Use the preview GIF as the upload cover. Ignored if 'use_preview' is false
animated_cover = true
```

To clarify some poorly-named settings, `use_preview` tells the system whether or not it should upload an animated preview at all, either for use in the presentation or as the torrent cover image. `animated_cover` on the other hand tells the system to use the animated cover as the torrent cover image. Wtih the default settings, the cover image will not be the animated preview because `use_preview` is set to `false` and therefore will not be uploaded.

### Tags

There are a few config sections that describe how certain types of tags should be applied to uploaded torrents.

```toml
[metadata]
## various optional metadata attributes to include as tags
tag_codec = false
tag_date = true
tag_framerate = true
tag_resolution = true

[performers]
tag_ethnicity = false
tag_hair_color = false
tag_eye_color = false
```

These tags are all self-explanatory and simply tell the stash-empornium whether or not to add automatic tags related to various pieces of scene metadata or performer info.

```toml
[performers.cup_sizes]
# Map EMP tags to cup sizes. Add a '-' to match sizes less than or equal to the specified
# size, or a '+' to match sizes greater or equal. Add neither for exact matches only.
"tiny.tits" = "A-"
"small.tits" = "B-"
"big.tits" = "D+"
"huge.tits" = "DD+"
"a.cup" = "A"
```

In this section, you can define arbitrary tags with cup size patterns from scene performers. Cup sizes are parsed such that DD = E, DDD = F, etc, and either style can be used. In the example above, the `tiny.tits` tag would apply to any performers with A cup breasts or smaller, `small.tits` would apply for B cup or smaller (including A cup), `big.tits` would apply to D cup or larger (including DD), `huge.tits` would apply for DD and larger, and `a.cup` would apply for A cup only. In other words, all tiny tits are small, but not all small tits are tiny. These tags are fully customizable.

These will be applied for all performers, so if your scene had one performer with D cup breasts and another with A cups, you could have both the `tiny.tits` and `big.tits` tags added to your torrent.

### Stash

The first, and most important, of the sections relating to external services. This defines how to connect to your stash server.

```toml
[stash]
## url of your stash instance
url = "http://localhost:9999"
## only needed if you set up authentication for stash
#api_key = "123abc.xyz"
```

For the `url`, you need to make sure that it is accessible from your stash-empornium host. For example, using `localhost` or `127.0.0.1` will not work on Docker even if the containers are running on the same machine. A full Docker networking tutorial is beyond the scope of this wiki, but a common situation is both stash and stash-empornium running in containers on the same machine. If stash is using port 9999 internally but it is mapped to another port, say 8888 on the host, you need to know whether you are connecting to the container port or the host port. If using custom networks and container names as hosts, you are probably connecting directly between containers and will want to use the internal container port.

### Hamster

Now the default image host for all supported trackers, this section is de facto required. The only option currently is the `api_key` which can be generated after creating an account.

```toml
[hamster]
# This can be generated at https://hamster.is/settings/api
api_key = ""
```

### Torrent Clients

Stash-empornium currently supports 4 different torrent clients, although only one of each can be connected at a time. They have very similar configurations, although not all settings are supported or required for all clients.

```toml
[rtorrent]
# Hostname or IP address
host = "localhost"
# Port number
port = 8080
# Set to true for https
ssl = false
# API path, typically "XMLRPC" or "RPC2"
path = "RPC2"
# Username for XMLRPC if applicable (may be different from webui)
username = "user"
# Password for XMLRPC if applicable (may be different from webui)
password = "password"
# Optional label to add to torrents
label = "stash-empornium"

[rtorrent.pathmaps]
"/stash-empornium/path" = "/rtorrent/path"
```

Rtorrent and Transmission support all fields, as shown above. Deluge does not support a custom `path`, `label` or `username`. Qbittorrent supports all fields except for `path`.

### Redis

This section is entirely optional, but provides a cache of uploaded image URLs that can be reused which persists when the server is restarted. This speeds up uploads for torrents that have repeat performers or studios, or if regenerating a torrent again, as well as conserving space on the image host. The settings are very similar to the torrent clients.

```toml
[redis]
host = "localhost"
port = 6379
username = "stash-empornium"
password = "stash-empornium"
ssl = false
```