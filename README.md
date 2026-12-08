# RTL8822CE Wi-Fi Direct for Linux 7.3

An experimental Linux driver fork for the Realtek RTL8822CE PCIe adapter (`10ec:c822`). It adapts the upstream driver's dedicated Wi-Fi Direct interface to Linux 7.3. Miracast discovery with GNOME Network Displays is the initial use case.

## Test status

- Built and loaded on Ubuntu 26.10 with kernel `7.3.0-11-generic`.
- NetworkManager created `p2p-dev-wlp1s0`, and the desktop reconnected to its regular Wi-Fi network.
- Fire TV Stick discovery and end-to-end Miracast streaming remain unverified. The test also logged a kernel warning in `cfg80211_ch_switch_notify`.

## Build

Install `build-essential`, `bc` and the headers for the target kernel. From the repository root, run:

```sh
make -j"$(nproc)" KVER="$(uname -r)" src="$PWD" CONFIG_BR_EXT=n \
  USER_EXTRA_CFLAGS="-DRTW_P2P_GROUP_INTERFACE=1 -DCONFIG_CONCURRENT_MODE"
modinfo -F vermagic ./rtl88x2ce.ko
```

This builds `rtl88x2ce.ko` with the dedicated P2P interface enabled and the optional legacy bridge extension disabled. The module's version magic should start with the kernel version you intend to test. With Secure Boot enabled, sign the module with a key trusted by your kernel before loading it. [Ubuntu Secure Boot documentation](https://documentation.ubuntu.com/security/security-features/platform-protections/secure-boot/)

## Test for one boot

Run this from a local terminal. Swapping drivers briefly drops Wi-Fi. These commands assume the adapter is currently using the stock `rtw88_8822ce` driver.

```sh
sudo modprobe cfg80211 &&
sudo modprobe -r rtw88_8822ce &&
  { sudo insmod ./rtl88x2ce.ko || sudo modprobe rtw88_8822ce; }

lspci -nnk
nmcli device
```

Confirm that `rtl88x2ce` is in use for the Realtek card and that NetworkManager lists a device of type `wifi-p2p`. With the receiver in Miracast mode, launch `G_MESSAGES_DEBUG=all gnome-network-displays` to see discovery details. Reboot to return to the stock driver after this temporary test. [GNOME Network Displays troubleshooting](https://github.com/GNOME/gnome-network-displays#debugging)

## Upstream and license

Based on [juanro49/rtl88x2ce-dkms](https://github.com/juanro49/rtl88x2ce-dkms). The original documentation is available in the [upstream README](https://github.com/juanro49/rtl88x2ce-dkms/blob/477ecdf/README.md). See [LICENSE](LICENSE).
