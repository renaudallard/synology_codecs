# Synology Codecs — HEVC/AAC for DSM 7

Drop-in replacement SPK packages that restore **HEVC, H.264, and AAC** codec support removed from Synology's Advanced Media Extensions (AME) starting with v4.0 in DSM 7.2.2.

## Why

Synology silently removed HEVC/AVC decoding and encoding from AME 4.0. The official Surveillance Video Extension only provides basic H.264. This project builds two SPK packages from scratch that bring full codec support back.

## Packages

| SPK file | Replaces | What it covers |
|----------|----------|----------------|
| `CodecPack-{arch}-99.0.0-9999.spk` | Advanced Media Extensions | Media Server, Synology Photos (thumbnails, optional H.264 copies of HEVC videos), Video Station, CLI transcoding |
| `SurveillanceVideoExtension-{arch}-99.0.0-9999.spk` | Surveillance Video Extension | Surveillance Station H.265 camera streams |

Both packages are built for **x86_64** (Intel/AMD) and **aarch64** (ARM64: rtd1296, rtd1619b, armada37xx).

## How it works

**FFmpeg built from source** — The build script compiles FFmpeg 7.1.3 and all codec libraries from their official upstream repositories as a fully static binary. No pre-built third-party binaries are used. Cross-compilation is supported in both directions (x86_64 host building aarch64, or vice versa).

**Surveillance Station libraries** — Surveillance Station does not run an ffmpeg binary. Its daemons link directly against the FFmpeg 3.3 shared libraries (`libavcodec.so.57`, `libavformat.so.57`, ...) shipped by the SVE package. The build script compiles FFmpeg 3.3.9 with its native H.264, HEVC and AAC decoders and lame for MP3, and installs these libraries in the SVE package. They are built with Synology's DSM 7.0 GPL toolchain (glibc 2.26), downloaded from Synology's site, so they load on any DSM 7 system. This toolchain only runs on x86_64, so the SVE package can only be built on an x86_64 host.

Included codecs:

