pkgname=xorg-xcursorgen
pkgver=1.0.9
pkgrel=1
pkgdesc="Create an X cursor file from PNG images"
arch=('x86_64')
url="https://xorg.freedesktop.org/"
license=('HPND-sell-variant')
groups=('xorg-apps' 'xorg')
depends=(
    'glibc'
    'libpng'
    'libx11'
    'libxcursor'
)
makedepends=('xorg-util-macros')
source=(https://www.x.org/pub/individual/app/${pkgname#*-}-${pkgver}.tar.xz)
sha256sums=(0cc9e156ac84ca16ea902710af35e0faffa51d13797071e3b4b6cc7cbd493bbc)

build() {
    cd ${pkgname#*-}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname#*-}-${pkgver}

    make DESTDIR=${pkgdir} install
}
