pkgname=dmidecode
pkgver=3.6
pkgrel=1
pkgdesc="Desktop Management Interface table related utilities"
arch=('x86_64')
url="https://www.nongnu.org/dmidecode"
license=('GPL-2.0-or-later')
depends=('glibc')
source=(https://download.savannah.gnu.org/releases/dmidecode/${pkgname}-${pkgver}.tar.xz)
sha256sums=(e40c65f3ec3dafe31ad8349a4ef1a97122d38f65004ed66575e1a8d575dd8bae)

build() {
    cd ${pkgname}-${pkgver}

    make prefix=/usr          \
         libdir=/usr/lib64    \
         CC="${CHOST}-gcc"    \
         CFLAGS="${CFLAGS}"   \
         LDFLAGS="${LDFLAGS}"
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} prefix=/usr libdir=/usr/lib64 install
}
