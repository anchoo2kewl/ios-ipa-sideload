# ios-ipa-sideload

Small macOS command-line helper to re-sign an iOS IPA with an Apple Development
certificate, generate an Xcode-managed development provisioning profile, and
optionally install the signed IPA to a connected iPhone or iPad.

This is intended for personal sideloading of apps you are allowed to install.

## Requirements

- macOS with Xcode installed
- Apple ID added in Xcode Settings
- Apple Development certificate in your keychain
- iPhone/iPad with Developer Mode enabled

## Usage

```bash
bash bin/ios-ipa-sideload \
  --ipa ~/Downloads/App.ipa \
  --bundle-id com.yourname.app \
  --team-id YOURTEAMID \
  --device DEVICE_ID \
  --name "App Name"
```

List devices:

```bash
xcrun devicectl list devices
```

Find your Team ID in Xcode Settings > Accounts > Personal Team.

## Notes

- Free Personal Team profiles usually expire after 7 days.
- The tool removes `PlugIns/*.appex` by default because extensions require
  additional provisioning and capabilities. Pass `--keep-plugins` only if you
  know the extension can be signed with your account.
- If the app shows an untrusted developer prompt, trust the developer under:
  Settings > General > VPN & Device Management.

## Example From This Machine

```bash
bash bin/ios-ipa-sideload \
  --ipa ~/Downloads/Stable_1-4-1.ipa \
  --bundle-id com.anshumanbiswas.nuvio \
  --team-id ZFC95YPAW5 \
  --device D0E05EE1-8456-514C-8254-CB740DE8F169 \
  --name Nuvio \
  --output ~/Downloads/Nuvio-Stable-iPad-signed.ipa
```
