# Rebuilding the image with the Image Builder (branch ppe-nss)

Each CI build also produces an OpenWrt Image Builder (`CONFIG_IB=y`,
standalone: it contains every package the build compiled, because the pinned
feeds are not in any online repository). The build artifact holds:

| File | What |
|---|---|
| `*-imagebuilder-*.tar.zst` | Image Builder for qualcommax/ipq807x |
| `*arcadyan_aw1000.manifest` | packages installed in the image (`name - version`) |
| `lumenwrt-files.tar.gz` | the `files/` rootfs overlay (not part of any package) |

The same image is the manifest's packages plus the overlay:

```sh
mkdir ib && tar -C ib --strip-components=1 -xf lumenwrt-imagebuilder-*.tar.zst
mkdir overlay && tar -C overlay -xzf lumenwrt-files.tar.gz
PKGS=$(sed 's/ - .*//' *arcadyan_aw1000.manifest | tr '\n' ' ')
make -C ib image PROFILE=arcadyan_aw1000 PACKAGES="$PKGS" FILES="$PWD/overlay"
```

Default packages of the profile that the manifest doesn't list must be
removed with `-name` in `PACKAGES` (compare with `make -C ib info`).

To add packages (e.g. a noarch `.apk` built outside the tree), put the `.apk`
into `ib/packages/` and add its name to `PACKAGES`; the Image Builder indexes
and signs that directory with its own local key. Kernel modules cannot be
added this way unless they were built by the same CI run (vermagic).
Package files must be owned by root: build them with the Image Builder's own
`apk mkpkg` under its own fakeroot,
`STAGING_DIR_HOST=$PWD/ib/staging_dir/host ib/staging_dir/host/bin/fakeroot ib/staging_dir/host/bin/apk mkpkg ...`
(the host's fakeroot can't preload into the IB's `apk`, which runs through
its own `ld.so`; without `STAGING_DIR_HOST` the IB's fakeroot looks for its
library under the CI runner's path).

Images built like this are new images: verify them (checksums, manifest diff,
rootfs contents) before anyone flashes one.
