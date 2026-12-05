# Mesa patches from danstronics/ios-s9plus-exynos

From `baseline-support/` of https://github.com/danstronics/ios-s9plus-exynos (their Galaxy S9+
Exynos port, HakiOS/Scion based; their own code is MIT-licensed, see that repository's LICENSE
and NOTICE):

- `0001-panfrost-pack-pointer.patch`: parenthesizes the destination in `pan_pack` helper macros.
- `0002-panfrost-cache-mapping.patch`: with `HMC=1` in the environment, keeps a cached BO's CPU
  mapping as long as the BO (fewer map/unmap round trips through the kernel).

`build-mesa.sh` applies each only if `git apply --check` accepts it on the pinned Mesa tag, and
logs a skip otherwise.
