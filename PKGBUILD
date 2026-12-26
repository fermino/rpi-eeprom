# Maintainer: Fermín Olaiz <fermin@olaiz.net>

pkgbase=rpi-eeprom
pkgname=(
    rpi-eeprom-tools
    rpi-eeprom-rpi4
    rpi-eeprom-rpi5
)
pkgver=28.41
_debrev=1  # Raspberry Pi OS package 28.41-1, tagged apt/28.41-1
pkgrel=2
pkgdesc='Raspberry Pi bootloader EEPROM updater'
arch=(any)
url='https://github.com/raspberrypi/rpi-eeprom'
license=(BSD-3-Clause)
makedepends=(help2man python)
options=(!debug !strip)
_tag="apt/$pkgver-$_debrev"
_src="rpi-eeprom-${_tag//\//-}"  # GitHub turns the / of the tag into -
source=(
    "$pkgbase-$pkgver-$_debrev.tar.gz::$url/archive/refs/tags/$_tag.tar.gz"
    rpi-eeprom-license-dep5.patch
    rpi-eeprom-no-raspi-config.patch
    rpi-eeprom-update.service
)
sha256sums=('008e143e076c3ba81d6a5ade251337f35c4bc6813e8bf9cb74ff3ffcd45271a8'
            '05bec38e9575f4ccb71edcbfef7fb3f6c87bc37b761d6e49c6f3fe20603eb7f4'
            'e4c53df614e3380f691e79f0ca39fa02eb534deea2b70a854436553c226b63b0'
            '6d46b67b1519786936e0c731d8b5228970607589158d29858b32d334d1d4c853')

prepare() {
    cd "$_src"

    # Upstream's LICENSE is not valid DEP-5: _license would cut uIP short
    patch -Np1 --fuzz=0 -i "$srcdir/rpi-eeprom-license-dep5.patch"
    # There is no raspi-config here: the release is set in /etc/default/rpi-eeprom-update
    patch -Np1 --fuzz=0 -i "$srcdir/rpi-eeprom-no-raspi-config.patch"
}

build() {
    cd "$_src"

    # Same as debian/rules. The help text prints these: without the images
    # installed, FIRMWARE_ROOT falls back to the source tree, i.e. the build path
    export FIRMWARE_ROOT=/usr/lib/firmware/raspberrypi/bootloader
    export FIRMWARE_BACKUP_DIR=/var/lib/raspberrypi/bootloader/backup
    help2man -N --version-string="$pkgver" --help-option=-h \
        --name='Checks whether the Raspberry Pi bootloader EEPROM is up-to-date and updates the EEPROM' \
        --output=rpi-eeprom-update.1 ./rpi-eeprom-update
    help2man -N --version-string="$pkgver" --help-option=-h \
        --name='Bootloader EEPROM configuration tool for the Raspberry Pi 4/5' \
        --output=rpi-eeprom-config.1 ./rpi-eeprom-config
}

