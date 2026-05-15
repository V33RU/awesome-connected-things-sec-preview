---
title: Bluetooth & BLE Security
description: Curated resources for hacking Bluetooth and BLE devices.
---

# 📶 Bluetooth & BLE Security

Curated resources for sniffing, reversing, and exploiting Bluetooth & BLE devices.

!!! tip "New to BLE?"
    Start with the [BLE Researcher learning path](../../start-here/ble-track/) for a structured 6-week curriculum.

## Quick start

=== "🛠️ Tools you'll need"

    | Tool | Purpose | Cost |
    |------|---------|------|
    | [nRF52840 Dongle](https://www.nordicsemi.com/Software-and-tools/Development-Kits/nRF52840-Dongle) | BLE sniffing | ~$10 |
    | [Wireshark](https://www.wireshark.org/) + [nRF Sniffer plugin](https://www.nordicsemi.com/Products/Development-tools/nRF-Sniffer-for-Bluetooth-LE) | Packet capture & decode | Free |
    | [bettercap](https://www.bettercap.org/) | Live attacks | Free |
    | [BTLEJack](https://github.com/virtualabs/btlejack) | Injection & MITM | Free |

=== "📚 Read first"

    1. [BLE Characteristics — A Beginner's Tutorial](https://devzone.nordicsemi.com/nordic/short-range-guides/b/bluetooth-low-energy/posts/ble-characteristics-a-beginners-tutorial)
    2. [GATT explained](https://learn.adafruit.com/introduction-to-bluetooth-low-energy/gatt)
    3. [Sweyntooth disclosure](https://asset-group.github.io/disclosures/sweyntooth/)

=== "🎯 First exercise"

    Reverse-engineer a fitness band's BLE protocol. Walkthrough:
    [How I Hacked Xiaomi MiBand 3](https://medium.com/@yogeshojha/i-hacked-xiaomi-miband-3-and-here-is-how-i-did-it-43d68c272391)

---

## 🔬 Vulnerability Research

### Major disclosures & CVEs

<table class="cves">
<thead>
<tr><th>Title</th><th>Year</th><th>CVE</th><th>Level</th></tr>
</thead>
<tbody>
<tr><td><a href="https://github.com/francozappa/bluffs">BLUFFS — Forward & Future Secrecy Attacks</a></td><td>2023</td><td><code>CVE-2023-24023</code></td><td><span class="lvl lvl-a">Advanced</span></td></tr>
<tr><td><a href="https://google.github.io/security-research/pocs/linux/bleedingtooth/writeup.html">BleedingTooth — Linux Zero-Click RCE</a></td><td>2020</td><td><code>CVE-2020-12351</code></td><td><span class="lvl lvl-a">Advanced</span></td></tr>
<tr><td><a href="https://github.com/pentestfunctions/BlueDucky">BlueDucky — HID Injection on Android</a></td><td>2024</td><td><code>CVE-2023-45866</code></td><td><span class="lvl lvl-i">Intermediate</span></td></tr>
<tr><td><a href="https://msrc.microsoft.com/update-guide/vulnerability/CVE-2024-21306">MS Bluetooth Driver Spoofing</a></td><td>2024</td><td><code>CVE-2024-21306</code></td><td><span class="lvl lvl-a">Advanced</span></td></tr>
<tr><td><a href="https://asset-group.github.io/disclosures/braktooth/">BrakTooth — Havoc on BT Link Manager</a></td><td>2021</td><td>multiple</td><td><span class="lvl lvl-a">Advanced</span></td></tr>
<tr><td><a href="https://asset-group.github.io/disclosures/sweyntooth/">Sweyntooth — Stack-level BLE bugs</a></td><td>2020</td><td>multiple</td><td><span class="lvl lvl-i">Intermediate</span></td></tr>
</tbody>
</table>

### Practical research

- 🟡 [Smart Band reverse engineering](https://medium.com/@arunmag/my-journey-towards-reverse-engineering-a-smart-band-bluetooth-le-re-d1dea00e4de2) — Arun Magesh
- 🟡 [Hacking a Tapo TC60 Camera](https://medium.com/@two06/hacking-a-tapo-tc60-camera-e6ce7ca6cad1)
- 🟡 [Smart Massager RE & exploit](https://medium.com/@arunmag/how-i-reverse-engineered-and-exploited-a-smart-massager-ee7c9f21bf33)
- 🔴 [Intel Edison as a BLE Exploit Box](https://medium.com/@arunmag/intel-edison-as-bluetooth-le-exploit-box-a63e4cad6580)

---

## 🎤 Conference Talks

- 📺 [Blue2thprinting — WTF Am I Even Looking At?](https://darkmentor.com/publication/2023-11-hardweario/) (HardwearIO 2023)
- 📺 [Open Wounds — 5 Years of BT Bleed](https://darkmentor.com/publication/2023-10-hacklu/) (Hack.lu 2023)
- 📺 [Sniffing BT During the Pandemic](https://darkmentor.com/publication/2023-08-hitb/) (HITB 2023)

---

## 🛠️ Tools

### Software

- [GATTacker](https://github.com/securing/gattacker) — BLE MITM proxy
- [BTLEJack](https://github.com/virtualabs/btlejack) — sniffing & injection
- [BlueDucky](https://github.com/pentestfunctions/BlueDucky) — HID injection CVE-2023-45866

### Hardware

- [nRF52840 Dongle](https://www.nordicsemi.com/Software-and-tools/Development-Kits/nRF52840-Dongle) (~$10)
- [Ubertooth One](https://greatscottgadgets.com/ubertoothone/) — classic BT sniffer
- [Sniffle](https://github.com/nccgroup/Sniffle) on TI CC1352 — modern sniffer

---

## ⏭️ Next steps

<div class="cards" markdown>

<a href="#" class="card">
<span class="icon">🕸️</span>
<div class="name">Zigbee / Thread</div>
<div class="desc">Many BLE skills transfer to other 2.4 GHz mesh protocols.</div>
</a>

<a href="../../firmware/" class="card">
<span class="icon">💾</span>
<div class="name">Firmware RE</div>
<div class="desc">Once you've sniffed traffic, dump the firmware to find more bugs.</div>
</a>

</div>
