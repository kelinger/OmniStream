# OmniStream

OmniStream is a collection of Docker containers and utilities/commands for building a personal streaming server with your own media residing on cloud providers' data storage platform.  You can pick from an assortment of options and containers and have full control to tweak settings and processes without have any former knowledge of Docker and a minimal skillset in Linux.

## TL;DR
Download and install on a fresh Debian-like system with
`wget tinyurl.com/omniSetup -O /tmp/setup && chmod 700 /tmp/setup && /tmp/setup`

- Documentation:  https://omnistream.cloud
- Repository:   https://github.com/kelinger/OmniStream
- Discussions:  https://github.com/kelinger/OmniStream/discussions
- Report bugs:  https://github.com/kelinger/OmniStream/issues
- Having trouble?  See [Troubleshooting / FAQ](#troubleshooting--faq) below

---

## Currently supported containers (included in OmniStream setup)
### Core components
* Oauth - For many containers, you can bypass their built in authentication and instead utilize an oauth provider, such as Google, for a single-sign-on experience.
* Watchtower - oversee your containers and install updates as they become available
* AutoHeal - restart failed containers
* Traefik - a front end reverse proxy that registers your containers with Let's Encrypt for free SSL certificates.  Supports integration with CloudFlare for wildcard domains as well as individual certificates for each site.  Also allows reverse proxy to sites not part of the OmniStream project.
### Streamers
* Plex - Plex Media Server with or without hardware transcoding
* Emby - Emby Server with or without hardware transcoding
* Jellyfin - Jellyfin Server with or without hardware transcoding
* Tautulli - Plex reporting and tracking
* Embystat - Emby reporting and tracking
### Usenet
* NZBget - Usenet downloader
* SABnzbd - Usenet downloader
* Hydra - Usenet indexer and search engine
### BitTorrent Engines
* Deluge
* Transmission
### Cataloging Tools
* Radarr - Movie cataloging and downloading
* Sonarr - TV Show cataloging and downloading
* Lidarr - Music library management
* Medusa
* Organizr
* Jackett
* Bazarr
* Ombi
* Monitorr
* Prowlarr - Search centralization and management for other ---arr containers
### Utilities and extras
* Portainer - Full stack Docker management
* NetData - server and container statistics and monitoring
* NextCloud - Suite of cloud apps similar to Google, Microsoft, Dropbox, and other offerings
* OVPN - OpenVPN server
* Speed - Test the speed to and from your server to your client (true speed test between your endpoints)
* Apache - Host your own web projects
* Portainer Agent - Manage multiple servers with Portainer by adding this to remote servers
* WatchState - Sync watch status between Plex, Emby, and Jellyfin
* OnlyOffice - Web-based Office apps that can be integrated into NextCloud (create/edit online)
### Databases
* MySQL
* MariaDB
* Postgre
* MS SQL Server
* Redis + Redis Commander

In almost all cases, each container is not dependent on any others meaning you can pick and choose which of the above (other than core) you would or would not like to use.  Obviously, running something like Tautulli without Plex may be useless but you can still choose to do this (say to configure Tautulli to monitor a Plex installation elsewhere).

## Additional features
* Menu-driven setup:  Get up and running in no time!
* Easy updates:  keep OmniStream and containers on the most recent build automatically.
* Personal container management:  add your own Docker containers to be managed by the OmniStream stack
* Command-line and menu-based functions for simplified management
* CloudFlare integration (optional):  Automatically add and/or remove DNS entries for containers upon startup and shutdown respectively.  Includes setting caching options.  Also enables wildcard certificates (one certificate per domain versus one per container) when using CloudFlare.
* System backup for easy restore:  Includes differential backups for large containers (eg. Plex) to minimize storage and API transfer limitations.
* Plug-in scripting:  add your own functionality to critical scripts

...

## Troubleshooting / FAQ

Most problems come from a handful of setup issues. Please check these before opening an issue.

### Everything shows 404, or containers are stuck at "created"
This almost always means OmniMount is unhealthy, and every other container waits for it. Check it with `omni status`, then `omni logs omnimount` (press Ctrl+C to stop following the log). The usual causes:

- **No `Media` folder at the root of your rclone remote.** It has to sit at the top level and be spelled exactly `Media`, since case matters.
- **RCLONESERVICE or RCLONEMOUNT is blank.** Set both with `omni edit`. If `~/.config` ended up owned by root, fix it with `sudo chown -R $USER:$USER ~/.config ~/OmniStream/configs`. Never run `omni` with sudo.
- **The host has fuse2 instead of fuse3.** Run `sudo apt remove fuse; sudo apt install -y fuse3`, then `omni down` and `omni up`.
- **Your rclone remote points at a path OmniMount can't see.** rclone runs inside the OmniMount container, which only sees `/config`, `/logs` and `/mnt`. Put local disks under `~/OmniStream/mnt`, and put service account files in `~/OmniStream/configs/omnimount/` and refer to them as `/config/yourfile.json` in rclone.conf.

### New files on Dropbox, pCloud or SMB don't show up
These remotes don't tell rclone about changes the way Google Drive does. Add this line to `~/OmniStream/configs/omnimount/vfs.conf` (create the file if it isn't there), then run `omni down` and `omni up`:
```
DIRCACHE=10s
```

### Plex says "not secure" or remote access is unavailable
That's expected behind Traefik. In Plex, set remote access to port 443, set the custom server access URL to `https://plex.yourdomain`, and set secure connections to Preferred. If setup asks you to claim the server, get the claim token right before you paste it in, because it expires after 4 minutes.

### I edited a container's YAML and now updates fail, or my change disappeared
Don't edit the stock files in `components/`. Copy the file to a new name in the 8xx range (for example `801-plex.yaml`), make your changes there, then disable the stock one with `o-` and enable your copy with `o+`. Custom containers don't need published ports, because Traefik routes to them.

### How do I switch between Google sign-in and a password?
Run `cred`. It switches every container between OAuth (Google sign-in) and basic auth (username and password).

### The disk keeps filling up
`omni update` and `omni rebuild` clear out old images as part of their run. `omni clean` stops everything and clears them too (run `omni up` afterwards). Plex transcodes go to `/tmp` on the host, and the size of the rclone cache is set by `VFSMAX` in `~/OmniStream/configs/omnimount/vfs.conf`.

### CloudFlare
Set SSL/TLS mode to Full (strict). To change your domain: `omni down`, change MYDOMAIN with `omni edit`, delete `acme.json` under `~/OmniStream/configs/traefik/`, then `omni up`.

### Which OS should I use?
Debian 12. Ubuntu and Debian 13 aren't supported by the current version (on Debian 13, setup stops because `software-properties-common` no longer exists). The `fatal: not in a git directory` line during setup is harmless.

### Still stuck?
Open an issue using the template, and include the output of `omni status` and `omni logs omnimount`.

## Acknowledgements (to be expanded and detailed)
* perPLEXed
* Rclone
* Animosity
* Original app and container developers
