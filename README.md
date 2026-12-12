# Kompanos AI Companion — downloads

Packaged builds of the Kompanos Companion: your own computer as a private AI provider for
Kompanos. This repository holds releases only; the source lives in the Kompanos repository
(`companion/`). A release `vX.Y.Z` is built on GitHub from Kompanos `X.Y.Z`, only when that
version changes the Companion.

## What the Companion can see

The Companion works the jobs your Kompanos sends it: your chats and notes at every sensitivity
level, on this Mac only. It connects outward to your Kompanos and, for its own updates and model
downloads, to GitHub and Hugging Face; Kompanos never connects to your Mac. Approve a pairing code
only when you see it on your own computer.

## What you need

- A Mac with Apple silicon; other systems come later. Transcription needs macOS 15 or newer.
- Room for one model: 1.6 GB to 15.6 GB to download, needing 2.9 GB to 17.2 GB of memory. Setup
  offers the ones that fit this Mac and downloads nothing before you choose.
- A Kompanos account with the Companion turned on.

## Install

Copy the install line from your own Kompanos, under Settings → AI → Your computer. It is the same
line as this one; paste it into Terminal:

    /bin/sh -c 'set -e; [ "$(uname -m)" = arm64 ] || { echo "The Kompanos Companion needs a Mac with Apple silicon for now." >&2; exit 1; }; d="$(mktemp -d)"; trap "rm -rf \"\$d\"" EXIT; cd "$d"; u=https://github.com/juliusbramers/Kompanos-AI-Companion/releases/latest/download; curl -fsSLO "$u/kompanos-companion-macos-arm64.tar.gz"; curl -fsSL "$u/SHA256SUMS" | grep " kompanos-companion-macos-arm64.tar.gz$" | shasum -a 256 -c -; tar -xzf kompanos-companion-macos-arm64.tar.gz; ./kompanos-companion-*/kompanos-companion install'

The line works like this:

- It checks the download against the checksum published with the release on GitHub
  (`SHA256SUMS`) before anything is unpacked or run, and removes its temporary folder afterwards.
  That catches a damaged download; it trusts GitHub for the rest.
- It puts the program in `~/kompanos-companion`.
- It then runs `setup`: a model choice (nothing is downloaded until you choose), a pairing code
  valid 15 minutes, and the background service that starts the Companion at login.
- A copy fetched with `curl` carries no quarantine mark, so macOS starts it without a dialog.

## Updates and the signing key

After the install the Companion checks every update with its own signing key. Every release
carries a signed update feed: `latest.json` and its Ed25519 signature `latest.json.sig`. The
Companion verifies that signature with the key built into it before it downloads an update, and
refuses an update nobody signed. The key's fingerprint (sha256 of the public key in DER form) is
`337b1ec57e710e8fb07364a7620928ff3efd9ef96dc5ab18a991ae7e0c0a8708`.

The Companion updates itself about once a day; `kompanos-companion update` updates it now (or run
the line again).

The builds are not signed by Apple yet. A copy downloaded in a browser is refused by macOS until
you clear its download mark once:
`xattr -dr com.apple.quarantine ~/Downloads/kompanos-companion-<version>-macos-arm64`.

## Uninstall

Run `kompanos-companion uninstall`, or, when the Companion no longer starts or was only half
installed, this line. It removes the following:

- the background service (`~/Library/LaunchAgents/com.kompanos.companion.plist`);
- the program;
- every downloaded model, the config, the logs and the state, in `~/Library/Application Support/Kompanos Companion/`;
- old browser downloads in `~/Downloads`;
- `~/.config/kompanos-companion/`, from the first Companion;
- the Keychain secrets;
- the `PATH` line.

    /bin/sh -c 'launchctl bootout "gui/$(id -u)/com.kompanos.companion" >/dev/null 2>&1; rm -f "$HOME/Library/LaunchAgents/com.kompanos.companion.plist"; pkill -x kompanos-companion; rm -rf "$HOME/kompanos-companion" "$HOME/kompanos-companion.old" "$HOME/kompanos-companion.new" "$HOME"/.kompanos-companion-update-* "$HOME"/.kompanos-companion-staging-* "$HOME/Library/Application Support/Kompanos Companion" "$HOME/.config/kompanos-companion" "$HOME/Library/Caches/kompanos-mac"; [ -L "$HOME/Downloads" ] || for p in "$HOME"/Downloads/kompanos-companion-*; do [ -L "$p" ] && continue; case "$p" in "$HOME"/Downloads/kompanos-companion-*[![:print:]]*) continue;; esac; if [ -f "$p" ] && printf %s "$p" | grep -Eqx ".*/kompanos-companion-([0-9]{4}\.[0-9]{1,2}\.[0-9]+-)?macos-arm64\.tar\.gz"; then rm -f "$p"; elif [ -d "$p" ] && [ -f "$p/kompanos-companion" ] && [ ! -L "$p/kompanos-companion" ] && printf %s "$p" | grep -Eqx ".*/kompanos-companion-[0-9]{4}\.[0-9]{1,2}\.[0-9]+-macos-arm64"; then rm -rf "$p"; fi; done; for k in kompanos_refresh_token huggingface_token; do security delete-generic-password -s kompanos-companion -a "$k" >/dev/null 2>&1; done; for f in "$HOME/.zprofile" "$HOME/.bash_profile"; do [ -f "$f" ] && sed -i "" "/# Kompanos Companion$/d" "$f"; done; echo "Kompanos Companion removed."'

To end the device's connection, revoke it in Kompanos under Settings → AI → Your computer.

## Problems

Ask the admin of your Kompanos.
