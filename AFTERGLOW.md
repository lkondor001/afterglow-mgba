# mGBA, as used in Afterglow

The Game Boy, Game Boy Color and Game Boy Advance in the app Afterglow for iOS and Android (Bitsmart Global LLC) are built from
[mGBA](https://mgba.io) by Jeffrey Pfau, from https://github.com/libretro/mgba, commit `0756cfb071bf1031b60777cfa02efa360a015c32`.

This repository holds the files that go into that build. None of them is changed; everything else (other platforms, the desktop app, artwork, tests) is left out, and this file is added.

Built with CMake as the libretro core:

    cmake -G Ninja -B out -DCMAKE_BUILD_TYPE=Release -DBUILD_LIBRETRO=ON -DSKIP_LIBRARY=ON -DBUILD_QT=OFF -DBUILD_SDL=OFF -DBUILD_GL=OFF -DBUILD_GLES2=OFF -DBUILD_GLES3=OFF -DUSE_EPOXY=OFF -DUSE_FFMPEG=OFF -DUSE_DISCORD_RPC=OFF -DENABLE_SCRIPTING=OFF -DUSE_LUA=OFF

Licence: [Mozilla Public License 2.0](https://mozilla.org/MPL/2.0/), see `LICENSE`. Third-party parts keep their own licences.

Afterglow is not affiliated with or endorsed by the authors of mGBA.
