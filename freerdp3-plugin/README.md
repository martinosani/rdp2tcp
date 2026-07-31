# FreeRDP3 channel plugin for rdp2tcp (Linux)

The `freerdp3-x11` package on Ubuntu/Debian does not ship
`librdp2tcp-client.so`. This directory contains a patched copy of the
upstream FreeRDP source file that compiles standalone on Linux against
`freerdp3-dev` headers.

## Patches

Two changes from the upstream `channels/rdp2tcp/client/rdp2tcp_main.c`:

1. **SetHandleInformation made non-fatal** — WinPR on Linux does not
   implement this call (logs `TODO: Implement` and returns `FALSE`).
   The original code treated failure as fatal. The calls set
   `FD_CLOEXEC`, which is harmless to skip on Linux.

2. **Bare VirtualChannelEntryEx/VirtualChannelEntry exported** — the
   upstream source renames `VirtualChannelEntryEx` to
   `rdp2tcp_VirtualChannelEntryEx` via a `#define` macro. When built
   inside the FreeRDP tree, CMake adds the symbol aliases. When compiled
   standalone, `dlsym()` cannot find the entry point. The patch adds
   thin wrappers under the original names.

## Build

```
sudo apt install freerdp3-dev
make
sudo make install
```

## Verify

```
make check
# Expected: "OK: all 3 entry points exported"

nm -D librdp2tcp-client.so | grep -i virtual
# T VirtualChannelEntry
# T VirtualChannelEntryEx
# T rdp2tcp_VirtualChannelEntryEx
```

## Usage

```
xfreerdp3 /v:target /u:user /p:pass /rdp2tcp:/path/to/rdp2tcp/client/rdp2tcp
```

The plugin is loaded automatically by xfreerdp3 when `/rdp2tcp:` is
specified. On the target, run `rdp2tcp.exe` to complete the channel.

## Upstream source

Based on FreeRDP 3.16.0 `channels/rdp2tcp/client/rdp2tcp_main.c`.
Match the version to your installed `freerdp3-x11` package when updating.
