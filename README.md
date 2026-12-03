# Frigate starter for a site Haas box

This repository is a starting point for running [Frigate](https://frigate.video)
on a Linux machine referred to here as the **Haas box**, in place of UniFi
Protect recording. It is written so it can be shared later as a public guide
for moving recordings off a UniFi Protect NVR and onto Frigate. It contains
**no credentials, no stream logins, no host addresses, and no site or client
names**. Put secrets only in a local `.env` file (see `.env.example`).

Frigate is pinned to **0.18.3**, the current stable 0.x release as of
2026-12-04. Sources:

- <https://docs.frigate.video/frigate/updating/>
- <https://github.com/blakeblackshear/frigate/releases/tag/v0.18.3>

## What you get

| Path | Role |
| --- | --- |
| `docker-compose.yml` | Pinned Frigate 0.18.3, tmpfs cache, ports 8971 / 8554 / 8555, NFS volume for `/media/frigate`, `/config` on local disk |
| `config/config.yml` | MQTT off by default, go2rtc restreams, record/snapshot defaults, three starter cameras |
| `.env.example` | Placeholder `FRIGATE_*` variables |
| `CAMERAS.md` | What to enable on each camera |

The starter cameras are:

1. `front_door` — Hanwha PNM-C16013RVQ (four-sensor; sensor 0 is wired up).
2. `anpr` — a dedicated plate camera, with Frigate 0.18 LPR enabled.
3. `pool` — commented out until after a pool-area U7 Outdoor (Wi-Fi AP, not a camera) swap.

## Hard limits

- Do not run these commands against a live UniFi NVR, and do not change
  cameras or other site devices from this guide alone.
- This is a Haas-box procedure. It is **not** for a Home Assistant OS add-on
  host. HAOS add-ons cannot create loop devices or mdadm arrays, and they
  cannot take over host disks the way a bare-metal Docker host can. Run
  Frigate with Docker on ordinary Linux (the Haas box).
- Pull **all** members of a UniFi array together. Leaving the NVR running
  with only some disks removed will stop or degrade Protect recording, and
  can degrade the array.

## Before you pull any drives from the UniFi box

Do this on the UniFi OS / Protect UI (not from this repository):

1. **Label every drive** with its bay order and serial number. Photograph
   the bays. UniFi arrays are mdadm RAID; members are not interchangeable
   without the others.
2. **Export or back up Protect settings** if you still need the NVR
   configuration, camera list, or user settings.
3. **If you need the old footage**, plan the salvage step below *before*
   any wipe. Once you wipe, the `.ubv` files are gone.
4. **Shut the UniFi box down cleanly** from UniFi OS. Do not yank the
   disks from a running NVR if you can avoid it.
5. Remember: **Protect stops recording as soon as its recording drives
   are removed** (and it will already have stopped if you powered the
   box down).
6. Prefer **direct SATA** (or the Haas box's native drive bays) over a
   USB dock. USB bridges can hide serials, change device naming, and
   sometimes break mdadm assembly.

## 1. Fit the drives in the Haas box

1. Pull **all** array drives together, with the labels from above.
2. Fit them on direct SATA in a remembered order.
3. Power on the Haas box and log in as a user who can use `sudo`.

## 2. Identify the array (read-only)

UniFi Protect NVRs (UNVR / UNVR Pro / similar "Pro Max" recorders, and
UDM-class appliances that store Protect footage locally) typically use:

- GPT disks with several small system partitions and one large data
  partition (often the last one, commonly number 5, with a gap in the
  partition numbers).
- **mdadm metadata version 1.2** on that data partition.
- RAID1 for two data disks, RAID5 (or RAID1) for more, formatted **ext4**.
- Footage under a path such as `/srv/unifi-protect/video` or
  `/.srv/unifi-protect/video` (sometimes under `/volume1`).

Always confirm on the *actual* disks; do not assume the partition number
or the RAID level.

```bash
cat /proc/mdstat
lsblk -o NAME,SIZE,TYPE,FSTYPE,UUID,SERIAL,MODEL,LABEL,MOUNTPOINT
# For each candidate disk and data partition, for example /dev/sdX and /dev/sdX5:
sudo mdadm --examine /dev/sdX5
sudo blkid /dev/sdX /dev/sdX5
```

**Confirm every device by serial number** against the labels you made
before you unplugged them. Kernel names (`sdX`, `nvme0n1`) can change.

## 3. Assemble read-only first

**Warning: auto-assembly.** On a typical Linux desktop or server, udev plus
mdadm may assemble a newly attached UniFi array automatically, often
read-write. That can journal the filesystem or dirty a RAID superblock
you wanted to keep pristine. Before you attach the disks, you can reduce
the chance of a writeable auto-assembly:

```bash
# Optional, temporary: stop mdadm from auto-assembling anything unexpected.
# Review /etc/mdadm/mdadm.conf first. Do not copy a foreign ARRAY line
# into this file until you have examined the disks.
sudo systemctl stop mdmonitor.service 2>/dev/null || true
```

Then attach the disks and assemble **read-only**:

```bash
# If udev already assembled an array, put it read-only and do not write to it:
#   cat /proc/mdstat
#   sudo mdadm --readonly /dev/mdX
#   sudo umount -l /dev/mdX   # only if it was mounted

sudo mdadm --assemble --readonly --scan
# Or, explicitly (safer when more than one array might be visible):
# sudo mdadm --assemble --readonly /dev/md/protect-data /dev/sdX5 /dev/sdY5

sudo mkdir -p /mnt/protect-ro
sudo mount -o ro /dev/mdX /mnt/protect-ro
ls /mnt/protect-ro
# Look for .srv/unifi-protect/video or srv/unifi-protect/video
```

If `mdadm --assemble --readonly --scan` finds nothing, run
`mdadm --examine` on each partition until you have the data members, then
assemble those devices explicitly.

## 4. Optional: salvage old Protect footage

UniFi Protect stores rotating segments as proprietary `.ubv` files. To
remux them to ordinary MP4 (no transcode), use
[petergeneric/unifi-protect-remux](https://github.com/petergeneric/unifi-protect-remux).

Keep the mount **read-only**. Copy or remux *off* the array, to a
different disk on the Haas box:

```bash
# Find rotating video files (paths vary; search rather than assuming one):
sudo find /mnt/protect-ro -type d -name video -print
sudo find /mnt/protect-ro -type f -name '*_0_rotating_*.ubv' | head

# After installing remux from the project's releases:
mkdir -p "$HOME/protect-salvage"
remux --output-folder "$HOME/protect-salvage" /mnt/protect-ro/path/to/*.ubv
```

The tool writes MP4. Keep the original `.ubv` files if the footage might
be needed later; MP4s can be remade from `.ubv`, but not the other way
around.

When you are finished, unmount the read-only copy:

```bash
sudo umount /mnt/protect-ro
sudo mdadm --stop /dev/mdX
```

## 5. Choose a path for the disks

### Path A — keep the existing array (read-write)

Only if you want to keep the current mdadm array and ext4 filesystem,
and you have already salvaged anything you need (or you are sure you do
not need the old footage).

```bash
sudo mdadm --assemble /dev/mdX /dev/sdX5 /dev/sdY5
sudo mkdir -p /mnt/storage
sudo mount /dev/mdX /mnt/storage
sudo mkdir -p /mnt/storage/frigate /mnt/storage/share
```

Path A keeps Protect's old files next to new Frigate recordings unless
you move them. It also puts Frigate and any NAS share on **one**
filesystem, so a full share can starve Frigate (see "Free space" below).
Prefer Path B if this box will also serve a NAS share.

Add the array to `/etc/mdadm/mdadm.conf`, run `sudo update-initramfs -u`
if this host uses initramfs, and add an `/etc/fstab` line by UUID with
`nofail` as in Path B.

### Path B — Haas procedure: wipe and rebuild

**DANGER: these steps destroy every partition, RAID superblock and byte
of Protect footage on the named disks. There is no undo. Confirm serial
numbers twice. Do not run this against the wrong disk.**

The intended result is a clean RAID1 (two data disks) or a single disk,
with **two ext4 partitions**:

- `frigate` — recordings only, exported over NFS, mounted in the Frigate
  container as `/media/frigate`.
- `nas` — a separate share for Samba and/or NFS. Frigate never mounts
  this filesystem, so its retention cannot delete NAS files.

A RAID1 of whole disks plus LVM (or a partitioned md device) can also
give you those two filesystems. The commands below use a partitioned
RAID1 of two disks, which matches a typical two-bay setup. For a single
disk, skip the `mdadm --create` step and partition that disk instead.

#### B1. Identify, then stop the old array

```bash
cat /proc/mdstat
lsblk -o NAME,SIZE,TYPE,FSTYPE,UUID,SERIAL,MODEL,LABEL,MOUNTPOINT
sudo mdadm --examine /dev/sdX5   # every old member
sudo blkid

# Confirm by serial. Then unmount if anything auto-mounted:
sudo umount /mnt/protect-ro /mnt/storage 2>/dev/null || true
sudo mdadm --stop /dev/mdX       # every old array (data and any small system arrays)
```

#### B2. Erase RAID metadata and partition tables

```bash
# Repeat for every old member partition, then the whole disk.
sudo mdadm --zero-superblock /dev/sdX5
sudo mdadm --zero-superblock /dev/sdY5
sudo wipefs -a /dev/sdX5
sudo wipefs -a /dev/sdY5
sudo wipefs -a /dev/sdX
sudo wipefs -a /dev/sdY

# DANGER: zap the GPT and all partitions.
sudo sgdisk -Z /dev/sdX
sudo sgdisk -Z /dev/sdY
```

#### B3. Optional: new RAID1, then two partitions

```bash
# Whole-disk RAID1 with UniFi-like metadata 1.2.
# --force is not used here on purpose. If mdadm refuses, stop and re-read
# the examine output rather than overriding it.
sudo mdadm --create /dev/md/haas-data \
  --level=1 --raid-devices=2 \
  --metadata=1.2 \
  --name=haas-data \
  /dev/sdX /dev/sdY

# Wait until /proc/mdstat is idle enough to partition (a resync may still run).
cat /proc/mdstat

# Two GPT partitions on the array: frigate (first half) and nas (rest).
# Adjust sizes to taste. Example: 70% recordings, remainder NAS.
sudo sgdisk -n 1:0:+70G -t 1:8300 -c 1:frigate /dev/md/haas-data
sudo sgdisk -n 2:0:0     -t 2:8300 -c 2:nas     /dev/md/haas-data
sudo udevadm settle

# Partition nodes are typically /dev/md/haas-datap1 and ...p2, or
# /dev/mdXp1 /dev/mdXp2. Check with lsblk.
lsblk /dev/md/haas-data
```

#### B4. Filesystems, mdadm.conf, fstab

```bash
sudo mkfs.ext4 -L frigate /dev/md/haas-datap1
sudo mkfs.ext4 -L nas     /dev/md/haas-datap2

# Persist the array. Review the ARRAY line before appending it.
sudo mdadm --detail --scan
sudo mkdir -p /etc/mdadm
echo "DEVICE partitions" | sudo tee -a /etc/mdadm/mdadm.conf
sudo mdadm --detail --scan | sudo tee -a /etc/mdadm/mdadm.conf
# If this host uses an initramfs (most bare-metal Debian/Ubuntu boxes):
sudo update-initramfs -u

sudo mkdir -p /mnt/frigate /mnt/nas
# Use the UUIDs from blkid, not kernel names.
sudo blkid /dev/md/haas-datap1 /dev/md/haas-datap2
```

Add to `/etc/fstab` (UUID values are examples of the *form* only):

```fstab
UUID=replace-with-frigate-uuid  /mnt/frigate  ext4  defaults,nofail  0  2
UUID=replace-with-nas-uuid      /mnt/nas      ext4  defaults,nofail  0  2
```

```bash
sudo mount -a
sudo mkdir -p /mnt/frigate/frigate /mnt/nas/share
# Frigate's container user is root in the official image; loosen if you
# run the container as a non-root user.
sudo chown -R root:root /mnt/frigate /mnt/nas
sudo chmod 755 /mnt/frigate /mnt/nas
```

#### B5. Export the frigate filesystem over NFS

Keep `/config` and the Frigate SQLite database on the Haas box's **local**
disk (`./config` in this repo). Only recordings go over NFS.

`/etc/exports` (adjust the client network; do not commit a real one):

```exports
/mnt/frigate  haas-clients.example.invalid(rw,sync,no_subtree_check,no_root_squash)
```

`no_root_squash` is required if the official Frigate container writes as
root. Tighten this if you drop privileges.

```bash
sudo exportfs -ra
sudo systemctl enable --now nfs-server
```

Mount it on the Haas box itself with a **hard** NFS mount and `nofail`,
then either bind that path into Docker or use the NFS volume already
defined in `docker-compose.yml`.

Host `/etc/fstab` (preferred if you want the mount visible on the host):

```fstab
frigate-nfs.example.invalid:/mnt/frigate  /mnt/frigate-nfs  nfs  defaults,hard,timeo=600,retrans=2,_netdev,nofail,nfsvers=4  0  0
```

Then in `docker-compose.yml` bind `/mnt/frigate-nfs:/media/frigate` and
comment out the `frigate_media` named volume. The committed compose file
uses a Docker NFS volume instead; pick one method, not both.

#### B6. Share the nas filesystem

Samba example (`/etc/samba/smb.conf` fragment):

```ini
[share]
   path = /mnt/nas/share
   browseable = yes
   read only = no
   guest ok = no
   valid users = nasuser
```

You can also export `/mnt/nas` over NFS in the same way as the frigate
export, on a different path. Use a dedicated share user. Do not put
passwords in this repository.

## 6. Start Frigate

```bash
cd /opt/haas-frigate   # or wherever you cloned this repo
cp .env.example .env
# Edit .env: RTSP user, password, and camera hostnames.
mkdir -p config
# config/config.yml is already in git; leave it on local disk.

docker compose pull
docker compose up -d
docker compose logs -f frigate
```

On first start Frigate prints a generated **admin** password in the
logs. Copy it and sign in on port **8971**. Change it immediately. That
password is not the same thing as `FRIGATE_RTSP_PASSWORD`.

If Intel QSV/VAAPI or a Coral TPU is present, uncomment the matching
`devices:` lines in `docker-compose.yml` and, for VAAPI, `ffmpeg.hwaccel_args`.

## 7. Adding cameras

See [CAMERAS.md](CAMERAS.md). Use a dedicated RTSP user on each camera,
and a substream for `detect`. After a config change:

```bash
docker compose restart frigate
```

or reload from the Frigate UI when it offers that.

## Free space, retention, and why two filesystems

Frigate records under `/media/frigate/recordings` and writes snapshots
under `/media/frigate/clips`. When free space on **that filesystem** is
low, Frigate deletes its oldest recordings to recover space. It does not
walk a sibling folder, and it does not know about a NAS share.

If Frigate and the NAS share share one filesystem, a full share will
make Frigate start deleting recordings (or fail to record). That is why
this Haas procedure uses **two partitions**. Project quotas on one
filesystem can also cap the share, but a separate partition is simpler.

Retention in `config/config.yml` is a second, time-based limit
(continuous 7 days, alerts/detections 30 days). Time-based cleanup and
low-space cleanup are independent.

## Reboot check

A real reboot is the only complete test of `mdadm.conf`, initramfs and
`fstab`. After a reboot you should see the array in `/proc/mdstat`, both
partitions mounted, and the NFS export active. If you cannot reboot
during a change window, this is a weaker stand-in:

```bash
sudo umount /mnt/frigate /mnt/nas
sudo mdadm --stop /dev/md/haas-data
sudo mdadm --assemble --scan
sudo mount -a
df -h /mnt/frigate /mnt/nas
```

Then start Frigate again and check its storage figures in the UI or via
the authenticated API.

## Checklist

- [ ] All UniFi array drives labelled (bay + serial) and pulled together
- [ ] UniFi box shut down cleanly; Protect is no longer recording
- [ ] Drives on direct SATA, not a USB dock
- [ ] Array identified with `mdadm --examine` and serials confirmed
- [ ] Assembled **read-only** first; old footage salvaged if needed
- [ ] Either Path A (kept array) or Path B (wiped, two new filesystems)
- [ ] `mdadm.conf` saved and `update-initramfs -u` run when applicable
- [ ] `/etc/fstab` uses UUIDs and `nofail`
- [ ] `/config` is on local disk; `/media/frigate` is the frigate NFS export
- [ ] NAS share is on the other filesystem
- [ ] `.env` is filled in and **not** committed
- [ ] `docker compose up -d` and the admin password taken from the logs
- [ ] Cameras added per `CAMERAS.md`

## Lab verification

A simulated run of this procedure was performed on a development Linux
box (kernel 6.12.113+, container-like, 4 Dec 2026, Australia/Melbourne
time), **not** on a home Home Assistant server and **not** against any
live UniFi NVR or camera. Loop image files were used instead of physical
disks. Each step is PASS or FAIL:

| Step | Result |
| --- | --- |
| Loop devices, GPT, `partx`, ext4 mount | **PASS.** Two 2 GiB loop images, UniFi-like GPT (small p1–p3 plus a large p5), fake Protect tree at `.srv/unifi-protect/video`, read-only remount of p5. `partx -a` was required because udev was not running. Loop devices have no serial numbers; identity was the backing file. |
| mdadm RAID1 (metadata 1.2), assemble, `--stop`, `--zero-superblock` | **FAIL.** The `md` driver is not in this kernel (`/proc/mdstat` absent, no `/lib/modules`, `modprobe md_mod` fails). A normal Haas box must confirm these steps. The README auto-assembly warning still applies on ordinary Linux. |
| Wipe (`wipefs -a`, `sgdisk -Z`) and two new ext4 partitions (`frigate`, `nas`) | **PASS**, as a **single-disk fallback** (RAID1 skipped). UUID `fstab` with `nofail`. |
| `update-initramfs -u` | **FAIL / not applicable** on this box (no initramfs tooling). Do this on the Haas box. |
| Reboot | **Not possible** here. **PASS** for the stand-in: unmount, then `mount -a` against the lab fstab; both partitions remounted. |
| Kernel `nfs-server` (`nfsd`) | **FAIL.** `mount -t nfsd` is an unknown filesystem type. |
| NFS export of the frigate partition, hard mount, nofail, into Frigate as `/media/frigate` | **PASS** using userspace **nfs-ganesha** and a hard NFSv4 mount on loopback. The first attempt **stalled** on `ls`/`touch` (hard mount hung) while Ganesha stayed in NFSv4 grace. After restarting Ganesha with `Graceless = true`, writes succeeded and were visible on the underlying ext4. Use `Graceless` or wait for grace to lift on a new NFS server. |
| `/config` and the Frigate DB on local disk | **PASS.** `frigate.db` stayed in the local config directory, not on the recordings NFS volume. |
| Frigate records a test stream onto that NFS mount | **PASS.** Frigate 0.18.3 (`ghcr.io/blakeblackshear/frigate:0.18.3`). `/api/stats` showed `/media/frigate/recordings` as `nfs4` (868 MiB total, ~807 MiB free). Segments landed under `recordings/<UTC date>/<hour>/lab/`. A go2rtc `ffmpeg:testsrc` URL did not work (ffmpeg treated it as a filename); a short looping H.264 file was used as the lab source instead. No further NFS write stalls were seen in the Frigate logs after grace was disabled. |
| Retention / cleanup | **PASS** for time-based retention. With `expire_interval: 1` (minute) and `continuous.days: 0.002` (~2.9 minutes), the five oldest segments were deleted and newer segments continued to appear. Low-disk cleanup was not forced (the 868 MiB filesystem never filled). |
| NAS share on the other partition, read/write while Frigate records | **PASS** with a second Docker container bind-mounted to the nas filesystem. A canary file on the nas partition survived Frigate's retention pass; Frigate did not delete or modify it. A Samba daemon was started, but this kernel has no `cifs` client filesystem, so a CIFS mount of the share could not be tested. |
| Optional iSCSI (LIO / `targetcli`) | **FAIL.** `target_core_mod` and device-mapper are not in this kernel. |
| Home Assistant OS add-on | **Not tested** (SBLH was left alone). The same class of limit applies: HAOS add-ons do not get host `mdadm` or loop control, and this is the wrong place to build the array. Run Frigate with Docker on ordinary Linux (the Haas box). |

Nothing in this lab was done to a live UniFi appliance or camera.
