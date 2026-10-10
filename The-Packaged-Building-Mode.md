**The Packaging Building Mode** (enabled with **DESKTOP_APP_USE_PACKAGED**) is an unofficial building mode made by the community that uses cmake features like find_package, find_library and pkg-config's pkg_search_modules. The official building instructions uses self-built static libraries of pre-defined versions installed to hard-coded paths. That mode is official since it's made by the hired developer who is mostly a Windows developer and this is convenient on Windows, so these practices are used in official building instructions of other platforms, as well.

**Disclaimer:** This instruction is not for newbies, it doesn't describe all the things in detail, it's more a documentation on a mode for experienced enough users, mostly package maintainers willing to build tdesktop with system packages. If you want to just build tdesktop, use official instructions.

As of October 11, 2021, this mode is proven to work on Linux and MacOS (you can use packages from brew). Since it's a community-maintained building method, it can break at any time and no one guarantees it will be ever fixed.

To build in the packaged building mode, as of October 10, 2026, you need:
* [Python 3](https://www.python.org/) (required for codegens)
* [Qt6Core](https://www.qt.io) (required)
* [Qt6Gui](https://www.qt.io) (required)
* [Qt6OpenGL](https://www.qt.io) (required)
* [Qt6Widgets](https://www.qt.io) (required)
* [Qt6OpenGLWidgets](https://www.qt.io) (required)
* [Qt6Network](https://www.qt.io) (required)
* [Qt6Svg](https://www.qt.io) (required)
* [Qt6Quick](https://www.qt.io) (Linux-only, optional)
* [Qt6QuickWidgets](https://www.qt.io) (Linux-only, optional)
* [Qt6WaylandCompositor](https://www.qt.io) (Linux-only, optional)
* [Qt6 Image Formats](https://www.qt.io) (webp plugin is required, make sure it's a hard runtime dependency, or else tdesktop will coredump at startup without it)
* [tg_owt](https://github.com/desktop-app/tg_owt) (required)
    * [Abseil](https://github.com/abseil/abseil-cpp) (required, falls back to the bundled copy if not found)
    * [CRC32C](https://github.com/google/crc32c) (required, falls back to the bundled copy if not found)
    * [DRM](https://gitlab.freedesktop.org/mesa/drm) (Linux-only, can be disabled with **TG_OWT_USE_PIPEWIRE**=OFF)
    * [FFmpeg](https://github.com/FFmpeg/FFmpeg) (required)
    * GBM (part of [Mesa](https://gitlab.freedesktop.org/mesa/mesa)) (Linux-only, can be disabled with **TG_OWT_USE_PIPEWIRE**=OFF)
    * [GLib](https://gitlab.gnome.org/GNOME/glib) (Linux-only, can be disabled with **TG_OWT_USE_PIPEWIRE**=OFF)
    * [GLVND](https://gitlab.freedesktop.org/glvnd/libglvnd) (Linux-only, can be disabled with **TG_OWT_USE_PIPEWIRE**=OFF)
    * [JPEG](https://github.com/mozilla/mozjpeg) (required)
    * [OpenH264](https://github.com/cisco/openh264) (required)
    * [OpenSSL](https://github.com/openssl/openssl) (required)
    * [Opus](https://github.com/xiph/opus) (required)
    * [PipeWire](https://gitlab.freedesktop.org/pipewire/pipewire) (Linux-only, can be disabled with **TG_OWT_USE_PIPEWIRE**=OFF)
    * [SRTP](https://github.com/cisco/libsrtp) (required, falls back to the bundled copy if not found)
    * [VPX](https://chromium.googlesource.com/webm/libvpx) (required)
    * [YUV](https://gitlab.com/chromiumsrc/libyuv) (required, always bundled)
    * X11: Xcomposite Xdamage Xext Xfixes Xrender Xrandr Xtst (Linux-only, required)
* [Prisma](https://github.com/TelegramMessenger/libprisma) (required, always bundled fork)
    * [Boost::regex](https://github.com/boostorg/regex) (required)
* [Ada](https://github.com/ada-url/ada) (required)
* [CLD3](https://github.com/google/cld3) (required on Linux, falls back to the bundled copy if not found, can be disabled with **DESKTOP_APP_USE_CLD3**=OFF on Windows, not used on macOS)
* [cmark-gfm](https://github.com/github/cmark-gfm) (required, always bundled fork)
* [cppgir](https://gitlab.com/mnauw/cppgir) (Linux-only, required, always bundled, build-time only codegen)
    * [Boost](https://github.com/boostorg/boost) (required)
* [Fcitx](https://github.com/fcitx/fcitx5-qt) (Linux-only, always bundled, can be disabled with **DESKTOP_APP_DISABLE_QT_PLUGINS** or by not providing Qt6DBus)
    * [Qt6DBus](https://www.qt.io) (required)
    * [xkbcommon](https://github.com/xkbcommon/libxkbcommon) (required)
    * [xcb](https://gitlab.freedesktop.org/xorg/lib/libxcb) (optional)
* [FFmpeg](https://github.com/FFmpeg/FFmpeg) (required)
* [FIDO2](https://github.com/Yubico/libfido2) (required, falls back to the bundled copy if not found)
* [GeoClue](https://gitlab.freedesktop.org/geoclue/geoclue) (Linux-only, runtime-only optional dependency)
* [GLib](https://gitlab.gnome.org/GNOME/glib) (Linux-only, required)
* [GObject Introspection](https://gitlab.gnome.org/GNOME/gobject-introspection) (Linux-only, required, build-time only codegen)
    * [Libtool](https://www.gnu.org/software/libtool/) (g-ir-scanner doesn't use `-Wl,--export-dynamic` without it for whatever reason what leads to build error)
* [Grand Central Dispatch](https://github.com/apple/swift-corelibs-libdispatch) (Linux-only, optional, falls back to TooManyCooks if not found)
* [Guidelines Support Library](https://github.com/Microsoft/GSL) (required, falls back to the bundled copy if not found)
* [Hunspell](https://github.com/hunspell/hunspell) (Linux + Windows 7 only, required, falls back to the bundled copy if not found, can be replaced with enchant on Linux with **DESKTOP_APP_USE_ENCHANT**, but you should know that enchant backend is proven to crash continuously and drain your RAM if you have too much dictionaries installed)
* [HIME](https://github.com/hime-ime/hime) (Linux-only, always bundled, can be disabled with **DESKTOP_APP_DISABLE_QT_PLUGINS**)
* [JPEG](https://github.com/mozilla/mozjpeg) (required)
* [KCoreAddons](https://invent.kde.org/frameworks/kcoreaddons) (required, falls back to the bundled copy if not found)
    * [Qt6DBus](https://www.qt.io) (Linux-only, optional)
* [KImageFormats](https://invent.kde.org/frameworks/kimageformats) (always bundled, can be disabled with **DESKTOP_APP_DISABLE_QT_PLUGINS**)
    * [AVIF](https://github.com/AOMediaCodec/libavif) (optional)
    * [HEIF](https://github.com/strukturag/libheif) (optional)
    * [JPEG XL](https://github.com/libjxl/libjxl) (optional)
* [LZ4](https://github.com/lz4/lz4) (falls back to the bundled copy if not found, can be disabled with **DESKTOP_APP_LOTTIE_USE_CACHE**=OFF)
* [MicroTeX](https://github.com/NanoMichael/MicroTeX) (required, always bundled fork)
* minizip (part of [zlib](https://github.com/madler/zlib), required)
* [Nimf](https://github.com/hamonikr/nimf) (Linux-only, always bundled, can be disabled with **DESKTOP_APP_DISABLE_QT_PLUGINS**)
* [OpenAL](https://github.com/kcat/openal-soft) (required, you can try to use the system version on macOS)
* [Open Sans](https://github.com/googlefonts/opensans) (required in runtime, bundled if **DESKTOP_APP_USE_PACKAGED_FONTS** is not set, UI artifacts are likely without it)
* [OpenSSL](https://github.com/openssl/openssl) (required)
* [QR Code Generator](https://github.com/nayuki/QR-Code-generator) (required, falls back to the bundled copy if not found)
* [range-v3](https://github.com/ericniebler/range-v3) (required, falls back to the bundled copy if not found)
* [RNNoise](https://github.com/xiph/rnnoise) (required)
* TDE2E - [TDLib](https://github.com/tdlib/td) built with **TD_E2E_ONLY** (required)
* tdesktop_rust (required, a single Rust archive of all the Rust code, there's no option to build without it, build-time only [Rust](https://www.rust-lang.org/) toolchain needed to build it, see the **tdesktop_rust** stage of [Telegram/build/prepare/prepare.py](https://github.com/telegramdesktop/tdesktop/blob/dev/Telegram/build/prepare/prepare.py))
    * [wallet-engine](https://github.com/i582/wallet-engine) (the **wallet_engine/wallet_engine.hpp** header and the **wallet_engine.cpp** binding next to it must be in the include path)
    * [tlottie](https://github.com/dkaraush/tlottie) (the **tlottie/tlottie.h** header must be in the include path)
* [tl-expected](https://github.com/TartanLlama/expected) (required, falls back to the bundled copy if not found)
* [TooManyCooks](https://github.com/tzcnt/TooManyCooks) (Linux-only, falls back to the bundled copy if not found)
* [wayland-client](https://gitlab.freedesktop.org/wayland/wayland) (Linux-only, runtime-only optional dependency)
* [WebKitGTK](https://github.com/WebKit/WebKit) (Linux-only, runtime-only optional dependency)
* [xcb, xcb-record, xcb-screensaver](https://gitlab.freedesktop.org/xorg/lib/libxcb), [xcb-keysyms](https://gitlab.freedesktop.org/xorg/lib/libxcb-keysyms) (Linux-only, runtime-only optional dependency)
* [xxHash](https://github.com/Cyan4973/xxHash) (required, falls back to the bundled copy if not found)
* [zlib](https://github.com/madler/zlib) (required)

As of October 11, 2021, packaged mode is the default, it's controlled by **DESKTOP_APP_USE_PACKAGED**. Its default value depends on **DESKTOP_APP_SPECIAL_TARGET** that indicates official building mode. That is, you should never override **DESKTOP_APP_SPECIAL_TARGET** default value or you can end up with hardcoded paths, autoupdater and the requesting of private keys you don't have.

**Tip:** you can also silence the warnings per-dependency with **[CMAKE_DISABLE_FIND_PACKAGE_\<PackageName\>](https://cmake.org/cmake/help/latest/variable/CMAKE_DISABLE_FIND_PACKAGE_PackageName.html)** or make packaged variants of bundled dependencies required with **[CMAKE_REQUIRE_FIND_PACKAGE_\<PackageName\>](https://cmake.org/cmake/help/latest/variable/CMAKE_REQUIRE_FIND_PACKAGE_PackageName.html)**.

As of April 13, 2022, there's **DESKTOP_APP_USE_PACKAGED_FONTS** that defaults to OFF. If you enable it, make sure your package hardly depends on Open Sans font in your packaging system. tdesktop's widgets won't work properly without Open Sans. If you can't package Open Sans or make tdesktop depend on it, don't override **DESKTOP_APP_USE_PACKAGED_FONTS**. That way, you can provide non-broken UI for users of your package.

I won't describe how to build all the dependencies since the point of the manual is how to build tdesktop using pre-built packages, but I'll describe how to build tg_owt, Telegram's fork of [Intel's fork](https://github.com/open-webrtc-toolkit/owt-deps-webrtc) of [Google WebRTC library](https://webrtc.googlesource.com/src). Sounds like a matroska, yeah? The reason for that is they use H265 for calls that is present only in Intel's fork. The reason for their own fork is Telegram uses libraries such as ffmpeg that are used by WebRTC as well, but WebRTC uses its own bundled copies that results in multiple copies of the same libraries mess up in one binary. There's also an annoying thing you must use gclient to clone webrtc and its minimal supported version of macOS is greater than minimal supported version of macOS in webrtc itself, so you can't build on older macOS just due to gclient. If these two problems aren't problems for you, you can try your luck with the Intel's fork. I think, it should work, but you would need some changes to tdesktop's cmake files since it finds tg_owt with find_package in the packaged mode.

```
cmake -B build .
cmake --build build
cmake --install build
```

These three commands will build & install tg_owt as a static library (I don't really recommend to build it as a shared library: google never thought it will be built as a shared library, so it doesn't have stable ABI and will change the ABI even if you just change some build options, so after each rebuild you should rebuild tdesktop as well) without audio backends (tdesktop uses its own backend based on openal, so you don't need ones in tg_owt, not to mention Google considers them good [for demo purposes only](https://bugs.chromium.org/p/webrtc/issues/detail?id=10622#c3)) in the build subdirectory (out-of-tree build, it's optional, just remove `-B build` and replace refences to the directory in the next commands with `.`). The installation command is optional, you can specify `-Dtg_owt_DIR=$PATH_TO_TG_OWT_REPO/build` to tdesktop cmake flags to let it find tg_owtConfig.cmake without installing it to the system.

Finally, tdesktop build:
```
cmake -B build . -DTDESKTOP_API_ID=your_id -DTDESKTOP_API_HASH=your_hash
cmake --build build
cmake --install build
```

As you can see, you must get [API ID/hash](https://github.com/telegramdesktop/tdesktop/blob/dev/docs/api_credentials.md) in order to build tdesktop, that's quite tricky though since you can have only one API key per account and according to the official rules, you can't publish them or they'll be banned. So you need to find a way to privately set API keys in your builds scripts, via some secret mechanism. If you can't do that, then you can't build tdesktop officialy, unfortunately. You can try to use `-DTDESKTOP_API_TEST=ON` instead that will build tdesktop with test API key that is very limited.