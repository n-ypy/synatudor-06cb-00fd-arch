# Synaptics 06cb:00fd fingerprint reader: runs Lenovo's Windows driver through synaTudor as a libfprint TOD module.
# synaTudor: https://github.com/Popax21/synaTudor  |  06cb:00fd support: Popax21/synaTudor PRs #70 and #71
pkgname=libfprint-tod1-synatudor-00fd
pkgver=1.0.0.r00fd
pkgrel=2
pkgdesc="libfprint TOD driver for the Synaptics 06cb:00fd fingerprint reader (relinked Windows driver)"
arch=(x86_64)
url="https://github.com/Popax21/synaTudor"
license=(LGPL-2.1-only custom:proprietary)
depends=(libfprint-tod fprintd openssl libusb libgusb glib2 json-glib libseccomp libcap dbus glibc)
makedepends=(git meson innoextract)
provides=(libfprint-2-tod1-synatudor); conflicts=(libfprint-2-tod1-synatudor-git)
# The driver finds functions in its embedded DLLs at run time: keep the tested, unstripped, unoptimised build.
options=(!strip !debug !lto !buildflags)
source=("synaTudor::git+https://github.com/Manasi-ish/synaTudor.git#commit=273933843a79290c99dc58bf95e8fd2986dbe01a"
        "https://download.lenovo.com/consumer/mobiles/xalc0l0fqu9mwjc0.exe"
        0001-shutdown-fixes.patch 0002-restart-dead-host.patch)
noextract=(xalc0l0fqu9mwjc0.exe)
sha256sums=(SKIP d1f3d87dfbee744fa8cdd1d7085724899a2f72a25eaff897d772b3e13cd518d0 be71988871c768d75975b8e16b3cf0962ca730f2f6451a85367a4f0b889e3d30 1a78bb74532f860dbd2542e8053c9a4c9488917fa7b72876eb1b6e5fc988fd31)

prepare() {
  cd synaTudor
  patch -p1 -i ../0001-shutdown-fixes.patch
  patch -p1 -i ../0002-restart-dead-host.patch
  sed -i "s|^wget .*|cp '$srcdir/xalc0l0fqu9mwjc0.exe' \"\$INSTALLER\"|" libtudor/download_driver.sh   # use the verified download
  sed -i "s|^INSTALL_DIR = .*|INSTALL_DIR = '/usr/bin/tudor'|; /subdir('cli')/d" meson.build                # /sbin is a symlink on Arch
  # udev only reads rules.d, and Arch has no plugdev group
  sed -i "s|default_value: '/usr/lib/udev')|default_value: '/usr/lib/udev') / 'rules.d'|" libfprint-tod/meson.build
  echo 'SUBSYSTEM=="usb", ATTRS{idVendor}=="06cb", ATTRS{idProduct}=="00fd", ENV{LIBFPRINT_DRIVER}="Tudor TOD"' > libfprint-tod/60-tudor-libfprint-tod.rules
}

build() {
  meson setup build synaTudor --prefix=/usr -DUNMOUNTFS=true
  meson compile -C build
}

package() { meson install -C build --destdir "$pkgdir"; }
