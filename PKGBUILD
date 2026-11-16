# Maintainer: real-erm <shadowstriker007m@gmail.com>
#
# Repackages the prebuilt Avalonia Linux build of Genouka's UndertaleModTool
# fork. The upstream archive is a self-contained .NET single-file application
# with its native libraries, scripts and game definitions; it does not need a
# system-wide .NET runtime.
#
# This package is NOT published on the AUR yet: the name is not registered and
# an AUR account does not exist. The publish workflow in .github/workflows is
# gated behind the AUR_PUBLISH_ENABLED repository variable for that reason.

pkgname=undertalemodtool-avalonia-genouka-bin
_pkgname=undertalemodtool-avalonia-genouka
pkgver=0.9.2.0_qiu.5
_upstreamver=0.9.2.0-qiu.5
pkgrel=1
pkgdesc='GameMaker modding tool with an Avalonia GUI (Genouka fork, prebuilt binary)'
arch=('x86_64')
url='https://github.com/Genouka/UndertaleModTool'
license=('GPL-3.0-only')
depends=(
  'glibc'
  'gcc-libs'
  'icu'
  'fontconfig'
  'freetype2'
  'libglvnd'
  'libx11'
  'libxcb'
  'libxext'
  'libxrandr'
  'libxi'
  'libxcursor'
  'libxrender'
  'libxkbcommon'
  'libice'
  'libsm'
)
makedepends=('desktop-file-utils')
optdepends=(
  'xorg-xwayland: run on a Wayland compositor (Avalonia renders through X11)'
  'mesa: hardware OpenGL rendering'
)
options=('!strip' '!debug')

_archive="UndertaleModToolAvalonia_${_upstreamver}-Linux.zip"
source=(
  "${_archive}::https://github.com/Genouka/UndertaleModTool/releases/download/${_upstreamver}/${_archive}"
  "${_pkgname}.desktop"
  "${_pkgname}-32.png"
  "${_pkgname}-48.png"
  "${_pkgname}-64.png"
  "${_pkgname}-128.png"
  "${_pkgname}-256.png"
)
sha256sums=(
  '0093a9a35dc02c14eca026f3e16c7d1600569835d16d8fcf580b5f4795f6a6ab'
  'a6edbe8d47610e03b4acf125abd25a8642bb0f2a28b3e376384017e44ead2166'
  '6892de34d8e6fd203e2ed8e0cbde81c7ab03ee9f998b5586df81e3a5f3d550d7'
  'a24f2d5c8c15eda96b0656b7d3c18abd12bb22c35e15c04792dc3607b4764113'
  'e3e1e4ca0a083cee89c5e75d4768caf82b5881244a95b261a95f46cf94d9f0fa'
  '527675db37214a86254528aeae2ffe62c94f9bf918e49b1220d0c00aa3035ea9'
  '0b6fcb0067559cf479906b971e4f2fee41099fa94ddea8a824e236798763dea3'
)

prepare() {
  mkdir -p "$_pkgname-$pkgver"
  bsdtar -xf "$srcdir/$_archive" -C "$_pkgname-$pkgver"
}

check() {
  desktop-file-validate "$srcdir/$_pkgname.desktop"
}

package() {
  local dest="$pkgdir/opt/$_pkgname"

  # Keep the upstream layout: the app loads GameSpecificData/, Scripts/ and the
  # .gmlspec files from the directory that holds the executable.
  install -d "$dest"
  cp -a "$srcdir/$_pkgname-$pkgver/." "$dest/"
  chmod 755 "$dest/UndertaleModToolAvalonia_Desktop"
  # Portable PDBs are of no use without the matching source tree and build.
  rm -f "$dest"/*.pdb

  # Upstream resolves its data files through the executable's own directory
  # (AppContext.BaseDirectory / Environment.ProcessPath), so a launcher that
  # execs the absolute path is enough and keeps the user's working directory.
  install -Dm755 /dev/stdin "$pkgdir/usr/bin/$_pkgname" <<'EOF'
#!/bin/sh
exec /opt/undertalemodtool-avalonia-genouka/UndertaleModToolAvalonia_Desktop "$@"
EOF

  install -Dm644 "$srcdir/$_pkgname.desktop" \
    "$pkgdir/usr/share/applications/$_pkgname.desktop"

  local size
  for size in 32 48 64 128 256; do
    install -Dm644 "$srcdir/$_pkgname-${size}.png" \
      "$pkgdir/usr/share/icons/hicolor/${size}x${size}/apps/$_pkgname.png"
  done

  install -Dm644 "$dest/LICENSE.txt" "$pkgdir/usr/share/licenses/$pkgname/LICENSE.txt"
  install -Dm644 "$dest/README.md" "$pkgdir/usr/share/doc/$pkgname/README.md"
  install -Dm644 "$dest/SCRIPTS.md" "$pkgdir/usr/share/doc/$pkgname/SCRIPTS.md"
}
