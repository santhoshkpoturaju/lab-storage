# USB storage access over SMB

SMB shares are reported as provisioned on the 1 TB USB storage for general
files from phones and laptops. Confirm the live server, share names, paths,
permissions, and connectivity; this guide does not deploy or verify them.
SMB is sufficient for these clients; NFS is not needed.

Use a separate writable share for general files, not an Immich or Nextcloud
data directory. If exposing Immich originals, use a separate **read-only**
share. Copying files to the USB disk is not an independent backup if it is
the only remaining copy.

## Before configuring a share

- The USB disk is reported mounted on `worker01`; confirm which host runs SMB,
  the disk mount, and share paths. The checked-in PVs still use `intelnuc01`.
  A host-level Samba service is one option; it is separate from K3s and Traefik.
- Confirm the actual USB mount, not a directory on the node's root filesystem:
  use `findmnt -M <mount-point>` with the verified mount point. Stop if it
  does not show the expected disk.
- Inspect the reported Immich library at `/usb-storage/immich-library` and
  identify the actual originals directory.
  Immich's storage layout can vary: `library` may hold storage-template-managed
  originals, while other originals or external libraries can be elsewhere.
  Confirm with known photos before choosing a path.
- Share only the intended originals directory, not the entire Immich library:
  the latter can also contain thumbnails and database backups. A filesystem
  share exposes all users' files under its path, regardless of Immich accounts.
- For the originals share, use a dedicated authenticated SMB account and
  **read-only** access. Its Linux account needs permission to traverse parent directories and read the chosen
  files, including future uploads. Review existing ownership and ACLs; do not
  change Immich's ownership or grant broad write access to make SMB work.
- Limit TCP port 445 to the trusted home network or VPN. Do not expose SMB to
  the internet, enable guest access, or enable SMB1. Use a separate backup for
  the originals and Immich database; an SMB share is not a backup.

## Samba configuration outline

For a new Samba setup, install it using the node's distribution instructions.
Create or select the dedicated Linux account and set a Samba password with
`sudo smbpasswd -a <account>`. Keep the password out of the repository. Review
the existing Samba configuration before adding a share such as:

```ini
[immich-originals]
   path = /absolute/path/to/confirmed/originals
   valid users = <account>
   read only = yes
   guest ok = no
```

Replace both placeholders. Preserve existing settings and shares, and check
that no other writable share exposes the same files. Validate the configuration
with `sudo testparm`, then apply it using the service-management instructions
for the node's distribution. Configure the host firewall and network
restrictions before making the service available. Ensure the USB disk is
mounted before the share is used, including after a reboot.

## Test from clients

If an originals share has been configured, connect each device to the trusted
network and test it below. Substitute the actual SMB host and share name;
`worker01.local.dns` and `immich-originals` are examples, not verified SMB
settings. Use the server's LAN IP address
if its hostname does not resolve.

1. **Windows:** In File Explorer, open `\\worker01.local.dns\immich-originals`.
   Sign in with the SMB account, browse to a known original, and open or copy
   it to the PC.
2. **iPhone or iPad:** In Files, choose **Browse > More (...) > Connect to
   Server**, enter `smb://worker01.local.dns`, and sign in as a registered user.
   Open `immich-originals` and view or copy a known original.
3. **Android:** Use a file manager that supports SMB. Add an SMB connection
   to `worker01.local.dns`, sign in, and open or copy a known original. The exact menu
   depends on the app.
4. On each client, try creating a uniquely named disposable test file in the
   share. The server should deny it. If creation succeeds, remove only that
   test file and fix the share configuration before using it. Do not test by
   deleting or modifying an Immich original.

For the separate writable general-files share, connect using its actual name,
copy a disposable test file to it, read it back, and delete that test file.
Repeat on each intended client, and verify that Immich and Nextcloud data are
not reachable through a writable share.

If access fails, check the mount, node name/IP, TCP 445 firewall rules, Samba
service and logs, credentials, and filesystem read/traverse permissions. A
successful login alone does not prove that the share is read-only.

Browsing raw files does not reproduce Immich albums, search, or other database
metadata. Use Immich itself for its managed view and for uploads or changes.
