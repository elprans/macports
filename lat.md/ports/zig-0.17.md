# zig-0.17

The [Portfile](../../lang/zig-0.17/Portfile) shadows the default tree's Zig 0.17.0 toolchain to install a compiler that rebuilt itself, because the bootstrap one MacPorts installs is broken.

## Packaging

The port keeps the default recipe: the `zig_toolchain` port group, LLVM 22, the libc++ link patch and the `libexec/zig-0.17` layout with a `zig-0.17` link in `bin`.

The default tree builds and installs the compiler with zig2, the C-translated bootstrap compiler, here compiled by macports-clang-22. The stage3 compiler zig2 builds computes wrong package hashes, so `zig fetch` and `zig build` reject pinned dependencies with hash mismatches and `N-V-` names. Programs stage3 compiles are correct.

The installed lib has no `std/tz`, `std/zip` or `compiler/Maker/Fetch/git`. That is by design: `build.zig` leaves out their test data, the only files they hold.

So a post-build step has stage3 build the compiler once more, with the options CMake gives zig2 and the source tree's own lib. Destroot installs that stage4 compiler, lib and language reference instead of the CMake install. [[ghostty]] builds with this toolchain.

## Version bumps

Diff the Portfile and patch against the default tree's `lang/zig-0.17` on every update.

Keep the stage4 options in step with the stage3 command CMake writes to `build.ninja`. Retire the shadow once a default-tree build computes correct package hashes: `zig fetch` of a pinned Ghostty dependency must reproduce the hash in its `build.zig.zon`.
