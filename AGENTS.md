# mesa-aliveos Agent Instructions

## 1. Mandatory Pre-Commit & Packaging Hygiene

- **Always sync `PKGBUILD` & `.SRCINFO` before committing:** Run `updpkgsums && makepkg --printsrcinfo > .SRCINFO` whenever any patch (`0001`–`00xx`) or the Mesa tarball changes, so Arch packaging and AUR stay valid.
- **Clean `src/build` on every `pkgver` bump:** Always build with `makepkg -C` (fresh `$srcdir`) when bumping Mesa versions (e.g. `26.3.1 -> 26.3.2`) — otherwise `meson setup` silently reuses a stale `src/build` configured against the old Mesa source tree.
- **Verify `--fuzz=0` patch queue:** All patches in `source=()` must apply cleanly with `patch -Np1 -F0` onto the upstream Mesa tarball.
- **No stray artifacts:** Never commit `scratch/`, `tmp/`, `pkg/`, `src/`, `mesa-*.tar.xz`, or built `*.pkg.tar.zst` files; check `git status` before committing.

## 2. Hardware & Stock-Kernel Safety

- **Never regress stock kernels or unrelated GPUs:** Gate kernel-extension features (e.g. `NOUVEAU_GETPARAM_COMP_PAGE_SHIFT` `0x1001` for `0xd8` MS0 32bpp color compression) strictly to the new code path so existing `MS2/4/8` and `Z32` compression keep working on stock kernels without the extension.
- **Always verify on real hardware before release:** Confirm `glxinfo -B` version string (`Mesa <pkgver>-aliveos.<pkgrel>`) and offscreen FBO readback parity (`default` vs `NVC0_NO_COMPRESSION=1`) on `GF106M` (`NVC3`).

## 3. Release, AUR & Work Queue

- **AUR sync:** When tagging a release (e.g. `v26.3.2-1`), copy `PKGBUILD`, `.SRCINFO`, and all `00*.patch` files to `~/Projects/aur-mesa-aliveos`, commit, and push `master` to `ssh://aur@aur.archlinux.org/mesa-aliveos.git`.
- **Tag / AUR lock:** Never force-move a published tag without checking AUR consistency.
- **Work queue & file safety:** Update `TODO.md` + `/home/twilight/Projects/NOUVEAU.md` after milestones. Never delete duplicate or untracked files automatically without explicit user confirmation.
