# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.1.5] - 2026-12-04

### Fixed

- **Failed entities shows unknown when Matter Hub doesn't say.** A bridge that doesn't report its failed entities (a stopped bridge, or an older Matter Hub) showed 0 failed entities, which looked like everything was fine. It now shows unknown until Matter Hub reports a number.

## [2.1.4] - 2026-11-22

### Fixed

- **Device details stay current.** When you rename a bridge in Matter Hub or update Matter Hub, the device's name and version change at the next update (within about 30 seconds) instead of after Home Assistant restarts.
- **Controllers shows unknown for a stopped bridge.** Matter Hub doesn't report paired controllers while a bridge is stopped, so the sensor showed 0 even when Apple Home or another controller was paired. It now shows unknown until the bridge runs again.

### Changed

- **Less work every update.** Matter Bridge checks Matter Hub every 30 seconds, and most checks change nothing. Its entities now only write their state when something they show changed.

## [2.1.3] - 2026-11-20

### Fixed

- **Tests are steady on the upcoming Home Assistant 2026.12.** The Reconfigure tests finished before the reload Reconfigure starts had run, which failed now and then against Home Assistant 2026.12's development build. They now wait for it. Nothing changes for you.

## [2.1.2] - 2026-11-20

### Changed

- **Clearer help when Matter Hub refuses the connection.** Upcoming Matter Hub versions refuse requests from other computers until a web login is set. When that happens, setup, Reconfigure and the repair now say to set a username and password in Matter Hub and enter them in Matter Bridge, and the README's Troubleshooting covers it. The Matter Hub app on this Home Assistant is not affected.
- **Ruff 0.17.6.** Linting uses the current Ruff release.

## [2.1.1] - 2026-11-14

### Fixed

- **Tests run on the upcoming Home Assistant again.** The checks against the next Home Assistant release now install what Home Assistant's Supervisor integration needs, so the Matter Hub app tests run there too. Nothing changes for you.

## [2.1.0] - 2026-11-13

### Added

- **Use the Matter Hub app on this Home Assistant.** Matter Hub's Alpha app now has an **Allow local access** option, with an optional **Local API password**, that lets Home Assistant connect. Turn it on, restart the app, then add Matter Bridge with the URL left blank (and the password, if you set one). Matter Bridge finds the app and its port, fills in the user name `hamh` when you give a password, and follows the port if the app is reinstalled. With more than one Matter Hub app installed, setup asks which one. Stable and Testing get the option in a later Matter Hub release.
- **Repairing a setup from before 2.0.0** with the URL left blank reconnects it to the same Matter Hub app, keeping its devices and entities.

### Changed

- **The URL is only needed for Matter Hub in Docker or on another computer.** Setup, Reconfigure and the repair explain both ways, and say what to do when Matter Hub refuses the connection or no app is found.

## [2.0.2] - 2026-11-13

### Fixed

- **Setup no longer sends Matter Hub app users to port 8482.** The Matter Hub app (Stable, Alpha or Testing) only lets Home Assistant's Supervisor connect, and its port is chosen by the Supervisor, so it can't be added by address. Setup, Reconfigure and the repair now say so. Matter Hub in Docker or standalone works as before.
- **A clear message when Matter Hub refuses the connection.** Instead of **Invalid authentication**, setup says Matter Hub refused it and why, and an existing entry no longer asks for a new password when that happens.
- **The address field starts empty**, with an example in the text, instead of an address that doesn't work for the app.

## [2.0.1] - 2026-11-10

### Changed

- **Install from the Marketplace by searching for Matter Bridge.** Home Assistant 2026.11 renames HACS to the Marketplace, so the install steps start by searching the Marketplace. Searching HACS stays for Home Assistant 2026.10 and older, and adding the repository as a custom repository remains the fallback.
- **Ruff 0.17.4.** Linting uses the current Ruff release.

## [2.0.0] - 2026-11-04

This is a major release because the Matter Hub app connection and the Pairing code sensor are gone. Every other entity, and the devices already created for an integration entry, stay.

### Removed

- **The Matter Hub app connection.** Matter Bridge no longer opens a Home Assistant ingress session. Ingress sessions belong to a logged-in user, and creating one from an integration bypassed the app's access model. Enter the Matter Hub address instead. The app uses the host network and port 8482, so on this system that is usually `http://homeassistant.local:8482`, or the IP address of this Home Assistant on that port if the name does not resolve. Docker and standalone installs use the same URL field.
- **Pairing code sensor.** The manual pairing code and the QR payload are no longer an entity state or attribute. Anyone who can read states could have used them to add the bridge to their own controller. Open the code in the Matter Hub web interface; the **Visit** link on the Matter Hub or bridge service opens it.

### Changed

