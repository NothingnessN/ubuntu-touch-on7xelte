# Ubuntu Touch (Halium 9) for Samsung Galaxy J7 Prime (on7xelte)

**Status: WIP. Not yet tested on a device; it may not boot. Use at your own risk.**

Based on LineageOS 16 / Halium 9. This repo contains no proprietary blobs; they are pulled from the upstream vendor repositories listed in the manifest.

## Build
1. `repo init -u https://github.com/Halium/android -b halium-9.0 --depth=1 && repo sync -c`
2. Copy `local_manifests/on7xelte.xml` to `.repo/local_manifests/`, then run `repo sync -c --no-tags`
3. See NOTES.md for the build and kernel config details.

## Credits
Exynos7870 org (device, kernel, vendor trees), halium-exynos org and its contributors (earlier Halium port, e.g. dopaemon), erfanoabdi, NotKit, the Halium and UBports teams, and the Android 13 base maintainers (Trkzmn and Andevoloperlab).
