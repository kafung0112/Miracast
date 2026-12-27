# Miracast
# Wireless Display (Miracast Receiver) for Rooted Android TV Boxes

A lightweight, native Android Miracast (Wi-Fi Display) receiver designed for rooted Android TV boxes. Cast your **Windows 10/11 PC (`Win + K`)**, **Samsung Smart View**, or **Android Wireless Projection** directly to your TV over 5GHz Wi-Fi Direct—with zero extra apps required on the sender device.

---

## Features
- **Zero Sender Apps Needed:** Works natively with Windows `Win + K`, Samsung Smart View, and standard Android Miracast.
- **High-Resolution & 60Hz Support:** Supports up to **2160 × 1440 @ 60Hz** on Windows and **1920 × 1080 @ 60Hz** on Samsung/Android with hardware H.264 (`MediaCodec`) decoding.
- **Hotel-Style Guest UI:** Clean welcome screen displaying your TV's custom device name, connection status, and simple pairing instructions.
- **Dynamic Aspect-Ratio Scaling:** Automatically adapts between landscape desktop/video streams and vertical phone screens.
- **Universal Chipset Auto-Detection:** Automatically locates `wpa_supplicant` control sockets and P2P interfaces across Amlogic, Rockchip, Allwinner, Qualcomm, and MediaTek devices.

---

## Requirements

### Receiver (TV Box / Target Display)
- **OS:** Android 9.0 (API 28) or higher (tested on Android 9–15+).
- **Root Access (`su`):** **Required.** Root is needed to configure `wpa_supplicant` Wi-Fi Display (`WFD`) information elements and manage `p2p0` beacon discovery.
- **Hardware:** Wi-Fi chip supporting Wi-Fi Direct (`p2p0` / `p2p-dev-wlan0`) and hardware H.264 decoding (5GHz Wi-Fi recommended for 60Hz smoothness).

### Sender (No App Installation Required)
- **Windows 10 / 11 PC:** Press **`Win + K`** and select your TV box's device name.
- **Samsung Galaxy / Android:** Open **Smart View** / **Cast** / **Wireless Projection** from Quick Settings and select your TV box.

---

## Installation & Setup
1. Download the latest **`app-release.apk`** from the [Releases](../../releases) page.
2. Install it onto your rooted Android TV box:
   ```bash
   adb install -r app-release.apk
   ```
3. Launch **Wireless Display** on your TV box and **grant Root (`su`) and Location / Nearby Wi-Fi Devices permissions** when prompted.
4. Once the status shows **Ready to connect**, connect from your Windows PC (`Win + K`) or phone.

---

## Troubleshooting
- **Windows shows `2160 × 1440` with side bars on a 16:9 TV:** On Windows, go to **Settings → System → Display → Advanced display → Display adapter properties → List All Modes** and choose **`1920 by 1080, True Color (32 bit), 60 Hertz`** for a native 16:9 edge-to-edge fit.
- **No sound on Windows:** Click the speaker icon on your Windows taskbar and switch the audio output device to your TV box name.
- **Device name shows model number instead of custom name:** Set your custom name in Android TV **Settings → Device Preferences → About → Device name**, then restart the app.

