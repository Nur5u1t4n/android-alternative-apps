# Android Alternative Apps

A practical, bilingual directory of Android apps and alternatives.

The catalog covers open-source, free, freemium, and commercial apps. It focuses on what an app actually does, its licensing and pricing, Android compatibility, privacy and permissions, update channels, and practical trade-offs.

- **English:** this repository root
- **Русский:** [ru/README.md](ru/README.md)

## Principles

- Link to primary sources: developer websites, Google Play, F-Droid, source repositories, and official release pages.
- Distinguish app license from price, and distinguish an app's license from the licenses of bundled services, extensions, or downloadable models.
- Do not assume that open source automatically means safe or that popularity means quality.
- Make Android-specific constraints visible: Android/API support, Google Mobile Services (GMS) dependency, Google account requirements, permissions, data practices, ads, in-app purchases, and APK provenance.
- Record uncertainty instead of guessing. Mark unverified details as **Needs verification**.
- Keep English and Russian documentation synchronized.

## Catalog structure

| # | Category | Document |
|---:|---|---|
| 01 | App stores and APK management | [01-app-stores-and-apk-management](categories/01-app-stores-and-apk-management.md) |
| 02 | Browsers | [02-browsers](categories/02-browsers.md) |
| 03 | File managers | [03-file-managers](categories/03-file-managers.md) |
| 04 | System utilities and interface customization | [04-system-utilities-and-customization](categories/04-system-utilities-and-customization.md) |
| 05 | Security, privacy and password managers | [05-security-privacy-and-password-managers](categories/05-security-privacy-and-password-managers.md) |
| 06 | Communication, messengers and social networks | [06-communication-and-social](categories/06-communication-and-social.md) |
| 07 | Music and video | [07-music-and-video](categories/07-music-and-video.md) |
| 08 | Camera and image editing | [08-camera-and-image-editing](categories/08-camera-and-image-editing.md) |
| 09 | Productivity, notes and tasks | [09-productivity-notes-and-tasks](categories/09-productivity-notes-and-tasks.md) |
| 10 | Office and document readers | [10-office-and-document-readers](categories/10-office-and-document-readers.md) |
| 11 | Maps, navigation and travel | [11-maps-navigation-and-travel](categories/11-maps-navigation-and-travel.md) |
| 12 | Networking, VPN and remote access | [12-networking-vpn-and-remote-access](categories/12-networking-vpn-and-remote-access.md) |
| 13 | Development and power-user tools | [13-development-and-power-user-tools](categories/13-development-and-power-user-tools.md) |
| 14 | Backup and synchronization | [14-backup-and-synchronization](categories/14-backup-and-synchronization.md) |
| 15 | Health and fitness | [15-health-and-fitness](categories/15-health-and-fitness.md) |
| 16 | Education | [16-education](categories/16-education.md) |
| 17 | Games | [17-games](categories/17-games.md) |

## App entry format

Each app entry should cover:

- Purpose and key features
- Official website and distribution links (Google Play, F-Droid, GitHub, or other verified upstream)
- License and pricing as separate fields
- Android version / API compatibility and architecture constraints, when relevant
- Ads, in-app purchases, and subscription model
- Permissions and publicly documented data practices
- GMS / Google account dependency and known limitations without GMS
- APK source, signing, and update channel where relevant
- Maintenance and release activity
- Practical pros, cons, and notable alternatives

See [the entry template](templates/software-entry.md) and [contribution guide](CONTRIBUTING.md).

## Important distinctions

- **F-Droid** is an app distribution platform with its own repository ecosystem and inclusion policy.
- **Aurora Store** is an alternative client for accessing the Google Play catalog; it is not an independent app catalog.
- **Obtainium** tracks releases from sources selected by the user; it is not a conventional centralized app store.
- A listing in a store does not replace checking the developer, package identity, signing, permissions, and privacy documentation.

## Research and quality

See [Research Log](RESEARCH_LOG.md) for source-checking notes and [TODO](TODO.md) for planned work.

## Disclaimer

This is an independent research directory, not an app store, security audit, or endorsement. App behavior, pricing, availability, permissions, and Android compatibility can change. Verify important details with the developer and distribution source before installing.