package_rpi-eeprom-tools() {
    pkgdesc+=' (tools)'
    depends=(
        binutils             # strings
        coreutils
        pciutils             # lspci, VL805 USB controller
        python               # rpi-eeprom-config, rpi-sign-bootcode, rpi-bootloader-key-convert
        python-pycryptodomex # Cryptodome, which Arch's python-pycryptodome does not provide
        raspberrypi-utils    # vcgencmd, vcmailbox
        sh
        which                # rpi-otp-private-key
    )
    optdepends=(
        'rpi-eeprom-rpi4: images for the Raspberry Pi 4, 400 and CM4'
        'rpi-eeprom-rpi5: images for the Raspberry Pi 5, 500 and CM5'
        'flashrom: immediate updates without a reboot (Pi 5)'
        'nano: default editor of rpi-eeprom-config --edit'
        'openssl: signing and verifying with rpi-eeprom-digest'
        'xxd: signing and verifying with rpi-eeprom-digest, rpi-otp-private-key -b'
    )
    backup=(etc/default/rpi-eeprom-update)
    # Same scripts and /etc/default/rpi-eeprom-update: Arch Linux ARM's
    # packages and the AUR's master build
    conflicts=(rpi4-eeprom rpi5-eeprom rpi-eeprom-git)

    cd "$_src"

    # Same set as debian/rpi-eeprom.install
    install -Dm755 -t "$pkgdir/usr/bin" \
        rpi-eeprom-config rpi-eeprom-update rpi-eeprom-digest rpi-bootloader-version \
        tools/rpi-bootloader-key-convert tools/rpi-otp-private-key tools/rpi-sign-bootcode
    install -Dm644 -t "$pkgdir/usr/share/man/man1" rpi-eeprom-update.1 rpi-eeprom-config.1

    # Upstream's documented defaults rather than Debian's one-line file
    install -Dm644 rpi-eeprom-update-default "$pkgdir/etc/default/rpi-eeprom-update"
    install -Dm644 -t "$pkgdir/usr/lib/systemd/system" "$srcdir/rpi-eeprom-update.service"
    install -dm755 "$pkgdir/var/lib/raspberrypi/bootloader/backup"

    install -Dm644 -t "$pkgdir/usr/share/doc/$pkgname" README.md releases.md
    install -Dm644 LICENSE "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}

# Prints the text of a stand-alone License paragraph of a DEP-5 copyright file
# (same as firmware-raspberrypi). Needs valid DEP-5: an empty line ends the
# paragraph, hence rpi-eeprom-license-dep5.patch.
_license() {
    local text
    text=$(awk -v want="License: $1" '
        $0 == want { getline next_line; if (next_line ~ /^ /) { found = 1; $0 = next_line } else next }
        found && !/^ / { exit }
        found { sub(/^ /, ""); if ($0 == ".") $0 = ""; print }')
    if [[ -z $text ]]; then
        echo "package: license '$1' not found in LICENSE" >&2
        return 1
    fi
    printf '%s\n' "$text"
}

# Installs the images of one SoC in the directory rpi-eeprom-update looks for
_package_images() {
    local chip=$1
    local dest="$pkgdir/usr/lib/firmware/raspberrypi/bootloader-$chip"

    cd "$_src/firmware-$chip"

    # Not old/, the archive of superseded releases, as in Raspberry Pi OS
    install -dm755 "$dest"
    cp -r --no-preserve=mode,ownership -t "$dest" default latest
    # Upstream's release aliases (stable, beta -> latest; critical -> default)
    cp -d -t "$dest" stable beta critical
    install -Dm644 -t "$dest" release-notes.md versions.txt

    local dangling
    dangling=$(find "$dest" -xtype l)
    if [[ -n $dangling ]]; then
        printf 'package: dangling symlinks:\n%s\n' "$dangling" >&2
        return 1
    fi

    cd "$srcdir/$_src"
    local licenses="$pkgdir/usr/share/licenses/$pkgname"
    install -d "$licenses"
    # The bootloader license, as Raspberry Pi OS' debian/LICENCE.bootloader.
    # DEP-5 keeps its copyright line in the Files: paragraph of the images.
    local copyright
    copyright=$(sed -n "\|^Files: firmware-$chip/\*$|,/^$/s/^Copyright: //p" LICENSE)
    if [[ -z $copyright ]]; then
        echo "package: no Copyright for firmware-$chip in LICENSE" >&2
        return 1
    fi
    {
        printf 'Copyright (c) %s\n' "$copyright"
        _license custom < LICENSE
    } > "$licenses/LICENSE"
    # The uIP and MIT notices carry their own copyright lines
    _license uIP < LICENSE > "$licenses/LICENSE.uIP"
    _license MIT < LICENSE > "$licenses/LICENSE.MIT"
}

package_rpi-eeprom-rpi4() {
    pkgdesc='Raspberry Pi bootloader EEPROM images (BCM2711: 4, 400, CM4)'
    depends=(rpi-eeprom-tools)
    provides=(rpi-eeprom)
    license=(LicenseRef-Raspberry-Pi-Bootloader BSD-3-Clause MIT)
    _package_images 2711
}

package_rpi-eeprom-rpi5() {
    pkgdesc='Raspberry Pi bootloader EEPROM images (BCM2712: 5, 500, CM5)'
    depends=(rpi-eeprom-tools)
    provides=(rpi-eeprom)
    license=(LicenseRef-Raspberry-Pi-Bootloader BSD-3-Clause MIT)
    _package_images 2712
}
