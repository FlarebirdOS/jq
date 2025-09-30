pkgname=jq
pkgver=1.8.1
pkgrel=1
pkgdesc='Command-line JSON processor'
arch=('x86_64')
url='https://jqlang.github.io/jq/'
license=('MIT')
depends=(
    'glibc'
    'oniguruma'
)
makedepends=(
    'autoconf'
    'automake'
    'bison'
    'flex'
    'python'
)
source=(https://github.com/jqlang/jq/releases/download/${pkgname}-${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(2be64e7129cecb11d5906290eba10af694fb9e3e7f9fc208a311dc33ca837eb0)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
