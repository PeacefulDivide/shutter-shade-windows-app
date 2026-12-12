# Shutter Shade: Auto Night Light

<p align="center">
  <img src="screenshots/main_ui.png" alt="Shutter Shade settings window" height="280"/>
  <img src="screenshots/tray.png" alt="Shutter Shade system tray menu" height="140" />
</p>
<p align="center">
  <em>The settings window (Left) and the system tray menu (Right).</em>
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

## The Problem
Windows Night Light reduces eye strain, but it distorts colors in games and creative apps. Turning it off every time you launch a game or open a photo editor, and remembering to turn it back on afterwards, is tedious.

**Shutter Shade** does it for you. Your screens stay warm everywhere, and the filter fades away on its own while an app on your exclusion list is running, then fades back when you close it.

---

## Features

* **Blue light filter on every monitor:** Adjust the strength with a single slider. It also works with HDR turned on.
* **Automatic exclusions:** Pick the games and apps that need accurate colors. While any of them is running the filter fades out, and it fades back in when they close.
* **Find your games for you:** Scan your **Steam** and **Epic Games** libraries for installed games, or add any running app to the exclusion list in one click.
* **Smooth fades:** Changes ease in and out over about a second instead of snapping.
* **Stays put:** The filter comes back after sleep, when your monitors wake, and after a resolution change.
* **Leaves no trace:** Your screen returns to normal colors when you exit, sign out, shut down, or when the app updates.
* **System tray controls:** Turn the filter on or off, open Settings, or exit from the tray.
* **Start with Windows** if you want it to, quietly in the tray. It is off until you turn it on.
* **Dark settings window** that is easy on the eyes at night.

---

## Free and Pro

| Feature | Free | Pro |
|---|:---:|:---:|
| Blue light filter and strength slider | ✅ | ✅ |
| Works on every monitor, including with HDR | ✅ | ✅ |
| Steam and Epic Games library scan | ✅ | ✅ |
| Add running apps to the exclusion list | ✅ | ✅ |
| Tray controls and Start with Windows | ✅ | ✅ |
| Apps on the exclusion list | Up to 5 | Unlimited |

Everything is included for free. The only difference is how many apps you can exclude. Shutter Shade Pro is a one-time purchase through the Microsoft Store.

---

## Private by Design

Shutter Shade has no accounts, no ads and no analytics, and it makes no network requests of its own. To know when to pause the filter, it checks the names of running programs against your exclusion list. That check happens in memory and is never saved or sent anywhere. Your settings stay on your PC.

* [Privacy policy](https://peacefuldivide.github.io/shuttershade-legal/)

---

## Engineering & Architecture

Shutter Shade is a native Win32 C++ application with C++/WinRT for Store features, packaged as MSIX. The source code is not published here.

* **Gamma ramp engine:** Builds a 256-step lookup table per color channel and applies it to each monitor with `SetDeviceGammaRamp`. Red stays at full strength while green and blue are reduced. The slider stops at 50% because Windows rejects ramps that dim a channel much further.
* **Fades that cannot fight each other:** Every change carries a sequence token. A newer request cancels an older fade, and the token check and the GPU write happen under one lock, so a stale frame can never land on screen after a newer state.
* **Driver reset recovery:** Some drivers silently reset the gamma table after sleep, monitor wake or a mode change. A light safety check reads each monitor's current ramp and rewrites only the monitors that lost the filter, allowing for drivers that round the values they report back.
* **Exclusion detection:** A process snapshot every 2 seconds, matched by executable name. Only apps on the list turn the filter off.
* **Game library parsers:** Reads Steam's `libraryfolders.vdf` to find every library folder, and the Epic Games launcher's manifest folder, then picks each game's main executable while skipping installers, crash reporters and redistributables. Scans run on a background thread and hand their results back with `PostMessage`, so the window never freezes.
* **Safe settings storage:** UTF-8 settings in `%LocalAppData%` (inside the app's MSIX container), written to a temporary file and swapped in atomically, so a crash mid-save cannot corrupt them. **OK** saves and **Cancel** restores the last saved settings.
* **Clean shutdown:** Handles `WM_ENDSESSION`, including Restart Manager closing the app for a Store update, so the display is restored before the process ends.
* **Native tray app:** Single instance per user, restores its tray icon when Explorer restarts, and uses a Windows `StartupTask` for opt-in start with Windows.
* **Licensing enforced in behavior:** Pro is checked through `Windows.Services.Store` and feeds a single flag. The last known state is kept when the Store cannot be reached, so a network problem never drops a paying user to the free tier, and the exclusion limit is applied when settings are read, not just in the interface.
* **Modern Windows styling:** Dark title bar through `DwmSetWindowAttribute` (Immersive Dark Mode) and dark controls through `WM_CTLCOLOR` handling.
* **Tested core:** The ramp math, settings file, exclusion limit, game library parsers and license state are covered by unit tests (Google Test).

---

## Get Shutter Shade

* **[Get Shutter Shade from the Microsoft Store](https://apps.microsoft.com/detail/9PMKZ4Q2LMV7?referrer=appbadge&mode=full)**
* Website: [alttabtech.com/shuttershade](https://alttabtech.com/shuttershade)
* Support: [support@alttabtech.com](mailto:support@alttabtech.com)

Shutter Shade is published by **AltTab Technologies LLC** on the Microsoft Store as an MSIX package, with Pro licensing through **Microsoft Store in-app purchases** (`StoreContext`).

---

*Developed by [AltTab Technologies LLC](https://alttabtech.com)*

*Microsoft and the Microsoft Store logo are trademarks of the Microsoft group of companies. Steam is a trademark of Valve Corporation. Epic Games Store is a trademark of Epic Games, Inc. Shutter Shade is not affiliated with or endorsed by these companies.*
