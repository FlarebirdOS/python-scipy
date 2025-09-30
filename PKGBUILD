pkgname=python-scipy
pkgver=1.16.2
pkgrel=1
pkgdesc="Open-source software for mathematics, science, and engineering"
arch=('x86_64')
url="https://www.scipy.org/"
license=('BSD-3-Clause')
depends=(
    'cblas'
    'gcc-libs'
    'glibc'
    'lapack'
    'python'
    'python-numpy'
    'python-platformdirs'
    'python-pooch'
)
makedepends=(
    'boost'
    'gcc-fortran'
    'git'
    'python-cython'
    'python-build'
    'python-installer'
    'python-meson-python'
    'python-pybind11'
    'python-pythran'
)
# crashes with numpy 2.0
options=('!lto')
source=(git+ssh://git@github.com/scipy/scipy#tag=v${pkgver}
    git+ssh://git@github.com/data-apis/array-api-compat
    git+ssh://git@github.com/boostorg/math
    git+ssh://git@github.com/cobyqa/cobyqa
    git+ssh://git@github.com/scipy/pocketfft
    git+ssh://git@github.com/scipy/unuran)
sha256sums=(65e8d6d8f643c14a5a0752f35c2badefa9d3666d93893e0a79e80491f4b947bc
    SKIP
    SKIP
    SKIP
    SKIP
    SKIP)

prepare() {
    cd ${pkgname#*-}

    sed -i 's|https://github.com/|git@github.com:|g' .gitmodules

    git submodule init
    git submodule set-url scipy/_lib/array_api_compat ${srcdir}/array-api-compat
    git submodule set-url subprojects/boost_math/math ${srcdir}/math
    git submodule set-url scipy/_lib/cobyqa ${srcdir}/cobyqa
    git submodule set-url scipy/_lib/pocketfft ${srcdir}/pocketfft
    git submodule set-url scipy/_lib/unuran ${srcdir}/unuran
    git -c protocol.file.allow=always submodule update
}

build() {
    cd ${pkgname#*-}

    python3 -m build --wheel --no-isolation --skip-dependency-check \
        -C setup-args=-Dblas=blas \
        -C setup-args=-Dlapack=lapack
}

package() {
    cd ${pkgname#*-}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
