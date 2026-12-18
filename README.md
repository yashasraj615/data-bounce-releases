# Data Bounce · releases

Official builds of **Data Bounce** (formerly Peer Transfer): direct, encrypted, resumable file
transfer and chat between your Windows PC and Android phone. No accounts, no cloud copies.

**Download the latest version from [Releases](../../releases/latest).**

| File                          | For                                     |
|-------------------------------|-----------------------------------------|
| `DataBounce-Setup-X.Y.Z.exe`  | Windows 10 and 11 (64-bit)              |
| `DataBounce-X.Y.Z.apk`        | Android 10 or newer                     |
| `SHA256SUMS.txt`              | SHA-256 of each file                    |
| `SHA256SUMS.txt.sig`          | Ed25519 signature of that list (base64) |

Every build is made on the developer's own PC and uploaded here. This repository holds no source
code and runs no builds.

## Installing

- **Windows:** run the `.exe`. If Windows shows *Windows protected your PC*, choose *More info*,
  then *Run anyway*. Installed copies update themselves from Settings › Updates.
- **Android:** open the `.apk` and allow your browser or files app to install apps when asked.
  Later versions install over it from Settings › Updates; your pairings and chats stay.

## Coming from Peer Transfer

Data Bounce is the same app under a new name. To move from Peer Transfer 1.3.0 or older, install
the new `.exe` or `.apk` over it: your identity, pairings, chats and settings come with you. From
1.3.1 on, Data Bounce updates itself from Settings › Updates.

## Checking a download

Windows (PowerShell):

```
Get-FileHash .\DataBounce-Setup-X.Y.Z.exe -Algorithm SHA256
```

Compare the result with the line for that file in `SHA256SUMS.txt`.

The list itself is signed. The apps check the signature with this public key before installing an
update, and you can check it the same way:

```
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEAMzHSRDYxIMfExlhqJGOut6qWwqIZOApP+fQaMWELZHg=
-----END PUBLIC KEY-----
```

With OpenSSL 3 (after decoding the base64 signature to `SHA256SUMS.txt.sig.bin`):

```
openssl pkeyutl -verify -pubin -inkey data-bounce-update.pub -rawin -in SHA256SUMS.txt -sigfile SHA256SUMS.txt.sig.bin
```

Android APKs are all signed with the same release certificate (SHA-256 begins `76577a8c39da0c7a`);
Android refuses to update the app with an APK signed by anyone else.
