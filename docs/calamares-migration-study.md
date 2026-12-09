# Calamares migration study

## Scope

Replace the Anaconda installer with Calamares while preserving cubelinux's
offline image deployment, ext4 target, update origin, and first-boot account
setup. Keep the ISO small by excluding unused packages and recording both the
final ISO size and the embedded image payload size. This branch is Calamares-only;
it does not keep a parallel Anaconda installer.

## Previous installer behavior

The previous installer image used Fedora 44 bootc and Anaconda GTK. Account
creation and manual partitioning were hidden, and a patch restricted disk
selection to one target. Anaconda Kickstart deployed the embedded cubelinux OCI
image with `bootc install to-filesystem`, skipped the update-origin fetch check,
and removed the installed `/` fstab entry because it is incompatible with the
bootc composefs overlay root.

The Calamares installer embeds the same OCI payload. It imports that payload
into Podman storage and runs its bootc installer in a privileged container with
networking disabled, while retaining the published image reference as the
installed system's update origin.

## Implementation status

The Containerfile installs Calamares and its Wayland session. The ISO boots the
Calamares launcher by default, and the Anaconda packages, patches, branding,
Kickstart files, and system startup configuration have been removed. Calamares
queues partitioning, mounting, bootc deployment, fstab generation and cleanup,
bootc finalization, and unmounting. The install and finalization jobs run from
the embedded image payload without network access.

The maintained partition profile creates an EFI System Partition and one ext4
`CUBE_ROOT` partition for whole-disk installation. Account creation remains
in Plasma Setup on first boot. The installer has been built, installed, and
booted by the maintainer; repeatable ISO and VM acceptance is still needed.

## Feasibility

Calamares is packaged in Fedora 44 as a Qt 6 installer framework. Its partition
view supports whole-disk installation and manual partitioning, while its module
system separates user-facing views from installation jobs.

Calamares does not provide a bootc installer module. Its `shellprocess` job can
run commands in the live environment. A helper script is sufficient for the
current flow; a custom module would be appropriate if structured partition
data, richer error reporting, or progress updates become necessary.

`bootc install to-filesystem` is designed for an external installer to create
and mount the filesystem layout, then hand the mounted root to bootc. The bootc
install step owns bootloader and deployment setup, so Calamares's generic
bootloader job should not install a second loader.

## Acceptance work

1. Boot the generic ISO and confirm the Calamares window launches in the Wayland
   session.
2. Verify the Erase disk flow creates the intended ext4 root layout and rejects
   unsupported installation choices before disk jobs run.
3. Install from the embedded OCI payload with networking disabled. Confirm the
   mounted root and boot specifications are passed to `bootc install
   to-filesystem`, and the registry reference remains the update origin.
4. Confirm the generated fstab has no composefs root entry and Plasma Setup
   starts after installation.
5. Validate UEFI boot, supported disk configurations, and that the installer
   never formats a disk other than the selected target.
6. Recheck the Calamares dependency set, preserve the offline payload, and
   record the resulting ISO and payload sizes.

## Main risks

- Calamares needs a working graphical session, launcher, and autologin setup in
  the live ISO.
- Partition selections and device IDs must map correctly to the
  `bootc install to-filesystem` arguments.
- Confirm bootc installs the expected UEFI boot files. Keep Calamares's generic
  bootloader job disabled to avoid installing a second loader.
- Long bootc jobs do not provide machine-readable byte or layer progress, so
  Calamares must show useful status and failure output.
- Test one disk, multiple visible disks, supported firmware modes, and first
  boot. The flow must not format a non-selected disk.

## References

- [Fedora Calamares package](https://packages.fedoraproject.org/pkgs/calamares/calamares/)
- [Calamares user guide](https://calamares.io/docs/users-guide/)
- [Calamares partition guide](https://calamares.io/docs/partitions/)
- [Calamares module documentation](https://github.com/calamares/calamares/blob/calamares/src/modules/README.md)
- [Calamares shellprocess configuration](https://github.com/calamares/calamares/blob/calamares/src/modules/shellprocess/shellprocess.conf)
- [bootc `to-filesystem` manual](https://bootc.dev/bootc/man/bootc-install-to-filesystem.8.html)
- [bootc installation guide](https://bootc.dev/bootc/bootc-installation.7.html)
- [bootc install mount manual](https://bootc.dev/bootc/man/bootc-install-mount.8.html)
