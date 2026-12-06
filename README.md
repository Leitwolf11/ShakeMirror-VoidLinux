<!--
SPDX-FileCopyrightText: 2026 ShakeWM's Contributors
SPDX-License-Identifier: BSD-2-Clause OR ISC
-->

# ShakeMirror-VoidLinux

Signed Void Linux XBPS repository mirror (`x86_64` and `aarch64`) for [ShakeWM](https://github.com/Leitwolf11/ShakeWM).

## Setup

Add the repository configuration:

```bash
echo "repository=https://leitwolf11.github.io/ShakeMirror-VoidLinux" | sudo tee /etc/xbps.d/99-shakewm.conf
sudo xbps-install -S shakewm
```

When prompted by `xbps-install`, verify the repository RSA fingerprint matches:

```text
a6:b0:7e:7c:1b:64:57:d8:59:77:0f:83:ab:d9:98:89
```
