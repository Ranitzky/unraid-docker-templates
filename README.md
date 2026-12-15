# Unraid Templates
- [lan-orangutan](#lan-orangutan)
- [orbia](#orbia)
- [reclaim](#reclaim)

----
# lan-orangutan
<img src="https://github.com/291-Group/LAN-Orangutan/blob/main/internal/web/static/orangutan.svg?raw=1" alt="lan-orangutan" width="128">

Network inventory and device discovery dashboard for your LAN.

**Application Name:** LAN Orangutan

**Application Site:** https://github.com/291-Group/LAN-Orangutan

**Docker Registry:** https://github.com/291-Group/LAN-Orangutan/pkgs/container/lan-orangutan

**GitHub:** https://github.com/291-Group/LAN-Orangutan

----
# orbia
<img src="https://github.com/Ranitzky/orbia/blob/main/internal/web/static/favicon.svg?raw=1" alt="orbia" width="128">

A blazing-fast launcher that opens your favorite links in three keystrokes.

**Application Name:** Orbia

**Application Site:** https://github.com/Ranitzky/orbia

**Docker Registry:** https://github.com/Ranitzky/orbia/pkgs/container/orbia

**GitHub:** https://github.com/Ranitzky/orbia

----
# reclaim
<img src="https://raw.githubusercontent.com/Ranitzky/reclaim/main/web/public/icon-192.png" alt="reclaim" width="128">

Self-hosted return tracker for one person. Create a return for each dropped-off parcel, keep the receipt, and follow the refund until it arrives.

The template runs as `99:100`, matching Reclaim's Unraid Compose defaults. Prepare a writable appdata directory for a fresh installation. If an existing Reclaim container still uses the image default (`10001:10001`) with appdata owned by `99:100`, edit the container and set `--user=99:100` in **Advanced View → Extra Parameters**. For appdata owned by other IDs, set `--user=UID:GID` to match that ownership. [Reclaim's Unraid setup guide](https://github.com/Ranitzky/reclaim#unraid)

**Application Name:** Reclaim

**Application Site:** https://github.com/Ranitzky/reclaim

**Docker Registry:** https://github.com/Ranitzky/reclaim/pkgs/container/reclaim

**GitHub:** https://github.com/Ranitzky/reclaim

----