- **An existing app setup asks for a URL instead of failing quietly.** The integration entry is not loaded, and a repair under **Settings → System → Repairs** asks for the address. Submitting it keeps that entry, so the devices, entity names and automations stay. **Reconfigure** does the same.

### Fixed

- **A bridge that was removed and later added again gets its entities back.** Home Assistant drops a bridge service only after three successful updates that leave it out, and an update that cannot reach Matter Hub does not count and does not reset that count.

## [1.2.0] - 2026-10-30

### Changed

- **Matter Hub and its bridges show as services, not devices.** They are software, so they now appear under **Services** on the Matter Bridge page, like other software-only integrations, instead of in the device list. Entity names and IDs, and automations that use them, don't change.

### Fixed

- Set up the Matter Hub and bridge devices in a way that keeps working with Home Assistant 2026.11, where the device details format changes.

## [1.1.1] - 2026-10-30

### Changed

- **Install from the Marketplace.** The README now explains how to install from the Marketplace that replaces HACS in Home Assistant 2026.11, with its own button. The HACS steps stay for Home Assistant 2026.10 and older, and an install you already have moves over by itself.

## [1.1.0] - 2026-10-30

### Added

- **Repair when the Matter Hub app is unavailable:** if the app is stopped or uninstalled, a repair under **Settings → System → Repairs** says so and points to Reconfigure. It goes away once Matter Hub answers again.

### Changed

- **Requires Home Assistant 2026.8 or newer.** 1.0.0 didn't load on 2025.2, and the device registry calls this release uses need 2026.8.
- **Bridges stay put while Matter Hub restarts.** A bridge's device is removed only after Matter Hub has left it out of three updates in a row (about a minute and a half), and never while Matter Hub lists no bridges at all. Before, one update during a restart could delete every bridge device, with its entity history and the areas and names you'd set.
- Bridge devices are linked to the Matter Hub device the way Home Assistant 2026.8 expects, ahead of the old way being removed in 2027.8.
- The README follows the same layout as the other bisman-automations integrations: a button that opens it in HACS, a button that starts setup, and troubleshooting steps for debug logs and diagnostics.
- The changelog no longer keeps an Unreleased section, and the agent notes follow the updated shared release rules.

### Fixed

- LICENSE has the full Apache License 2.0 text, so GitHub and HACS recognize the license.
- Diagnostics also redact the Matter Hub URL. This was added to main after v1.0.0 was tagged, so the published 1.0.0 doesn't include it.

## [1.0.0] - 2026-10-23

### Added

- **Connection**
  - **Matter Hub app:** found automatically on Home Assistant OS and Supervised (stable, alpha and testing channels) and reached through Home Assistant ingress, so no port needs to be opened.
  - **Docker / standalone:** connect to Matter Hub at a URL, with optional username and password.
  - **Reauthentication and reconfigure:** prompts for credentials when Matter Hub starts asking for them; the URL and credentials can be changed later.
- **Devices**
  - **Matter Hub:** status, running bridges, Home Assistant connection, uptime and a Restart all bridges button.
  - **Bridges:** one device per Matter Hub bridge with status, a Running switch, device and controller counts, Commissioned, failed entities and the pairing code.
  - **Actions:** Restart, Refresh devices, Force sync and Open pairing window buttons on every bridge.
  - **Automatic updates:** new bridges appear and deleted bridges are removed without reloading.
- **Project**
  - Diagnostics with pairing codes, fabric IDs and credentials redacted.
  - Tests, Hassfest and HACS validation, and draft releases from CHANGELOG.md.

[2.1.5]: https://github.com/bisman-automations/ha-matter-bridge/compare/v2.1.4...v2.1.5
[2.1.4]: https://github.com/bisman-automations/ha-matter-bridge/compare/v2.1.3...v2.1.4
[2.1.3]: https://github.com/bisman-automations/ha-matter-bridge/compare/v2.1.2...v2.1.3
[2.1.2]: https://github.com/bisman-automations/ha-matter-bridge/compare/v2.1.1...v2.1.2
[2.1.1]: https://github.com/bisman-automations/ha-matter-bridge/compare/v2.1.0...v2.1.1
[2.1.0]: https://github.com/bisman-automations/ha-matter-bridge/compare/v2.0.2...v2.1.0
[2.0.2]: https://github.com/bisman-automations/ha-matter-bridge/compare/v2.0.1...v2.0.2
[2.0.1]: https://github.com/bisman-automations/ha-matter-bridge/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/bisman-automations/ha-matter-bridge/compare/v1.2.0...v2.0.0
[1.2.0]: https://github.com/bisman-automations/ha-matter-bridge/compare/v1.1.1...v1.2.0
[1.1.1]: https://github.com/bisman-automations/ha-matter-bridge/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/bisman-automations/ha-matter-bridge/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/bisman-automations/ha-matter-bridge/releases/tag/v1.0.0
