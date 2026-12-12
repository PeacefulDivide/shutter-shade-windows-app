# Shutter Shade: Auto Night Light 

<p align="center">
  <img src="screenshots/main_ui.png" alt="Night Light Manager UI" height="280"/>
  <img src="screenshots/tray.png" alt="System Tray Menu" height="140" />
</p>
<p align="center">
  <em>The primary configuration interface (Left) and system tray integration (Right).</em>
</p>

<p align="center">
  <a href="https://apps.microsoft.com/detail/9PMKZ4Q2LMV7?referrer=appbadge&mode=full">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://get.microsoft.com/images/en-us%20light.svg">
      <img src="https://get.microsoft.com/images/en-us%20dark.svg" width="200" alt="Get Shutter Shade from Microsoft"/>
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://www.microsoft.com/">
    <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-lightgrey?style=for-the-badge&logo=windows" alt="Platform"/>
  </a>
</p>

---

##  The Problem
Many gamers and creative professionals use the native Windows "Night Light" feature to reduce eye strain, but it frequently distorts colors in games or creative apps. Manually toggling system color temperatures every time you launch an application is tedious and disruptive. 

**Shutter Shade** automates this workflow, detecting your apps and games on the fly to manage display gamma ramps seamlessly without manual intervention.

---

##  Exclusive Pro Features

* **Multi-Store Game Discovery:** Automated library scanning for **Steam** (via `libraryfolders.vdf` parsing) and **Epic Games Store** (via Manifest index parsing).
* **Live-App Detection:** Instant "Add Running App" functionality utilizing Win32 process snapshots.
* **Immersive Dark Theme:** Custom `WM_CTLCOLOR` implementation for a cohesive charcoal/white UI tailored for late-night environments.
* **Smooth Gamma Transitions:** Non-linear interpolation between color states to eliminate visual "popping" when switching apps.
* **Waterfall UX:** A modernized two-pane selection layout with double-click shortcuts and multi-select handling.

---

##  Engineering & Architecture

Shutter Shade is engineered for peak performance and deep operating system integration using native Win32/C++ paradigms:

* **Robust Shell API Integration:** Utilizes `SHGetKnownFolderPath` and `SHCreateDirectoryExW` for secure path resolution, storing user data in protected local application data folders (`%LocalAppData%`) in compliance with modern Windows standards.
* **Automated Game Parsers:** Bypasses manual file browsing by directly reading and structuring registry lookups and launcher manifest metadata.
* **Throttled Configuration I/O ("Postal Delivery" Model):** To maximize SSD longevity and eliminate file-handle race conditions, configuration files are only committed to disk upon mouse release (`TB_ENDTRACK`), while GPU gamma ramp updates execute in real-time.
* **Asynchronous Threading:** Heavy file-system recursion and game library scanning are offloaded to detached background threads (`std::thread`), utilizing `PostMessage` to keep the main UI thread completely responsive and free of ghosting or hangs.
* **Graphics & Hardware Safety:** Generates 256-step WORD gamma LUT arrays backed by a strict `VerifyGammaRamp` validation check to prevent hardware-level display flickering or driver resets.
* **Modern Windows Styling:** Forces system title bars to dark mode via `DwmSetWindowAttribute` (Immersive Dark Mode) and custom subclassing for static controls.

---

##  Get Shutter Shade

* **[Get Shutter Shade from the Microsoft Store](https://apps.microsoft.com/detail/9PMKZ4Q2LMV7?referrer=appbadge&mode=full)**
* Website: [alttabtech.com/shuttershade](https://alttabtech.com/shuttershade)
* Support: [support@alttabtech.com](mailto:support@alttabtech.com)

Shutter Shade is published by **AltTab Technologies LLC** on the Microsoft Store as an MSIX package, with Pro licensing through **Microsoft Store in-app purchases** (`StoreContext`).

---

*Developed by [AltTab Technologies LLC](https://alttabtech.com)*

*Microsoft and the Microsoft Store logo are trademarks of the Microsoft group of companies. Steam is a trademark of Valve Corporation. Epic Games Store is a trademark of Epic Games, Inc. Shutter Shade is not affiliated with or endorsed by these companies.*