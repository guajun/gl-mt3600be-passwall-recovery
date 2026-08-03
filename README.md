# GL-MT3600BE PassWall recovery

This repository backs up the small custom recovery layer used to keep PassWall
available after a GL.iNet firmware sysupgrade. It is not a PassWall fork and it
does not modify PassWall or Xray source code.

## What the service does

At boot, `passwall-recovery`:

1. verifies the offline payload against `SHA256SUMS`;
2. installs missing PassWall user-space packages from that payload;
3. installs firmware-matched netfilter modules from the GL.iNet package feed;
4. restores the Xray geo data and symlinks;
5. enables PassWall and starts it only when recovery changed the installation.

Kernel packages are intentionally not stored offline. Their versions must match
the kernel in the newly installed firmware.

## Files on the router

```text
/etc/init.d/passwall-recovery
/etc/passwall-recovery/
/etc/rc.d/S98passwall-recovery -> ../init.d/passwall-recovery
```

The entries in [`sysupgrade.conf.snippet`](sysupgrade.conf.snippet) preserve the
recovery layer and the local PassWall configuration during sysupgrade.

## Offline payload

The IPK and Geo files are third-party binary artifacts and are deliberately not
committed. [`offline-repository/SHA256SUMS`](offline-repository/SHA256SUMS)
records the exact payload currently installed on the router, so it can be
audited or reconstructed without putting binaries in Git history.

The expected layout is:

```text
/etc/passwall-recovery/
|-- README.txt
|-- SHA256SUMS
|-- data/
|   |-- geoip-only-cn-private.dat
|   `-- geosite.dat
`-- packages/
    `-- *.ipk
```

Manual verification and recovery:

```sh
/etc/init.d/passwall-recovery verify
/etc/init.d/passwall-recovery recover
```

## Restoring the custom layer

1. Restore the offline payload to `/etc/passwall-recovery` and verify it with
   `sha256sum -c SHA256SUMS` from that directory.
2. Copy [`files/etc/init.d/passwall-recovery`](files/etc/init.d/passwall-recovery)
   to `/etc/init.d/passwall-recovery` and set mode `0755`.
3. Append only the missing lines from `sysupgrade.conf.snippet` to
   `/etc/sysupgrade.conf`.
4. Run `/etc/init.d/passwall-recovery enable`, then
   `/etc/init.d/passwall-recovery recover`.

This repository intentionally excludes `/etc/config/passwall`, subscription
data, node credentials, SSH keys, databases, logs, and router backups. The
`.gitignore` also blocks the common paths and file types for those values.
