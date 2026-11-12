# ghostty

The [Portfile](../../aqua/ghostty/Portfile) builds Ghostty 1.4.0 from its release source tarball with quick terminal tabs and a tab-command keybind, signed with the local MacPorts identity.

## Packaging

The port drives `zig build` with the overlay's [[zig-0.17]] toolchain and Xcode, signs the app bundle locally, and installs `Ghostty.app` in the MacPorts applications directory with a `ghostty` link in `bin`.

Ghostty's build runs `xcodebuild` with an environment holding only `PATH`, so a wrapper first on `PATH` selects `/Applications/Xcode.app`; the Command Line Tools alone cannot build the app. Xcode keeps DerivedData, Swift package checkouts and SwiftPM caches under the account's home, which the MacPorts build sandbox does not let it write, so the wrapper redirects them into the work directory with `CFFIXED_USER_HOME` and xcodebuild's path options. SwiftPM evaluates package manifests, here only Sparkle's, and the Swift compiler runs macro plugins such as SwiftUI's `@State` under their own `sandbox-exec`, which cannot nest inside the MacPorts sandbox. The wrapper turns those inner sandboxes off with `IDEPackageSupportDisableManifestSandbox` and the compiler's `-disable-sandbox`; the MacPorts sandbox still confines both. zig build discards xcodebuild's standard output, where compiler errors go, so the wrapper appends it to `xcodebuild.log` in the work directory. MacPorts also sets `DEVELOPER_DIR` to its own choice over `build.env`, so the build command sets it to Xcode itself; the shader step runs `/usr/bin/xcrun metal`, and only Xcode has the Metal toolchain. `zig build` fetches the Zig dependencies itself and checks each against the hash pinned in `build.zig.zon`. Ghostty's offline recipe, `fetch-zig-cache.sh` with `--system`, does not work with Zig 0.17, whose package cache holds archives rather than unpacked trees: the build runner panics on such a directory, with the official Zig release too. Xcode resolves Sparkle and the other Swift packages from `Package.resolved`.

Signing matches the [[codex]] port: the `MacPorts Local Code Signing` identity with the hardened runtime. Nested code is signed inside out, keeping its identifiers and entitlements, then the app with Ghostty's own local-build entitlements. A self-signed identity has no Team ID, so library validation, which those entitlements disable, would otherwise reject the bundled Sparkle framework. The bundle keeps Ghostty's `com.mitchellh.ghostty` identifier, so preferences and saved state carry over from an upstream install.

A release tarball carries no git metadata, so the build passes the port version explicitly; otherwise Ghostty calls itself a `dev` pre-release on the tip channel. Post-build also sets the bundle versions before signing, as Ghostty's release workflow does, since the Xcode project carries placeholders. The bundle includes the terminfo source and termcap besides the compiled entry, which release builds otherwise omit.

The release's Info.plist leaves Sparkle's automatic checks off. Upgrading the port, not Sparkle, updates this build.

## Local patches

Four patches, in order: quick terminal tabs, two refinements of them, and the `new_tab_command` keybind action.

- `patch-quick-terminal-tabs.diff` adds a tab bar to the quick terminal, with drag and drop, undo, bells and state restoration. It squashes the work of Leonardo Bronstein Franceschetti and Austin Drummond on `adrum/ghostty`'s `feat/quickterm-with-tab` as of its merge of upstream `e3ebb1d`, which v1.4.0 contains, so the net diff applies unchanged.
- `patch-quick-terminal-tab-title-font.diff` applies the configured title font to those tabs, and `patch-quick-terminal-inactive-tabs.diff` darkens the inactive ones.
- `patch-new-tab-command.diff` adds `new_tab_command:<command>` and `split-inherit-command`. The action opens a new tab that runs the given command instead of the configured `command`, inheriting everything else as `new_tab` does. A separate action keeps `new_tab` itself unchanged, since the macOS menu finds its shortcut by looking up the bare action. Quick terminal tabs honour the command too: inherited configurations of tabs never carry a command, so one that does comes from this action. Such a tab closes when its command exits, like a tab running the configured `command`, through a `close_after_command` surface option; scripted commands from AppleScript still wait. The same patch adds `split-inherit-command`, off by default: a split of a surface opened with its own command runs that command too, while tabs and windows keep the configured one. GTK reports the action unhandled.

devm binds `new_tab_command` to open a Mac shell tab from a window whose configured command enters the guest.

Following the overlay-wide [[ports#Patch maintenance|patch-maintenance rule]], the patches come from branch `devm/ghostty-1.4.0` in the `~/dev/mirrors/ghostty` checkout, one commit per patch on the `v1.4.0` tag. Export each with `git format-patch` and reroll the stack on each version bump. That checkout lives on a share from the devm guest, where macOS leaves `._*` metadata files, so stage the changed source files by name rather than with `git add -A`.
