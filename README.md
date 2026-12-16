### Hi, I'm Nicole 👋

Systems Architect, embedded/hardware tinkerer, and Commercial Pilot (CPL/IR, fATPL) flying full size fixed wing aircraft and designing, building, and flying UAVs.

With an MSc in Mechatronics and 15+ years designing mission-critical Linux infrastructure and distributed clusters, I spend my days keeping large-scale systems alive and my nights designing custom UAV avionics, maintaining a de-Googled Android browser, and ripping proprietary dropshipper firmware off cheap hardware.

I am committed to **open-source software, repairable hardware, and digital sovereignty**: no telemetry, no mandatory cloud tethers, and no proprietary black boxes where clean, self-hosted code belongs.

#### 🛠️ What I Build

* **Android & Browser Engineering**
  * **[`Gemnium`](https://github.com/NicoleXeon/Gemnium)** — De-Googled, zero-telemetry Chromium build for ARM64 Android with desktop Manifest V3 extension support enabled on phone viewports.

* **Embedded Firmware & Audio DSP**
  * **[`smartclock-oss`](https://github.com/NicoleXeon/smartclock-oss)** — Open-source firmware for GeekMagic SD Pro (ESP8266) and SmallTV Ultra / SDC2 (ESP32-C2) displays, featuring a wire-free two-stage Wi-Fi OTA loader using IRAM Mask ROM routines to bypass stock partition limits without soldering.
  * **[`WLED_Audio_Bridge_LMS`](https://github.com/NicoleXeon/WLED_Audio_Bridge_LMS)** — Headless Python/C++ daemon streaming real-time 16-band FFT audio spectrum bins from Lyrion Music Server to WLED over UDP multicast.
  * **[`WLED_Billboard`](https://github.com/NicoleXeon/WLED_Billboard)** — HTTP/DDP daemon and coordinate engine driving 2D WLED matrices for dynamic alerts, pixel graphics, and system telemetry.

* **Linux Desktop Utilities (C++)**
  * **[`GNOME_Settings_Vault`](https://github.com/NicoleXeon/GNOME_Settings_Vault)** & **[`GNOME_Settings_Transfer`](https://github.com/NicoleXeon/GNOME_Settings_Transfer)** — Tools for backing up, migrating, and syncing `dconf` schemas across Debian workstations.
  * **[`GNOME_Image_Renamer`](https://github.com/NicoleXeon/GNOME_Image_Renamer)** — Lightweight batch metadata and image renaming utility.

* **UAV Avionics & 3D Hardware**
  * **Custom UAV Avionics** — KiCad-designed, ATtiny85-based high-side power switches and constant-current navigation/strobe controllers (`IsoSwitch`, `IsoFade`) for fixed-wing RC and UAV airframes.
  * **Parametric CAD & Hardware Hacks** — Light-isolation matrix grids and functional enclosures ([Thingiverse: 7391918](https://www.thingiverse.com/thing:7391918), Featured Design), plus a minimalist LMS network speaker built from a cheap Maxim amp IC, 40-denier pantyhose, and a pillow ([Thingiverse: 7404600](https://www.thingiverse.com/thing:7404600)).

#### 💻 Stack & Environment

* **Systems & Infrastructure:** Debian & RHEL Linux (kernel tuning, `systemd`), KVM/QEMU, Docker, Kubernetes, Ansible, Terraform, WireGuard, BIND DNS
* **Languages & Embedded:** C, C++, Python, Bash, OpenSCAD · ESP-IDF, PlatformIO, AVR, KiCad, MAVLink, `llama.cpp`

🌐 **Blog:** [www.equalmass.com](https://www.equalmass.com) · 🔒 **Private Repo:** [git.equalmass.com](https://git.equalmass.com)
