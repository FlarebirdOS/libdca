pkgname=libdca
pkgver=0.0.7
pkgrel=1
pkgdesc="Library for decoding DTS Coherent Acoustics streams"
arch=('x86_64')
url="https://www.videolan.org/developers/libdca.html"
license=('GPL-2.0-or-later')
depends=(
    'bash'
    'glibc'
)
makedepends=('git')
source=(git+https://code.videolan.org/videolan/libdca.git#tag=${pkgver})
sha256sums=(53895a42d5f4584713028d9e2cc698580cfb596a1e8f14240324d15e8306a48a)

prepare() {
    cd ${pkgname}

    # Don't install symlink for libdts.a
    sed -i '/libdts.a/d' libdca/Makefile.am

    # Update symlinks to use compressed man pages
    sed -i '/DESTDIR/ s/\.1/.1.gz/g' src/Makefile.am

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
