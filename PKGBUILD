pkgname=(
    zlib
    zlib-static
    minizip
)
pkgbase=zlib
pkgver=1.3.2
pkgrel=3
pkgdesc="Compression library implementing the deflate compression method found in gzip and PKZIP"
arch=('x86_64')
url="https://www.zlib.net"
license=('Zlib')
source=(https://github.com/madler/zlib/releases/download/v${pkgver}/${pkgbase}-${pkgver}.tar.xz
    https://github.com/madler/zlib/commit/36ff1be48ef696cc67b0855f7c8537ce0276210d.patch)
sha256sums=(d7a0654783a4da529d1bb793b7ad9c3318020af77667bcae35f95d0e42a792f3
    0774e1368851504115f732f66230ca4a8a9cd60d4ba014502f65cc19b0b4d8bc)

prepare() {
    # Fix missing header
    patch -Np1 -d ${pkgbase}-${pkgver} -i ${srcdir}/36ff1be48ef696cc67b0855f7c8537ce0276210d.patch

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
    provides=('libz.so')

    cd ${pkgbase}-${pkgver}

    make DESTDIR=${pkgdir} install

    _pick ${pkgbase}-static ${pkgdir}/usr/lib64/libz.a
}

package_zlib-static() {
    pkgdesc+=" - static library"
    depends=(
        'glibc'
        'zlib'
    )
    options=('staticlibs')

    mv -v ${pkgname}/* ${pkgdir}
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
