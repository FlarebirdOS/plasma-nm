pkgname=plasma-nm
pkgver=6.5.0
pkgrel=1
pkgdesc="Plasma applet written in QML for managing network connections"
arch=('x86_64')
url="https://kde.org/plasma-desktop"
license=('LGPL-2.0-or-later')
groups=('plasma')
depends=(
    'gcc-libs'
    'glib2'
    'glibc'
    'kcmutils'
    'kcolorscheme'
    'kcompletion'
    'kconfig'
    'kcoreaddons'
    'kdbusaddons'
    'kdeclarative'
    'ki18n'
    'kio'
    'kirigami'
    'kirigami-addons'
    'knotifications'
    'kquickcharts'
    'ksvg'
    'kwallet'
    'kwidgetsaddons'
    'kwindowsystem'
    'libnm'
    'libplasma'
    'modemmanager-qt'
    'networkmanager-qt'
    'plasma-workspace'
    'prison'
    'qca'
    'qcoro'
    'qt6-qtbase'
    'qt6-qtdeclarative'
    'solid'
)
makedepends=(
    'cmake'
    'extra-cmake-modules'
    'qt6-qtwebengine'
)
source=(https://download.kde.org/stable/plasma/${pkgver}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(648a47aa88215cf21bb6c6c79f0c20bdcaac9f9ffc5402a23c341ba400294195)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D BUILD_TESTING=OFF
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
