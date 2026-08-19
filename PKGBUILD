# Maintainer: linuxer <linuxer@local>
# NordGUI — a theme-aware NordVPN GTK4/Adwaita front-end over OpenVPN.
# Single-user friendly: passwordless connect/disconnect via a polkit rule.

pkgname=nordgui
pkgver=1.1.0
pkgrel=1
pkgdesc="Theme-aware NordVPN GTK4 front-end (OpenVPN + system tray)"
arch=('any')
url="https://github.com/Xtremist98/nordgui"
license=('MIT')
depends=('python' 'gtk4' 'libadwaita' 'gtk4-layer-shell' 'openvpn'
         'python-gobject' 'python-requests' 'libappindicator-gtk3'
         'polkit' 'rsvg-convert' 'networkmanager')
optdepends=(
  'papirus-icon-theme: tray icon theme'
)
backup=('usr/local/share/polkit-1/rules.d/50-nordvpn-gui.rules')
source=("$pkgname-$pkgver.tar.gz")
sha256sums=('SKIP')

package() {
  cd "$pkgname-$pkgver"

  local prefix="$pkgdir/usr/local"
  install -d "$prefix/share/nordvpn-gui/icons" "$prefix/bin" \
    "$prefix/share/applications" \
    "$prefix/share/polkit-1/rules.d"

  install -m755 share/nordvpn-gui/nordvpn_gui.py "$prefix/share/nordvpn-gui/nordvpn_gui.py"
  install -m755 bin/nordvpn-gui                "$prefix/bin/nordvpn-gui"
  install -m755 share/nordvpn-gui/helper.sh    "$prefix/bin/nordvpn-gui-helper"
  install -m644 share/nordvpn-gui/icons/*      "$prefix/share/nordvpn-gui/icons/"
  install -m644 share/applications/nordvpn-gui.desktop "$prefix/share/applications/"
  install -m644 share/polkit-1/rules.d/50-nordvpn-gui.rules "$prefix/share/polkit-1/rules.d/"

  # pkexec requires the helper to be root-owned + 0755.
  chown root:root "$prefix/bin/nordvpn-gui-helper"
  chmod 0755      "$prefix/bin/nordvpn-gui-helper"
}
