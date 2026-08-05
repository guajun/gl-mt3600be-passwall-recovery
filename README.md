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

## One-line installation

Run this as `root` on a GL-MT3600BE. Git and SSH agent forwarding are not
required:

```sh
uclient-fetch -qO- https://raw.githubusercontent.com/guajun/gl-mt3600be-passwall-recovery/v1.0.0/installer.sh | sh
```

The versioned installer verifies the router model and package architecture,
checks the release archive against a pinned SHA-256 digest, rejects unsafe
archive entries, and verifies every offline payload file before installation.
It preserves the old recovery directory until PassWall recovery succeeds and
rolls back that directory if installation fails.

To test only the download and verification path:

```sh
uclient-fetch -qO- https://raw.githubusercontent.com/guajun/gl-mt3600be-passwall-recovery/v1.0.0/installer.sh | sh -s -- --verify-only
```

## Files on the router

```text
/etc/init.d/passwall-recovery
/etc/passwall-recovery/
/etc/rc.d/S98passwall-recovery -> ../init.d/passwall-recovery
```

The entries in [`sysupgrade.conf.snippet`](sysupgrade.conf.snippet) preserve the
recovery layer and the local PassWall configuration during sysupgrade.

## Offline payload

The IPK and Geo files are third-party binary artifacts. They are published in
the versioned GitHub Release archive rather than committed to Git history.
[`offline-repository/SHA256SUMS`](offline-repository/SHA256SUMS) records the
exact payload currently installed on the router so it can be audited.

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

## Manual restoration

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
