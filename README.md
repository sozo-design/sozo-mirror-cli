# SOZO Mirror

SOZO Mirror copies a client's PII-stripped production database and images to its dev site or to staging, with a guided interface that checks everything before it starts. It runs on your own computer: as a Mac app, or as a command that opens in your browser.

![The Clients page](screenshots/board-light.png)

> This repository holds the released builds only. The source code is private. This page is written in the source repository and published here with every release, so it always matches the version you download.

## What it does

- **Reads production, never changes it.** Personal data is removed on production before anything leaves, and nothing is deleted on the target.
- **Checks first.** Before a copy starts it checks keys, servers, networks and disk space, and tells you what to fix.
- **Guides you.** Pick a client, say what to copy (Magento or WordPress database, Magento or WordPress images), review, and watch it run.
- **Looks after dev servers.** A dev VM it starts is always switched off again.

## Install

**Mac (Apple silicon):** download `sozo-mirror-<version>-macos-arm64.zip` from [Releases](https://github.com/sozo-design/sozo-mirror-cli/releases), unzip it and drag SOZO Mirror to Applications. It is signed and notarised.

**Linux (amd64) or Mac command line:** download the archive for your system, or on Debian and Ubuntu install the `.deb`. Run `sozo-mirror` to open the interface in your browser.

Check your download against the `checksums.txt` file on the same release page.

## First run

SOZO Mirror ships with no client list. You load your own clients file once:

```
sozo-mirror import-clients --dry-run clients.json   # check it, change nothing
sozo-mirror import-clients clients.json             # add the clients
```

or use **Settings > Import clients** in the app. Clients that already exist are left as they are; `--update` replaces them. If a client in the file is invalid, nothing is imported.

Then open **Settings** to add the sites dashboard address, your CoreFinity token and the networks you work from.

## Using it

| Screen | What it is for |
| --- | --- |
| Clients | One card per client. Press Check to see whether a copy is likely to work. |
| Copy | The guided steps: client and target, what to copy, checks, review, run. |
| History | Past copies and how each ended. |
| Settings | Clients, the dashboard address, tokens, allowed networks, updates. |
| Help | The full user guide, inside the app. |

| | |
| --- | --- |
| ![Settings](screenshots/settings-light.png) | ![Checks passing](screenshots/checks-passing-light.png) |
| ![Review before copying](screenshots/review-light.png) | ![A copy running](screenshots/running-light.png) |

## Download a copy

**Download** (in the top bar) saves a PII-stripped copy of a client's live database on your computer as one encrypted file, for example to hand to an agency or to keep as an archive. You choose the client, the databases, a folder and a passphrase (at least 16 characters, never stored). The file is opened with any age-compatible tool (`age -d`). The app deletes it after seven days at most. You can choose a PII-stripped copy (customer, order and quote data is removed before it leaves the live server) or a full backup, which needs the client's name typed to confirm and is recorded in the history. Images are not available yet.

## Command line

```
sozo-mirror                                   open the interface
sozo-mirror import-clients [--update] FILE    load clients
sozo-mirror update [--check]                  look for, and install, a newer version
sozo-mirror vm status|start|stop --host H     control a dev VM
sozo-mirror key status DOMAIN                 is the copy key in place?
sozo-mirror version
```

## Updates

The app can check for a new release (Settings > Updates, or `sozo-mirror update --check`). It is off until you turn it on, and it only contacts GitHub.

It installs an update only when you press **Install** (or run `sozo-mirror update` with the window closed). It downloads the release from this page, checks that SOZO signed it and that the file is the one that was published, and only then replaces itself; if any check fails nothing is changed. The Mac app also checks Apple's signature and notarisation. A copy installed with a package manager is told to update that way instead (`brew upgrade --cask sozo-mirror` on a Mac). Quit and reopen SOZO Mirror after an update.

Screenshots show example clients, not real ones.
