# Getting started on Linux

You’ll need a Framework Laptop 16 with one or two LED Matrix modules to see physical output. Without panels, you can still explore layouts on screen. An assistant account is optional.

## Install and connect

1. Check the [Linux package guide](https://github.com/jschraub/fw16-ledmatrix/blob/main/docs/PACKAGING.md) for the available Arch/CachyOS x86-64 package and verification steps. Once verified, install the downloaded file with `sudo pacman -U ./<package-filename>`, substituting the actual filename. If you previously ran the Python prototype, follow the [migration guide](https://github.com/jschraub/fw16-ledmatrix/blob/main/docs/MIGRATION.md) first.
2. Open **Matrix Studio** from your launcher. If it shows **Daemon disconnected**, choose **Start daemon** when offered. Look for **Connected to daemon**.
3. Open **Workspace → Devices**. Choose **Identify** for a detected module and watch which side shows the outline. With two modules, repeat for the other side.
4. Choose **Assign panels to sides → Refresh assignment candidates**. Match each logical side to the location you just identified. Leave a side unassigned if you aren’t using it. Choose **Save changes**. The numbered USB port name alone doesn’t tell you left from right.

Now try [[Your First Layout]]. Closing the window leaves the daemon running. To start it automatically at future graphical logins, open **Workspace → Configuration → Login startup**, check the current status, and choose **Enable**.
