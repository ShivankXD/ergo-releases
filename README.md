# Ergo

Ergo is a web browser for Windows. It is built on Ergium, a browser engine
written from scratch: the pages, the browser's own window and its built-in
pages are all drawn by that engine, with no other engine or web view inside.
This repository holds Ergo's releases; it has no source code.

**Ergo is an early beta.** Many sites still look wrong or do not work. Use
it to try Ergo out, not as your only browser.

## What works

- Tabs, bookmarks, history, find in page, zoom (remembered per site),
  search from the address bar
- Downloads that can be paused and resumed
- Settings, light and dark looks, start page themes and wallpapers
- PDF viewing, and marking up and filling in PDFs
- Audio and video in pages, and pages shown full screen
- Extensions (Manifest V3): from Ergo's own small store, or by their Chrome
  Web Store link
- Several windows at once on one profile

## What does not work yet

- Many large sites still render wrongly or not at all.
- All sites share one process in this version. Do not sign in to accounts
  that matter.
- Some extensions, and no sync.
- Windows 10 and 11, 64-bit only.

## Install

1. Open the [latest release](https://github.com/ShivankXD/ergo-releases/releases/latest)
   and download `Ergo-Setup-x64.exe`.
2. Run it. Ergo installs for your Windows user only, in
   `%LOCALAPPDATA%\Programs\Ergo`, without asking for administrator rights,
   and adds itself to the Start menu.

Each release also has a portable zip: unpack it and run `Ergo.exe`. Nothing
is installed, and the portable copy does not update itself.

Setup is not signed with a code-signing certificate yet, so Windows
SmartScreen may warn about an unknown publisher. Each release page lists the
SHA-256 of its files (and a `SHA256SUMS` file); check a download in PowerShell
with `Get-FileHash .\Ergo-Setup-x64.exe -Algorithm SHA256` and compare.

To remove Ergo: Settings > Apps > Installed apps > Ergo > Uninstall. It
asks whether to also remove your Ergo data (history, bookmarks, settings).

## Updates

Ergo updates itself, the way most browsers do: you install it once and do
not run Setup again.

**If you have 0.2.5 or older:** those versions cannot find updates (a fault,
mended in 0.2.6). Run the newest Setup once; your data stays.

**If your Ergo no longer opens:** 0.2.4 to 0.2.6 closed at every start with an
extension that has a button (mended in 0.2.7). Run the newest Setup once; your
data stays.

- Shortly after it starts and then every six hours, an installed Ergo asks
  this repository for the latest release's `update.json`. The request names
  the browser and its version, as every visit to a page does. It carries no
  cookie and no identifier.
- `update.json` is signed (ECDSA P-256), and Ergo checks the signature with
  a key built into it before it reads anything. It takes only a version
  newer than the one it runs, downloads the update from this repository's
  releases, and uses it only if its size and SHA-256 are the signed ones.
- The new version is unpacked beside the running one. When it is ready, an
  "Updated - Restart" button appears in the bar; Ergo also switches to it by
  itself the next time it starts. If a new version fails to start twice,
  Ergo goes back to the one before.

To turn automatic updates off: the menu > About Ergo > "Install updates
automatically: Turn off". "Check now" is on the same page.

## Privacy

Ergo sends no telemetry: no usage statistics, no crash reports, no
identifiers. On its own, Ergo makes only three requests, with no cookie and no
identifier in them. Two go to this repository, from an installed Ergo with
automatic updates on:

- the update check above, and
- a small signed note (`live.json`) that the start page may show, such as a
  seasonal greeting. It is data only, checked with the same key as updates,
  and can be turned off in Settings.

The third is the ad blocker's list, EasyList, from `easylist.to`, every few
days while you browse (from 0.2.8 on). With the blocker turned off for all
sites in Settings it is not fetched.

Nothing else is fetched unless you open it. The portable copy, and an
installed copy with updates turned off, do not make the first two.

## Licences of bundled software

Ergo's interface and its own pages are set in Inter 4.1 by The Inter Project
Authors, bundled under the SIL Open Font License 1.1. The licence text is in
[`licences/Inter-LICENSE.txt`](licences/Inter-LICENSE.txt) and in every
download.
