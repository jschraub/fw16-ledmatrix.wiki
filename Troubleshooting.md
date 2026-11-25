# Troubleshooting

**The desktop says “Daemon disconnected.”** Choose **Retry connection**, or **Start daemon** if offered. If you enabled the packaged user service, `systemctl --user status fw16-ledmatrix.service` shows its state. Use the desktop and daemon from the same package. Don’t start a second writer for the same panels.

**The preview works but the panel is blank.** Open **Workspace → Devices**. If the module is detected, identify it, check its assignment, then check that the side isn’t set to sleep and its layout has a source. An unassigned side can show a simulated preview. Don’t remove a module from a running laptop to diagnose it: this interrupted keyboard and touchpad input in testing.

**My layout went back to the old one.** A hardware preview ends after ten seconds; it doesn’t save the draft. Use **Save changes** for settings you want to keep.

**The clock works but my assistant bar is blank.** Check the provider in **Workspace → Integrations**. Look at account usage for quota widgets and session feed health for context/activity widgets. See [[Assistant Integrations]].

**Still stuck?** [Ask in Q&A](https://github.com/jschraub/fw16-ledmatrix/discussions/categories/q-a). For a reproducible bug, [open an issue](https://github.com/jschraub/fw16-ledmatrix/issues/new) with the package version, distribution, panel count, and what you expected versus what appeared. If more detail is useful, choose **Workspace → Diagnostics → Generate redacted report**, review it, then copy it. Don’t post credentials, raw client settings or conversation content.