| Library | Version | Codec |
|---------|---------|-------|
| [x264](https://code.videolan.org/videolan/x264) | stable | H.264 video |
| [x265](https://bitbucket.org/multicoreware/x265_git) | 4.1 | H.265/HEVC video |
| [fdk-aac](https://github.com/mstorsjo/fdk-aac) | 2.0.3 | AAC audio |
| [libvpx](https://chromium.googlesource.com/webm/libvpx) | 1.16.0 | VP8/VP9 video |
| [opus](https://github.com/xiph/opus) | 1.6 | Opus audio |
| [lame](https://lame.sourceforge.io) | 3.100 | MP3 audio |
| [libaom](https://aomedia.googlesource.com/aom) | 3.13.1 | AV1 video |
| [libvorbis](https://github.com/xiph/vorbis) | 1.3.7 | Vorbis audio |
| [libogg](https://github.com/xiph/ogg) | 1.3.6 | Ogg container (for libvorbis) |

For x86_64 targets, [nasm](https://www.nasm.us) 2.16.03 is also built from source as an assembler for the build.

**ImageMagick built from source** — The official package installs ImageMagick's `convert` and `identify` under `pack/usr/bin/`. Without them, photo thumbnails (HEIC included) were reported to fail on DSM 7.2.1. The build script compiles ImageMagick 6 (Q8, like the official one) with the libraries below as static `convert` and `identify` binaries. Their configuration is built in, so they need no files on the NAS.

| Library | Version | Format |
|---------|---------|--------|
| [ImageMagick 6](https://github.com/ImageMagick/ImageMagick6) | 6.9.13-60 | `convert`, `identify` |
| [libheif](https://github.com/strukturag/libheif) | 1.23.7 | HEIC/HEIF images |
| [libde265](https://github.com/strukturag/libde265) | 1.1.3 | HEVC decoding for HEIC |
| [libjpeg-turbo](https://github.com/libjpeg-turbo/libjpeg-turbo) | 3.2.1 | JPEG images |
| [libpng](https://github.com/pnggroup/libpng) | 1.6.59 | PNG images |
| [zlib](https://github.com/madler/zlib) | 1.3.2 | PNG compression |

**License library patch** — The build script downloads the official AME 3.1.0-3005 SPK, decrypts it (Synology uses an XChaCha20-Poly1305 encrypted archive format), extracts `libsynoame-license.so`, and patches five license-check functions to unconditionally return true.

x86_64 patches (`B8 01 00 00 00 C3` = `mov eax, 1; ret` after `endbr64`):

| Function | File offset |
|----------|-------------|
| `IsValidStatus` | `0x9144` |
| `ValidateLicense` | `0x9234` |
| `CheckLicense` | `0x9614` |
| `CheckOfflineLicense` | `0x9804` |
| `SLIsXA` | `0xbe74` |

aarch64 patches (`20 00 80 52 C0 03 5F D6` = `mov w0, #1; ret`):

| Function | File offset |
|----------|-------------|
| `IsValidStatus` | `0x74c4` |
| `ValidateLicense` | `0x75f0` |
| `CheckLicense` | `0x7a10` |
| `CheckOfflineLicense` | `0x7c00` |
| `SLIsXA` | `0xa220` |

Both the original and patched checksums are verified during the build.

**Activation files** — Pre-filled `activation.conf` and `offline_license.json` are bundled and copied into place at install time.

## Supported NAS platforms

| Architecture | Synology platforms | Example models |
|-------------|-------------------|----------------|
| x86_64 | All Intel/AMD | DS920+, DS1621+, DS723+, RS1221+ |
| aarch64 | rtd1296, rtd1619b, armada37xx | DS220j, DS420j, DS124, DS223, DS423, DS119j |

## Requirements

### Debian / Ubuntu

```sh
sudo apt update
sudo apt install build-essential git curl xz-utils file cmake autoconf automake libtool \
    pkg-config python3 python3-pysodium python3-msgpack

# Cross-compilation (optional):
# Building aarch64 targets on an x86_64 host:
sudo apt install gcc-aarch64-linux-gnu g++-aarch64-linux-gnu
# Building x86_64 targets on an aarch64 host:
sudo apt install gcc-x86-64-linux-gnu g++-x86-64-linux-gnu
```

### Fedora / RHEL / CentOS / Rocky / Alma

```sh
sudo dnf group install "Development Tools"
sudo dnf install git curl xz file cmake autoconf automake libtool \
    pkg-config python3 python3-pysodium python3-msgpack

# Cross-compilation (optional, Fedora only):
sudo dnf install gcc-aarch64-linux-gnu gcc-c++-aarch64-linux-gnu
```

Note: RHEL and its rebuilds do not package `python3-pysodium`. Enable [EPEL](https://docs.fedoraproject.org/en-US/epel/), install `libsodium` and `python3-pip` instead, then run `pip3 install --user pysodium`.

### Arch Linux / Manjaro

```sh
sudo pacman -S base-devel git curl xz file cmake autoconf automake libtool \
    python python-msgpack
```

Note: `python-pysodium` is in the [AUR](https://aur.archlinux.org/packages/python-pysodium), install it with your AUR helper (e.g., `yay -S python-pysodium`).

### openSUSE

```sh
sudo zypper install -t pattern devel_basis
sudo zypper install git curl xz file cmake autoconf automake libtool \
    pkg-config python3 python3-pip python3-msgpack libsodium-devel
pip3 install --user --break-system-packages pysodium
```

Note: openSUSE does not package `pysodium`, so it must be installed via pip.

### Alpine Linux

```sh
sudo apk add build-base bash tar gcompat git curl xz cmake autoconf automake libtool \
    pkgconf python3 py3-pip py3-msgpack libsodium-dev
pip3 install --user --break-system-packages pysodium
```

Note: `py3-pysodium` is not in Alpine repos, so `pysodium` must be installed via pip. `bash` and GNU `tar` are needed because `build.sh` is a bash script and BusyBox `tar` lacks `--owner` and `--mode`. `gcompat` is needed because the Synology toolchain used for the SVE package is linked against glibc.

## Build

```sh
git clone https://github.com/renaudallard/synology_codecs.git
cd synology_codecs

# Build for host architecture (auto-detected)
./build.sh

# Build for a specific architecture
./build.sh --arch x86_64
./build.sh --arch aarch64

# Build for both architectures
./build.sh --arch all
```

The script will:

1. Download AME 3.1.0-3005 from Synology's CDN (tries multiple mirrors automatically)
2. Decrypt the encrypted SPK, extract `libsynoame-license.so` (MD5 verified) and the other proprietary libraries and config files
3. Apply the five binary patches to `libsynoame-license.so` (MD5 verified again)
4. Clone and compile all codec libraries and FFmpeg from source as a static binary, then the image libraries and ImageMagick as static `convert` and `identify` binaries
5. Package the CodecPack SPK in `out/`
6. On an x86_64 host only: download SVE 1.0.0-0015 and extract its proprietary libraries and config files, download the Synology DSM 7.0 toolchain, build the FFmpeg 3.3 shared libraries for Surveillance Station and package the SVE SPK in `out/`

Source repos and downloads are cached in `build/cache/` so subsequent builds are fast. Per-architecture build artifacts are kept in separate directories (`build/x86_64/`, `build/aarch64/`).

If the AME or SVE download fails (e.g., Synology removes the file from their CDN), you can manually download the SPK and place it in `build/cache/`:

```sh
# AME for x86_64:
cp CodecPack-x86_64-3.1.0-3005.spk build/cache/

# AME for aarch64:
cp CodecPack-rtd1296-3.1.0-3005.spk build/cache/

# SVE for x86_64:
cp SurveillanceVideoExtension-x86_64-1.0.0-0015.spk build/cache/

# SVE for aarch64:
cp SurveillanceVideoExtension-armv8-1.0.0-0015.spk build/cache/
```

## Install

Copy the SPK files to your NAS (e.g. via `scp`) and install via SSH:

```sh
# Uninstall the official Advanced Media Extensions if present
sudo synopkg uninstall CodecPack

# Install the replacement CodecPack
sudo synopkg install /path/to/CodecPack-*.spk

# If you use Surveillance Station, also install the SVE replacement
# (this replaces the official one in place)
sudo synopkg install /path/to/SurveillanceVideoExtension-*.spk
```

Both packages are file-only (`startable="no"`) and become active immediately after installation. No need to start them manually.

If the installer cannot write activation files, it will print a one-line `sudo` command to run via SSH.

Builds made before December 2026 took their file modes from the umask of the build machine. Built under a restrictive umask such as 077, the installed files can only be read by the package user, and Video Station asks to install AME. Rebuild and reinstall the package, or fix the installed files:

```sh
sudo chmod -R u+rwX,go+rX,go-w /var/packages/CodecPack/target/
sudo chmod -R u+rwX,go+rX,go-w /var/packages/SurveillanceVideoExtension/target/
```

## Verify

SSH into the NAS and check that HEVC is available:

```sh
# CodecPack — should show libx265
/var/packages/CodecPack/target/pack/bin/ffmpeg41 -encoders 2>/dev/null | grep hevc

# CodecPack — should list HEIC with read support (r)
/var/packages/CodecPack/target/usr/bin/convert -list format | grep HEIC

# SVE — Surveillance Station should use the SVE libraries
readlink /var/packages/SurveillanceStation/target/lib/ffmpeg
ls /var/packages/SurveillanceVideoExtension/target/lib/ffmpeg33-for-surveillance/
```

Then test with your apps:
- **Media Server** — play an HEVC video via DLNA
- **Synology Photos** — check that HEVC videos and HEIC photos get thumbnails. Photos never transcodes during playback, so browser playback of HEVC videos needs a browser that decodes HEVC or an H.264 copy (made by the mobile app, Image Assistant, or the optional job below)
- **Surveillance Station** — add an H.265 camera stream

## HEVC videos in Synology Photos

DSM makes an H.264 copy (`SYNOPHOTO_FILM_M.mp4`) of the videos it indexes for Photos, so browsers that cannot decode a video can still play it. For HEVC videos that are not Live Photos it skips the copy on purpose and writes `SYNOPHOTO_FILM.fail` instead, with or without a codec pack. The Photos web player then plays those videos only in browsers that decode HEVC.

CodecPack includes an optional script, `bin/hevc-convert`, that gets these copies made anyway. For each video under `/volume*/photo` and `/volume*/homes/*/Photos` that has a `SYNOPHOTO_FILM.fail` and an HEVC codec, it blanks the codec in the video's `SYNOINDEX_MEDIA_INFO` cache and queues the video again with DSM's `synomkflv -a`. DSM's own `synoflvconv` then converts the video with CodecPack's ffmpeg and registers the copy with Photos, whose player uses it instead of the original. The script never modifies or deletes videos. DSM keeps the edited cache until the video changes, so each video is queued once (again only if the file changes), and other DSM services that read this cache then see no codec for it.

Nothing runs it by default, since DSM only lets Synology packages schedule jobs. To run it, create a task in **Control Panel > Task Scheduler > Create > Scheduled Task > User-defined script** with user `root`, a daily schedule (or hourly, to get copies of new videos sooner) and this command:

```sh
/var/packages/CodecPack/target/bin/hevc-convert
```

Disable or delete the task to stop it. The script does not depend on the rest of this package version, so with an older CodecPack build installed you can also run `src/codecpack/package/bin/hevc-convert` from a checkout of this repository, as root. The script only queues the videos and returns. DSM converts them in the background, with its own settings (H.264 1280x720 at 15 fps in testing on DSM 7.4.1) and in software, so expect it to take a while per video on low-end models. Each queued video is logged:

```sh
sudo grep hevc-convert /var/log/messages
```

## Project structure

```
.
├── build.sh                        # Main build script
└── src/
    ├── codecpack/                   # CodecPack SPK sources
    │   ├── INFO                     # Package metadata (arch set at build time)
    │   ├── conf/
    │   │   ├── privilege            # Run-as config (scripts run as the package user)
    │   │   └── resource             # Package resource config (empty)
    │   ├── scripts/
    │   │   ├── common               # Shared variables and SetPackStatus helper
    │   │   ├── postinst             # Copies activation files, sets pack status
    │   │   ├── postuninst           # Cleans up status conf and download cache
    │   │   ├── start-stop-status    # Always reports running
    │   │   └── ...                  # Other lifecycle scripts (exit 0)
    │   └── package/
    │       ├── activation/          # activation.conf, offline_license.json
    │       ├── bin/                 # synocodectool (stub), hevc-convert, symlinks to pack/bin/
    │       ├── etc/                 # settings.conf, logrotate, syslog-ng and synocrond configs (placed by build from official AME)
    │       ├── pack/                # HAS_* markers, INFO, bin/ with ffmpeg and ffprobe, usr/bin/ with ImageMagick (placed by build)
    │       ├── usr/bin/             # synoame-bin-check-license, synoame-bin-request-codec (stubs), symlinks to pack/usr/bin/
    │       └── usr/lib/             # patched .so + additional libsynoame-*.so (placed by build)
    └── sve/                         # SurveillanceVideoExtension SPK sources
        ├── INFO
        ├── conf/
        │   ├── privilege            # Run-as config (scripts run as the package user)
        │   └── resource             # Package resource config (empty)
        ├── scripts/
        │   ├── common               # Shared variables and SetPackStatus helper
        │   ├── pkg_activation       # Codec activation (calls the synocodectool stub)
        │   ├── preinst              # Sources pkg_activation for codec activation
        │   ├── postinst             # Sets pack status to up_to_date
        │   ├── preupgrade           # Sources pkg_activation for codec activation
        │   ├── preuninst            # Saves pack INFO for post-uninstall cleanup
        │   ├── postuninst           # Cleans up status conf and download cache
        │   ├── start-stop-status    # Always reports running
        │   └── ...
        └── package/
            ├── bin/                 # synocodectool (stub)
            ├── etc/                 # settings.conf, logrotate and syslog-ng configs (placed by build from official SVE)
            ├── pack/                # HAS_H264 marker, INFO, FFmpeg 3.3 libraries (placed by build)
            ├── lib/                 # symlink to pack/lib/ffmpeg33-for-surveillance
            └── usr/lib/             # libsynosvsext-*.so (placed by build from official SVE)
```

## Why no pre-built downloads?

Pre-built SPK packages cannot be distributed for two reasons:

1. **Patched Synology proprietary library** — The CodecPack SPK contains a modified `libsynoame-license.so` (Synology's property) with license checks patched out. Distributing this modified binary would mean redistributing proprietary Synology code.

2. **FFmpeg GPL + nonfree license conflict** — FFmpeg is built with `--enable-gpl` (required by x264/x265) and `--enable-nonfree` (required by fdk-aac). The Fraunhofer FDK AAC license is GPL-incompatible, which makes the resulting binary non-redistributable under the GPL.

Building locally from source avoids both issues. The build script automates the entire process — you only need a compiler and standard build tools.

## Notes

- Package version `99.0.0` ensures Package Center treats it as newer than any official release
- Both packages use `startable="no"` since they provide files only (no daemon)
- Both packages use `silent_install/upgrade/uninstall="yes"` matching official behavior
- Both packages run all scripts as the `package` user (no root privileges required), allowing installation on unmodified DSM 7.x without Synology code-signing
- The aarch64 SPK covers all ARM64 Synology platforms (rtd1296, rtd1619b, armada37xx) — the `libsynoame-license.so` is identical across all three
- The SPK decryption keys are public knowledge, extracted from `libsynocodesign.so` by the [SynoXtract](https://github.com/prt1999/SynoXtract) and [synodecrypt](https://github.com/synacktiv/synodecrypt) projects
- FFmpeg, ImageMagick and all their libraries are compiled from source. The only pre-built binaries come from Synology: the GPL toolchain used for the SVE libraries and the proprietary files taken from the official SPKs

## License

This project is provided as-is for personal use. FFmpeg is licensed under LGPL/GPL (this build uses GPL due to x264/x265). fdk-aac is under a Fraunhofer FDK AAC license. The patched Synology library remains the property of Synology Inc.
