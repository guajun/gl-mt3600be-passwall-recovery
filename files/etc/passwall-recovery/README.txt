PassWall offline recovery repository for GL-MT3600BE.

The init service runs before PassWall at boot. It verifies SHA256SUMS, restores
missing user-space packages, restores the compact geo data files, and enables
PassWall. Kernel packages are intentionally not stored because their versions
must match the firmware kernel after a sysupgrade.

Manual checks:
  /etc/init.d/passwall-recovery verify
  /etc/init.d/passwall-recovery recover
