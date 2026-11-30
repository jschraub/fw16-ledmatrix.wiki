# Getting started on Linux

Download the **[signed v1.0.0 release for Arch/CachyOS x86-64](https://github.com/jschraub/fw16-ledmatrix/releases/tag/v1.0.0)**.
Under **Assets**, save the package (`.pkg.tar.zst`), its `.sig`, `matrix-studio-release.asc`,
and `SHA256SUMS` in one directory. Open a terminal there and inspect the key:

```sh
gpg --show-keys --fingerprint matrix-studio-release.asc
```

Compare the **primary** fingerprint with your trusted copy of the Matrix Studio
release fingerprint: `E690 112A 479B 5E66 E287 1D0B 0BC7 4A50 2CD9 1654`.
If it matches, verify the download:

```sh
gpg --import matrix-studio-release.asc
sha256sum -c SHA256SUMS
gpg --verify fw16-ledmatrix-1.0.0-1042-x86_64.pkg.tar.zst.sig fw16-ledmatrix-1.0.0-1042-x86_64.pkg.tar.zst
```

Continue only if the checksum reports **OK** and GnuPG reports a **Good signature**
from Matrix Studio Release Signing.

If upgrading a running installation, close the desktop and stop its daemon first. If migrating from the Python prototype, follow the [migration guide](https://github.com/jschraub/fw16-ledmatrix/blob/main/docs/MIGRATION.md) before starting Matrix Studio.
On first install, add the verified key to pacman’s separate keyring and trust that fingerprint, then install the package:

```sh
sudo pacman-key --add matrix-studio-release.asc
sudo pacman-key --lsign-key E690112A479B5E66E2871D0B0BC74A502CD91654
sudo pacman -U ./fw16-ledmatrix-1.0.0-1042-x86_64.pkg.tar.zst
```

## Connect your panels

You’ll need a Framework Laptop 16 with one or two LED Matrix modules to see physical output. Without panels, you can still explore layouts on screen. An assistant account is optional.

1. Open **Matrix Studio** from your launcher. If it shows **Daemon disconnected**, choose **Start daemon** when offered. Look for **Connected to daemon**.
2. Open **Workspace → Devices**. Choose **Identify** for a detected module and watch which side shows the outline. With two modules, repeat for the other side.
3. Choose **Assign panels to sides → Refresh assignment candidates**. Match each logical side to the location you just identified. Leave a side unassigned if you aren’t using it. Choose **Save changes**. The numbered USB port name alone doesn’t tell you left from right.

Now try [[Your First Layout]]. Closing the window leaves the daemon running. To start it automatically at future graphical logins, open **Workspace → Configuration → Login startup**, check the current status, and choose **Enable**.
