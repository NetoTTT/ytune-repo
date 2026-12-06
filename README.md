# ytune-repo

Signed APT and pacman repositories for [YTune](https://github.com/NetoTTT/YTune), served by GitHub Pages at
<https://netottt.github.io/ytune-repo/>.

| Package | Debian/Ubuntu | Arch | Source release |
|---|---|---|---|
| Terminal client | `ytune-tui` | `ytune-tui-bin` | `tui-v*` |
| Desktop app | `y-tune` | `ytune-bin` | `lite-v*` |

Signing key: [`key.gpg`](https://netottt.github.io/ytune-repo/key.gpg)
`YTune repository signing key <netottt@users.noreply.github.com>`
Fingerprint: `1886B311C402E2B245AEEE0483A993B882C5DFB2`

## Debian / Ubuntu / Mint (amd64)

```sh
curl -fsSL https://netottt.github.io/ytune-repo/key.gpg | sudo gpg --dearmor -o /usr/share/keyrings/ytune.gpg
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/ytune.gpg] https://netottt.github.io/ytune-repo/apt stable main" | sudo tee /etc/apt/sources.list.d/ytune.list
sudo apt update
sudo apt install ytune-tui y-tune
```

## Arch Linux (x86_64)

```sh
curl -fsSL https://netottt.github.io/ytune-repo/key.gpg -o /tmp/ytune.gpg
sudo pacman-key --add /tmp/ytune.gpg
sudo pacman-key --lsign-key 1886B311C402E2B245AEEE0483A993B882C5DFB2
```

Append to `/etc/pacman.conf`:

```ini
[ytune]
SigLevel = Required
Server = https://netottt.github.io/ytune-repo/arch/$arch
```

```sh
sudo pacman -Syu ytune-tui-bin ytune-bin
```

## How it works

[`.github/workflows/publish.yml`](.github/workflows/publish.yml) runs every 6 hours, on `workflow_dispatch` and on
`repository_dispatch`. It looks up the newest `tui-v*` and `lite-v*` releases of NetoTTT/YTune and, when they differ
from the deployed `versions.json` (or the run was triggered manually), it:

- APT: downloads both `.deb` files into `apt/pool/main`, runs `apt-ftparchive`, and signs `Release` (`InRelease` + `Release.gpg`).
- pacman: in an `archlinux:latest` container, bumps `pkgver`/`sha256sums` in [`arch/pkgbuilds`](arch/pkgbuilds),
  builds both packages with `makepkg` as a non-root user, signs each package and the database (`repo-add --sign`),
  and commits the updated PKGBUILDs back to this repository.
- deploys `apt/`, `arch/x86_64/`, `key.gpg` and `index.html` to GitHub Pages.

The private key lives only in the `GPG_PRIVATE_KEY` Actions secret (plus an offline backup kept by the owner).

To trigger a rebuild right after a YTune release:

```sh
gh workflow run publish.yml -R NetoTTT/ytune-repo
# or: gh api repos/NetoTTT/ytune-repo/dispatches -f event_type=release
```
