# Unified runtime patch

This patch targets [Ounce2NX v0.1.7.1](https://github.com/traumzip/Ounce2NX/tree/26325aa4f36d02e3d9458894a9d510ef5d4d7cec). It changes 16 source files, including the graphics page, settings storage, renderer and FPSLocker integration.

To inspect the changes in an isolated checkout, run these commands from the MewgenicsNX repository root on Linux.

```bash
patch_file="$PWD/patches/unified.patch"
git clone https://github.com/traumzip/Ounce2NX.git ../Ounce2NX-Mewgenics
cd ../Ounce2NX-Mewgenics
git checkout --detach 26325aa4f36d02e3d9458894a9d510ef5d4d7cec
git apply --check "$patch_file" && git apply "$patch_file"
git diff --stat
```

See the upstream [build instructions](https://github.com/traumzip/Ounce2NX/blob/v0.1.7.1/docs/building.md) for the development environment. The patch covers the runtime only. The release also uses a matching game configuration with `mew_video = 1`, modified menu layout and localization, and a light artwork pack relative to the detailed base. Applying the patch to an unmodified game folder alone will not reproduce that release.

The runtime targets Mewgenics **1.0.0**, main module build ID `2b5b50dd34e74ff21c7488a7507523bd`. The reference Unified runtime build ID is `e7df2950aee9830e210ba63c338ac446`. The source patch is under the [MIT license](../LICENSE). Mewgenics, its game data and artwork remain the property of their respective owners. Third-party components retain their own [licenses](https://github.com/traumzip/Ounce2NX/blob/v0.1.7.1/docs/licences.md).
