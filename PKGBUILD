pkgname=nisfetch
pkgver=3.13.11
pkgrel=1
pkgdesc='System information fetch tool'
arch=('x86_64')
url='https://github.com/cyber-dream/nisvefetch'
license=('MIT')
depends=('libpng' 'giflib' 'zlib')
makedepends=('cmake')
source=()
sha256sums=()

# Исходники берутся из локального клона (родитель каталога pkg/)
_root="$startdir"

build() {
  cmake -S "$_root" -B "$srcdir/build" -DCMAKE_BUILD_TYPE=Release
  cmake --build "$srcdir/build"
}

package() {
  install -Dm755 "$srcdir/build/nisfetch" "$pkgdir/usr/bin/nisfetch"
  install -Dm644 "$_root/LICENSE" "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
  install -Dm644 "$_root/config.example.jsonc" "$pkgdir/usr/share/doc/$pkgname/config.example.jsonc"
}
