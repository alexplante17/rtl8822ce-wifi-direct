# RTL8822CE Wi-Fi Direct findings

On Ubuntu 26.10 with kernel `7.3.0-11-generic`, an RTL8822CE PCIe adapter (`10ec:c822`) streamed the desktop to a Fire TV Stick using GNOME Network Displays 0.99.0-5. The successful run used the [driver at bedab70](https://github.com/alexplante17/rtl8822ce-wifi-direct/commit/bedab7025f821ec3229f898512eef63a7868c8ea), with the desktop disconnected from its router, the Wi-Fi radio enabled, and driver idle power saving disabled.

## Idle power saving and ordinary Wi-Fi reconnects

Repeated disconnects and reconnects reproduced a failure before GNOME Network Displays was opened. After the desktop disconnected from a 2.4 GHz access point on channel 6, the kernel logged `nolinked power save enter` and powered down the radio. Two seconds later, the first of 114 scan refusals appeared with `Adaptivity block scan! (ch=6)`. NetworkManager eventually reported `ssid-not-found` for the 5 GHz network.

The driver's scan check can refuse a scan when adaptivity is enabled, its cached energy-detection flag is set, and the recorded channel is in the 2.4 GHz band. The timing suggests the busy-channel flag may have stayed set across idle power-down. The trace does not establish why it stayed set. [Scan decision in the tested driver](https://github.com/alexplante17/rtl8822ce-wifi-direct/blob/bedab7025f821ec3229f898512eef63a7868c8ea/core/rtw_mlme.c#L1504)

For the comparison, the module was loaded with `rtw_ips_mode=0`. This disables the vendor driver's idle power saving while disconnected. The desktop connected to the 2.4 GHz network, disconnected, waited five seconds, then connected to the 5 GHz network. **All six cycles succeeded.** The kernel still logged eight adaptivity scan refusals during that capture. Disabling idle power saving was a useful workaround on this adapter, and is the setting used in the [one-boot test instructions](README.md#test-for-one-boot). Its effect on power consumption was not measured.

One later reconnect after a Fire TV attempt exceeded a 30-second command timeout. The journal showed association within a second, followed by an IP lease and successful activation about 40 seconds after the attempt began. Activation completed before the Wi-Fi radio was toggled. A 60-second wait gives NetworkManager time to report that outcome.

## Fire TV discovery, pairing, and playback

| Stage | Observation |
| --- | --- |
| Discovery | The stock driver exposed a managed Wi-Fi interface. With the fork, NetworkManager also exposed a Wi-Fi Direct device and GNOME Network Displays discovered the Fire TV Stick. |
| Group negotiation | Ubuntu and the Stick agreed on a 5 GHz operating channel, with Ubuntu as group owner. Push-button pairing started, then group formation timed out after about 15 seconds. This still happened with idle power saving disabled. |
| Probe exchange | On channel 48, the driver received 22 probe requests from the Stick on the group interface and attempted to answer each one. In a subsequent run, all 24 completed probe replies examined before transmission contained WPS pairing information but omitted both Wi-Fi Direct and Wi-Fi Display information (`wps=1 p2p=0 wfd=0`). |
| Driver change | The group-start and beacon-update paths now retain the Wi-Fi Direct and Wi-Fi Display information elements supplied by cfg80211 for probe responses. The driver appends any missing elements when constructing the group owner's reply. |
| Playback | The driver cached 50 bytes of vendor information and built 275-byte replies with `wps=1 p2p=1 wfd=1`. The supplicant logged `WPS-SUCCESS` and `AP-STA-CONNECTED`. The Stick requested playback, the app selected 1920×1080 at 30 fps, and the desktop was visible on the TV. |

The probe traces inspect frames built locally. Successful pairing and visible playback provide the end-to-end check. Simultaneous router connectivity during mirroring, audio playback, and compatibility with other receivers remain unverified.

## GNOME Network Displays window freeze

At the same timestamp that the app entered `ND_SINK_STATE_STREAMING`, GTK started repeating `gtk_widget_get_parent: assertion 'GTK_IS_WIDGET (widget)' failed`. The window became unresponsive and GNOME offered to force quit while the TV continued displaying the stream. The redirected application log grew to about 1.3 GB during that session. The observation identifies a UI symptom during successful playback. A backtrace would be needed to locate the faulty call.
