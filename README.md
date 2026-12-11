# magicmirror for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for magicmirror 2.38.0,
packaged unmodified from the official upstream Docker image.
Official site: https://magicmirror.builders
Help / documentation: https://docs.magicmirror.builders
Source repository: https://github.com/fe2131-art/tos-magicmirror
Publisher: fe2131-art

## Package contents

The submitted package (`magicmirror-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `magicmirror-fe2131art.lang`, `magicmirror-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-magicmirror#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-magicmirror (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: the default modules fetch data from the internet - the calendar module downloads the configured calendar feeds (by default a US holidays feed from ics.calendarlabs.com), the weather module queries the Open-Meteo weather API (api.open-meteo.com) with the configured coordinates, the newsfeed module downloads the configured RSS feeds (by default the New York Times feed from rss.nytimes.com), and the update notification module checks the git remotes of installed modules for updates; modules you add may contact other services. Root-start exemption: the entrypoint wrapper must hand the config and modules folders in the app data folder to the image's node user (1000) so the seeded config.js can be written, then drops to user 1000 with setpriv for MagicMirror itself

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: the default modules fetch data from the internet - the calendar module downloads the configured calendar feeds (by default a US holidays feed from ics.calendarlabs.com), the weather module queries the Open-Meteo weather API (api.open-meteo.com) with the configured coordinates, the newsfeed module downloads the configured RSS feeds (by default the New York Times feed from rss.nytimes.com), and the update notification module checks the git remotes of installed modules for updates; modules you add may contact other services.
