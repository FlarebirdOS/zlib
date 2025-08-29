pkgname=(zlib minizip)
pkgbase=zlib
pkgver=1.3.1
pkgrel=2
pkgdesc="Compression library implementing the deflate compression method found in gzip and PKZIP"
arch=('x86_64')
url="https://www.zlib.net"
license=('Zlib')
depends=('glibc')
source=(https://zlib.net/fossils/${pkgbase}-${pkgver}.tar.gz)
sha256sums=(9a93b2b7dfdac77ceba5a558a580e74667dd6fede4585b91eefb60f03b72df23)

prepare() {
    cd ${pkgbase}-${pkgver}/contrib/minizip

    cp Makefile Makefile.orig

    autoreconf -fiv
}

build() {
    cd ${pkgbase}-${pkgver}

    local configure_args=(
        --prefix=/usr
        --libdir=/usr/lib64
    )

    CFLAGS+=" -ffat-lto-objects"

    CC="${CHOST}-gcc" ./configure "${configure_args[@]}"

    make

    cd contrib/minizip

    CC="${CHOST}-gcc"           \
    ./configure                 \
        "${configure_args[@]}"  \
        --enable-static=no

    make
}

package_zlib() {
    depends=('glibc')

    cd ${pkgbase}-${pkgver}

    make DESTDIR=${pkgdir} install
}

package_minizip() {
    pkgdesc="Mini zip and unzip based on zlib"
    depends=(
        'glibc'
        'zlib'
    )

    cd ${pkgbase}-${pkgver}/contrib/minizip

    make DESTDIR=${pkgdir} install

    # https://github.com/madler/zlib/pull/229
    rm ${pkgdir}/usr/include/minizip/crypt.h
}
