# pinchflat for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for pinchflat 2025.6.6,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/kieraneglin/pinchflat
Help / documentation: https://github.com/kieraneglin/pinchflat
Source repository: https://github.com/fe2131-art/tos-pinchflat
Publisher: fe2131-art

## Package contents

The submitted package (`pinchflat-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `pinchflat-fe2131art.lang`, `pinchflat-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-pinchflat#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-pinchflat (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: Pinchflat downloads media from YouTube with yt-dlp (video pages and media files come from youtube.com and Google video servers) and self-updates its bundled yt-dlp on boot and once a day from github.com/yt-dlp. SponsorBlock is contacted only if you enable it in a media profile (disabled by default). Apprise notifications go only to the notification services you configure. RSS podcast feeds, media streams and feed images are served from this NAS to the podcast apps you point at them. YouTube cookies, if you upload any, are sent to YouTube only to download your private playlists. There is no telemetry and no app self-update check. Accounts, settings, cookies and downloaded media stay in the app data folder on this NAS. Plain HTTP, trusted LAN only, never expose it to the internet.

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: Pinchflat downloads media from YouTube with yt-dlp (video pages and media files come from youtube.com and Google video servers) and self-updates its bundled yt-dlp on boot and once a day from github.com/yt-dlp. SponsorBlock is contacted only if you enable it in a media profile (disabled by default). Apprise notifications go only to the notification services you configure. RSS podcast feeds, media streams and feed images are served from this NAS to the podcast apps you point at them. YouTube cookies, if you upload any, are sent to YouTube only to download your private playlists. There is no telemetry and no app self-update check. Accounts, settings, cookies and downloaded media stay in the app data folder on this NAS. Plain HTTP, trusted LAN only, never expose it to the internet.
