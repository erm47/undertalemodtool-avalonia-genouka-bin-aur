# UNMAINTAINED PKGBUILD

# undertalemodtool-avalonia-genouka-bin

Arch Linux packaging for the **prebuilt Linux build** of
[Genouka's UndertaleModTool fork](https://github.com/Genouka/UndertaleModTool)
(Avalonia GUI). This repository does not build the tool from source.

> **Not published on the AUR yet.** The package name is not registered and
> I do not have an AUR account yet, so the AUR publish workflow is disabled.
> Until then, build and install it from this repository.

## Package

| Field | Value |
|---|---|
| Package | `undertalemodtool-avalonia-genouka-bin` |
| Upstream | `0.9.2.0-qiu.5` (tag `0.9.2.0-qiu.5`) |
| Archive | `UndertaleModToolAvalonia_0.9.2.0-qiu.5-Linux.zip` |
| Licence | GPL-3.0-only |

The upstream archive is a self-contained .NET single-file application: it
bundles the runtime and its native libraries (SDL3, SkiaSharp, FLAC, opus,
vorbis, xmp, …), so no system .NET runtime is required. The app is installed
to `/opt/undertalemodtool-avalonia-genouka`, started through the
`undertalemodtool-avalonia-genouka` launcher.

Avalonia renders through X11; on a Wayland compositor the app needs
`xorg-xwayland` (installed by most desktops).

## Build and install

```bash
makepkg -sri
```

or, to produce the package only:

```bash
makepkg -s
sudo pacman -U undertalemodtool-avalonia-genouka-bin-*.pkg.tar.zst
```

`makepkg` downloads the pinned archive and verifies its SHA-256.

## Updating to a new upstream release

1. Set `_upstreamver` (the exact tag, e.g. `0.9.2.0-qiu.6`) and `pkgver`
   (the same value with `-` replaced by `_`, since `pkgver` may not contain a
   hyphen) in `PKGBUILD`.
2. Update the archive checksum:

   ```bash
   updpkgsums
   ```

3. Regenerate metadata and test:

   ```bash
   makepkg --printsrcinfo > .SRCINFO
   makepkg -f
   ```

## AUR publishing (once an account exists)

`.github/workflows/aur.yml` rebuilds the package on Arch for every manual run
and only pushes to the AUR when **both** conditions hold:

- the run is `workflow_dispatch` with `publish: true`, and
- the repository variable `AUR_PUBLISH_ENABLED` is `true`.

Before the first publish:

1. Create an [AUR account](https://aur.archlinux.org/register) and add an SSH
   public key.
2. Push once to `ssh://aur@aur.archlinux.org/undertalemodtool-avalonia-genouka-bin.git`
   (the deploy action cannot create the AUR repository).
3. Add the repository secrets `AUR_USERNAME`, `AUR_EMAIL` and
   `AUR_SSH_PRIVATE_KEY`.
4. Set the repository variable `AUR_PUBLISH_ENABLED=true`.

No AUR credentials or keys are stored in this repository.

## Differences from the existing AUR package

[`undertalemodtool-avalonia-bin`](https://aur.archlinux.org/packages/undertalemodtool-avalonia-bin)
packages a *different* fork (luizzeroxis), so this package has its own name and
can be installed alongside it.

## Licence

The packaging files are provided under the same terms as upstream,
GPL-3.0-only. The application itself is GPL-3.0-only; see
`/usr/share/licenses/undertalemodtool-avalonia-genouka-bin/LICENSE.txt`.
