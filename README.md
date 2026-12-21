KunoiSayami's Arch Linux Community Repository
====

### Usage

#### Add repositories

Add the main repository to `/etc/pacman.conf`. Include the second section
to install or keep receiving updates for Google Chrome, RSCode and VS Code.

```
[kunoisayami]
Server = https://MASKED/$arch

[kunoisayami-large]
Server = https://MASKED/large/$arch
```

Mirrors that only need the main repository can skip the `large/` directory.

#### Import PGP Keys:

```bash
curl -fL https://keys.openpgp.org/vks/v1/by-fingerprint/4A0F0C8BC709ACA4341767FB243975C8DB9656B9 | sudo pacman-key --add -
sudo pacman-key --finger 4A0F0C8BC709ACA4341767FB243975C8DB9656B9
sudo pacman-key --lsign-key 4A0F0C8BC709ACA4341767FB243975C8DB9656B9
```

### For developers:

#### Publishing from Docker

[large-packages.txt](large-packages.txt) lists the exact binary package names
for `kunoisayami-large`. All other packages stay in `kunoisayami`. A list-only
change is applied on the next successful local run, even with no new packages.

Use [the local Docker launcher](https://github.com/KunoiSayami/repo-scripts/blob/master/docker/run-local.sh)
on a host that also serves the mirror. The builder signs packages and indexes
inside Docker. The host publishes with rsync. The local workflow bypasses PHP
and the systemd copy service. Keep the combined package archive outside the
public mirror for incremental builds and reclassification.

Builders without `LOCAL_REPO_DIR` retain the HTTP upload workflow. With
`REMOTE_DATABASE=https://MASKED/<arch>/kunoisayami.db`, the bootstrap checks
`/build/<arch>/kunoisayami.db` first and falls back to the original URL on
HTTP 404. Use only one publisher per mirror.

RSCode uses [upstream pacman builds](https://github.com/rokartur/rscode/releases)
for x86_64 and aarch64. The scheduled workflow updates both pinned digests.

GitLab CI script is currently not under maintenance.

Dockerfile has been moved to utils directory.

You need to open a pull request for every add package request.

## License

_Except file under `repo` folder, this folder use [UNLICENSE](repo/UNLICENSE)_

[![](https://www.gnu.org/graphics/agplv3-155x51.png)](https://www.gnu.org/licenses/agpl-3.0.txt)

Copyright (C) 2021-2026 KunoiSayami && CoelacanthusHex

This program is free software: you can redistribute it and/or modify it under the terms of the GNU Affero General Public License as published by the Free Software Foundation, either version 3 of the License, or any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License along with this program. If not, see <https://www.gnu.org/licenses/>.
