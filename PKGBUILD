# Maintainer: ente-auth-appimage
pkgname=ente-auth-appimage
pkgver=4.4.25
pkgrel=1
pkgdesc='Open source 2FA authenticator, with end-to-end encrypted backups (AppImage)'
arch=('x86_64')
url='https://ente.io/auth/'
license=('AGPL-3.0-or-later')
depends=(
    'at-spi2-core'
    'gtk3'
    'libayatana-appindicator'
    'libsecret'
    'libsodium'
    # 'webkit2gtk'
    # 'zenity'
    'xdg-user-dirs'
)
optdepends=('gnome-keyring: credential storage')
provides=('ente-auth')
conflicts=('ente-auth' 'ente-auth-bin')
options=('!strip' '!emptydirs')
install=ente-auth-appimage.install
source_x86_64=(
    "https://github.com/ente-io/ente/releases/download/auth-v${pkgver}/ente-auth-v${pkgver}-x86_64.AppImage"
)
sha256sums_x86_64=('c85f4a9a75e8b97a54f99a7f6db4307275b42f6465d76515354fe42231e12b85')

prepare() {
    chmod +x "ente-auth-v${pkgver}-x86_64.AppImage"
    "./ente-auth-v${pkgver}-x86_64.AppImage" --appimage-extract > /dev/null 2>&1
}

package() {
    # Install the extracted AppDir contents
    cp -a squashfs-root/usr "${pkgdir}/usr"

    # Install the main binary from the AppImage root
    install -Dm755 squashfs-root/enteauth "${pkgdir}/usr/share/enteauth/enteauth"

    # Install Flutter plugins alongside the binary (RUNPATH is $ORIGIN/lib)
    install -dm755 "${pkgdir}/usr/share/enteauth/lib"
    cp -a squashfs-root/lib/*.so* "${pkgdir}/usr/share/enteauth/lib/"

    # Install Flutter runtime data (ICU, assets) alongside the binary
    cp -a squashfs-root/data "${pkgdir}/usr/share/enteauth/data"

    # Remove bundled libraries that conflict with system libs
    if [[ -d "${pkgdir}/usr/lib" ]]; then
        rm -f "${pkgdir}/usr/lib"/*.so "${pkgdir}/usr/lib"/*.so.*
        rm -rf "${pkgdir}/usr/lib/cef"
    fi

    # Ensure the desktop file has the correct StartupWMClass
    if [[ -f "${pkgdir}/usr/share/applications/enteauth.desktop" ]]; then
        sed -i 's|^StartupWMClass=.*|StartupWMClass=io.ente.auth|' \
            "${pkgdir}/usr/share/applications/enteauth.desktop"
    fi

    # Create /usr/bin symlink
    install -dm755 "${pkgdir}/usr/bin"
    ln -s /usr/share/enteauth/enteauth "${pkgdir}/usr/bin/enteauth"
}
