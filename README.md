# tamari for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for tamari 1.7.4,
packaged unmodified from the official upstream Docker image.
Official site: https://tamariapp.com
Help / documentation: https://github.com/alexbates/Tamari
Source repository: https://github.com/fe2131-art/tos-tamari
Publisher: fe2131-art

## Package contents

The submitted package (`tamari-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `tamari-fe2131art.lang`, `tamari-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-tamari#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the GPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-tamari (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: no telemetry, version check or mail server is configured, and the REST API is disabled. External connections happen only when you use a feature that needs one: opening or importing a recipe from the built-in Explore catalogue makes the server fetch that recipe page and photo from the recipe website named in the catalogue, recipe autofill fetches the URL you paste, and barcode scanning sends the scanned code from your browser to api.upcitemdb.com and, as a fallback, world.openfoodfacts.org for a product-name lookup. Accounts, recipes, shopping lists, meal plans and photos stay in the app data folder and are not sent anywhere by this package. Root-start exemption: the container starts as root only so the wrapper can run the database migrations, create the initial account with a random password on first start and fix data folder ownership; the server is then dropped to the unprivileged nobody user (uid 65534) before it serves requests.

## Licence

Upstream licence: GPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: no telemetry, version check or mail server is configured, and the REST API is disabled. External connections happen only when you use a feature that needs one: opening or importing a recipe from the built-in Explore catalogue makes the server fetch that recipe page and photo from the recipe website named in the catalogue, recipe autofill fetches the URL you paste, and barcode scanning sends the scanned code from your browser to api.upcitemdb.com and, as a fallback, world.openfoodfacts.org for a product-name lookup. Accounts, recipes, shopping lists, meal plans and photos stay in the app data folder and are not sent anywhere by this package.
