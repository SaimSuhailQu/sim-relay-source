# SIM Relay — SideStore source

Public mirror for installing/updating the SIM Relay iPhone client from SideStore/AltStore.
The app source code lives in a private repo; only this source file, icon, release IPA/APK
and the web client (`docs/`, served by GitHub Pages) are public.

## Web client (browser handset, v1.6.0)
**https://saimsuhailqu.github.io/sim-relay-source/** — calls + SMS through your gateway
phone from any browser (PC, iPhone 7 Linux browser), no install. Pair by scanning/pasting
the gateway QR payload or typing code + secret. End-to-end encrypted (protocol v2);
pairing is stored only in your browser.

## Add in SideStore
1. Open SideStore → **Sources** tab
2. Tap **+** (top right)
3. Paste: `https://raw.githubusercontent.com/SaimSuhailQu/sim-relay-source/main/source.json`
4. Tap **Add Source**, open **SIM Relay**, tap **Free / Install**

Updates appear in SideStore automatically when a new version is released here.
The Android gateway APK for the SIM phone (Galaxy S8) is installed separately.

## Android gateway APK (SIM phone, e.g. Galaxy S8)

Direct download (v1.6.0, 1,139,666 bytes):
https://github.com/SaimSuhailQu/sim-relay-source/releases/download/v1.6.0/sim-relay-gateway.apk

Install steps:
1. Open the link above on the Android phone (or copy the APK over) and download `sim-relay-gateway.apk`
2. Tap the downloaded file; allow "Install unknown apps" for the browser/files app if Android asks
3. Install, open **SIM Relay Gateway**, grant every permission it asks for (phone, SMS, contacts, microphone, notifications)
4. Tap **"Set as default phone app"** and accept — required for answer/reject/end call to work
5. Allow the battery-optimization exemption when prompted so the gateway stays alive
5. Note the pairing code and IP shown on the gateway screen — enter them in the iPhone client Settings and connect

Keep the gateway phone on charge with the SIM in it; it must stay on and online for calls/SMS to relay.
