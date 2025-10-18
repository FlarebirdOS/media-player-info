pkgname=media-player-info
pkgver=26
pkgrel=1
pkgdesc="Data files describing media player capabilities, mostly of mass-storage devices"
arch=('x86_64')
url="https://www.freedesktop.org/wiki/Software/media-player-info"
license=('BSD-3-Clause')
depends=('systemd')
makedepends=(
    'appstream'
    'git'
    'python'
)
source=(git+https://gitlab.freedesktop.org/media-player-info/media-player-info.git#tag=${pkgver})
sha256sums=(f50d9e3f532d10190ced00ddbe8fe64f3faccf60ebae03ee5c8886dd79dc78ac)

prepare() {
    cd ${pkgname}

    autoreconf -fi
}

build() {
    cd ${pkgname}

    local configure_args=(
        --sysconfdir=/etc
        --localstatedir=/var
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}

    make DESTDIR=${pkgdir} install
}
