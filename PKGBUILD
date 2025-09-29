pkgname=libshout
pkgver=2.4.6
pkgrel=1
pkgdesc="Library for accessing a shoutcast/icecast server"
arch=('x86_64')
url="https://www.icecast.org/"
license=('LGPL-2.0-or-later')
depends=(
    'libvorbis'
    'libtheora'
    'speex'
    'openssl'
)
makedepends=('git')
options=('!emptydirs')
source=(git+https://gitlab.xiph.org/xiph/icecast-libshout.git#tag=v${pkgver}
    git+https://gitlab.xiph.org/xiph/icecast-common.git
    git+https://gitlab.xiph.org/xiph/icecast-m4.git)
sha256sums=(08320b9c6707ef6850be3d0a40472e71b4ee7ff7a1745208720e2f4eb54006bd
    SKIP
    SKIP)

prepare() {
    cd icecast-libshout

    git submodule init
    git config submodule.m4.url ${srcdir}/icecast-m4
    git config submodule.src/common.url ${srcdir}/icecast-common
    git -c protocol.file.allow=always submodule update

    autoreconf -fiv
}

build() {
    cd icecast-libshout

    local configure_args=(
        --sysconfdir=/etc
        --localstatedir=/var
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd icecast-libshout

    make DESTDIR=${pkgdir} install
}
