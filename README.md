# comixed for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for comixed 4.0.1,
packaged unmodified from the official upstream Docker image.
Official site: https://www.comixedproject.org
Help / documentation: https://github.com/comixed/comixed
Source repository: https://github.com/fe2131-art/tos-comixed
Publisher: fe2131-art

## Package contents

The submitted package (`comixed-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `comixed-fe2131art.lang`, `comixed-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-comixed#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the GPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-comixed (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: (1) No telemetry and no update check in this package (verified in the 4.0.1 application.properties and release docs; the only scheduled jobs are local library batch jobs). (2) Metadata scraping: only when an admin installs and configures an optional metadata-scraper plugin (for example the ComicVine adaptor) and starts a scrape; the plugin then sends comic titles and identifiers to that source's API (ComicVine: https://comicvine.gamespot.com) and receives cover and description metadata. No plugin is installed in this package, so no scraping traffic occurs by default. (3) OPDS: the app serves your local library as an OPDS feed to comic reader apps you connect; no comic data leaves the NAS except to readers you configure. (4) No SMTP and no external login provider is configured in this package. Comic files are supplied by you under /library and /imports and never leave the NAS. This package is not affiliated with or endorsed by the ComiXed project.

## Licence

Upstream licence: GPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: (1) No telemetry and no update check in this package (verified in the 4.0.1 application.properties and release docs; the only scheduled jobs are local library batch jobs). (2) Metadata scraping: only when an admin installs and configures an optional metadata-scraper plugin (for example the ComicVine adaptor) and starts a scrape; the plugin then sends comic titles and identifiers to that source's API (ComicVine: https://comicvine.gamespot.com) and receives cover and description metadata. No plugin is installed in this package, so no scraping traffic occurs by default. (3) OPDS: the app serves your local library as an OPDS feed to comic reader apps you connect; no comic data leaves the NAS except to readers you configure. (4) No SMTP and no external login provider is configured in this package. Comic files are supplied by you under /library and /imports and never leave the NAS. This package is not affiliated with or endorsed by the ComiXed project.
