# galley for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for galley 1.3.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/kevincardwell/galley
Help / documentation: https://github.com/kevincardwell/galley
Source repository: https://github.com/fe2131-art/tos-galley
Publisher: fe2131-art

## Package contents

The submitted package (`galley-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `galley-fe2131art.lang`, `galley-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-galley#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-galley (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: Galley sends no telemetry or analytics and makes no update check. As packaged it contacts outside systems only for things you configure or trigger yourself: sending mail through an SMTP server or a Resend, Postmark, SendGrid or Mailgun account you set up in Admin, and cloning, fetching or pushing a website git repository over https (GitHub or another https host) for a project whose Site tab you connect, using a token you supply. Nothing is sent to the Galley project or this package's publisher. The web UI at http://<NAS>:18995/ is plain HTTP: create the first account, which becomes the administrator, immediately after installing, as anyone who can reach the port could claim it first; there is no public sign-up afterwards (invite-only) and reverse-proxy header sign-in is off. GALLEY_URL is packaged as http://localhost:18995 so sign-in works over plain HTTP; change it to the address people actually use before sending invite or share links. Keep the port on a trusted LAN only and never expose it to the internet.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: Galley sends no telemetry or analytics and makes no update check. As packaged it contacts outside systems only for things you configure or trigger yourself: sending mail through an SMTP server or a Resend, Postmark, SendGrid or Mailgun account you set up in Admin, and cloning, fetching or pushing a website git repository over https (GitHub or another https host) for a project whose Site tab you connect, using a token you supply. Nothing is sent to the Galley project or this package's publisher. The web UI at http://<NAS>:18995/ is plain HTTP: create the first account, which becomes the administrator, immediately after installing, as anyone who can reach the port could claim it first; there is no public sign-up afterwards (invite-only) and reverse-proxy header sign-in is off. GALLEY_URL is packaged as http://localhost:18995 so sign-in works over plain HTTP; change it to the address people actually use before sending invite or share links. Keep the port on a trusted LAN only and never expose it to the internet.
