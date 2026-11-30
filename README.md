<p align="center">
  <img src="docs/icon.png" alt="crate's icon: a wooden crate holding a terminal and two other windows" width="128" height="128">
</p>

# crate for Android

**An Android (arm64) port of crate, the Compact Runtime for Arm64 Translation and Emulation.**

crate runs arm64 virtual machines on arm64 hosts that offer no hypervisor to
apps. Guest code goes through an arm64-to-arm64 translator: most instructions
are copied into host code as they are, and only what touches the machine
(memory, branches, system registers, exceptions) is rewritten. This repository
is a port of that engine to Android phones and tablets: it builds for
`aarch64-linux-android`, runs from a plain shell (Termux, `adb shell`,
`/data/local/tmp`), and gives the guest GPU acceleration through the device's own
OpenGL ES driver.

This is a port, not the original project. The engine, the machine model and
the C API come from upstream crate
(<https://github.com/SimplyLinux12/crate>); what this repository adds is
described in [What the port adds](#what-the-port-adds). Everything not listed
there is upstream's work and behaves as it does there.

## Status

Early, and tested on one device so far.

- A Debian 13 guest boots to a login prompt on the translator (`jit` backend),
  on one to four CPUs, with user-mode networking.
- virtio-gpu with virgl runs on the phone's own GPU: virglrenderer on the
  native EGL and OpenGL ES 3.2 of a Mali-G68, with no ANGLE. Inside the guest,
  Mesa reports `virgl (Mali-G68)`.
- The screen, keyboard and tablet are served over VNC.
- No Android benchmarks have been taken. The numbers further down are
  upstream's, measured on a Mac and an iPhone.
- Android has no hypervisor for apps, so only the translator runs here. The
  Hypervisor-framework backend is macOS only.
- The C API is a draft: until 1.0 it changes incompatibly as needed.

## What the port adds

- **Android builds.** `.github/workflows/android.yml` builds three variants for
  `aarch64-linux-android` (API 28): the engine alone, the engine with
  libslirp networking, and the engine with networking and the GPU libraries
  (virglrenderer and libepoxy). Binaries link with 16 KiB page alignment and an
  `$ORIGIN`-relative `rpath`, so the unpacked folder runs from wherever it is.
- **virgl on Android's EGL.** Android only offers EGL 1.4 and no
  `EGL_KHR_debug`, so the host no longer passes `EGL_CONTEXT_OPENGL_DEBUG` to
  `eglCreateContext` unless GL debugging was asked for, and retries without it.
  virglrenderer is started with callbacks version 3, which keeps it from
  demanding an EGL display built into the library; it uses the contexts crate
  creates itself. libepoxy is loaded before virglrenderer, so
  `LD_LIBRARY_PATH` should not be needed.
- **A guest CPU that matches the host.** The feature registers the guest reads
  (`ID_AA64ISAR0/1_EL1`) are masked by what the host reports in `AT_HWCAP`, so
  the guest is not told it has `FJCVTZS`, `FCMLA` or similar where the phone's
  cores do not. Instructions of the SM3, SM4, SHA3 and SHA512 extensions, which
  the guest is never told about, raise an undefined-instruction exception in
  the guest instead of reaching the host.

## Getting it

Every push to `main` builds the three variants on GitHub Actions. Download an
artifact from the run, or a release when a tag `vX.Y.Z` is pushed:

| zip | contents |
|---|---|
| `crate-android-arm64` | engine, no networking |
| `crate-android-arm64-net` | engine with `--net` and `--forward` |
| `crate-android-arm64-gpu` | the above, plus virgl (`--display virgl`) |

Each zip comes with a `.sha256`. Inside:

    bin/crate-run                 command-line runner
    lib/arm64-v8a/libcrate.so     the engine (C API in include/crate.h)
    lib/arm64-v8a/*.so            libglib, and libvirglrenderer and libepoxy for the GPU build
    include/crate.h

Keep `bin/` and `lib/arm64-v8a/` side by side: `crate-run` finds its libraries
relative to itself. To build the zip yourself, follow the steps in
[`android.yml`](.github/workflows/android.yml); it sets the NDK toolchain, the
link flags and the third-party libraries up in order.

## Running a guest on Android

From a shell on the device (copy the unpacked folder to somewhere executable
first, such as `/data/local/tmp`; shared storage such as `/sdcard` is mounted
`noexec`):

    cd /data/local/tmp/crate/bin
    chmod 755 crate-run
    ./crate-run --kernel vmlinuz --initrd initrd.img --disk rootfs.img \
        --cmdline "console=ttyAMA0 root=/dev/vda rw quiet loglevel=0" \
        --cpus 4 --memory 2048 --net --display virgl \
        --vnc-tcp 127.0.0.1:5905 --log info

The terminal is the guest's serial console; Ctrl-A x stops the machine. Connect
a VNC viewer on the phone to `127.0.0.1:5905` for the screen, keyboard and
pointer. `crate-run --help` lists every option. If a library is reported
missing, point `LD_LIBRARY_PATH` at `lib/arm64-v8a`.

Tips:

- Use `--log info` for everyday runs. `--log debug` prints a good deal more,
  and every line goes through the terminal.
- `CRATE_GL_DEBUG=1` asks for GL debug contexts and logs each context switch
  at `--log debug`; it is a lot of output, for diagnosing the GPU only.
- `CRATE_JIT_STATS=1` prints the translator's counters when the machine stops.
- Adding `mitigations=off` to the guest's command line helps on slow hosts.
- On phones with big and little cores, `--cpus 2` pinned to the big cores
  (`taskset`) can beat four CPUs on the little ones. Try both.

## Limitations

- The guest is arm64 Linux. Windows and other guests are not supported, and
  there is no UEFI or ACPI.
- The translator only: no hardware virtualization, so a guest is slower than
  the phone itself, by an amount not yet measured on Android.
- Only one device has been tried, with a Mali GPU. Other GPUs and drivers may
  need more work in the virgl path; reports are welcome.
- The guest's view of the CPU follows the host, so features differ between
  phones.

## About crate

crate is a library, not an app. An app links it, describes a machine through
its API, and gets the console, the screen and input back as callbacks; the
engine never assumes what the app looks like. On a Mac the same machines can
also run on Apple's Hypervisor framework, and on iPhones the app links the
engine as a static library. Upstream's status, as of its README: the `virt`
machine boots Debian to a shell on a Mac through the Hypervisor framework and
through the translator, on one to four CPUs, several times faster than QEMU's
TCG, and runs Linux desktops and Chrome with hardware compositing on a Mac and
an iPhone. See [docs/PLAN.md](docs/PLAN.md) for what is done and what is left,
and [docs/DESIGN.md](docs/DESIGN.md) for how the pieces fit.

## Goals

- **Linux first.** A `virt` machine that boots stock arm64 Linux kernels with a
  device tree, virtio devices and a GPU for desktops.
- **A real library.** A versioned C API (`include/crate.h`) for apps in any
  language, a Rust API for Rust code, and a Swift package for Apple platforms.
- **Extensible.** Machines, devices, CPU backends and host backends are separate
  pieces with interfaces between them, so a project can add its own device or
  board without forking the engine.
- **Not tied to one guest.** Nothing in the engine assumes Linux or macOS;
  what a guest needs lives in its machine.
- **Fast.** Close to native for ordinary code, with the remaining overhead
  (memory translation, the kernel's own work) attacked directly.

## Layout

    include/crate.h     the C API
    crates/
      crate-core        machine model: guest memory, CPUs, buses, interrupts, traits
      crate-jit         the translator (CPU backend for hosts without a hypervisor)
      crate-hvf         CPU backend on Apple's Hypervisor framework (macOS)
      crate-devices     GICv3, UART, RTC, virtio (block, network, console)
      crate-virt        the virt machine: memory map, device tree, Linux boot
      crate-host        executable memory, guest RAM, disks, network, GPU
      crate-vnc         an optional VNC server for a display
      crate-ffi         the C API's implementation (libcrate)
    tools/crate-run     command-line runner for development
    tools/vnc.py        screenshots and input through a VNC server
    docs/               plan, design, provenance

## Building on a computer

Needs Rust 1.85 or later, and libslirp for user-mode networking
(`brew install libslirp`; another location can be given in `SLIRP_LIB_DIR`).

    cargo build
    cargo test

## The C API and iOS (upstream)

`include/crate.h` is the API, a draft until 1.0: its minor version changes with
every incompatible change, so pin a release. `tools/xcframework.sh` builds it
(release) as
`target/xcframework/Crate.xcframework`, a static library for iPhones, Simulators
on Apple silicon and Macs on arm64, with the header and a module map for Swift
(`import CrateEngine`); it needs the `aarch64-apple-ios` and
`aarch64-apple-ios-sim` Rust targets. Pushing a tag `vX.Y.Z`, the workspace
version, publishes it as a release (`.github/workflows/release.yml`): the zip and
its SHA-256, which an app pins, and for every release after v0.1.0 GitHub's
attestation of the commit and workflow that built it. The app links libslirp
itself. On iOS the app passes in executable memory that a debugger it attached
has prepared (see `crate_config_set_jit_region`); crate cannot get its own
there.

`tools/crate-boot/build.sh` builds a C program that boots a guest through the
API, as an app does:

    target/release/crate-boot --backend jit --cpus 4 --memory 2048 \
        --kernel vmlinuz --initrd initrd.img --disk rootfs.img \
        --cmdline "console=ttyAMA0 root=/dev/vda rw" --forward 2230:22

## Running a guest on a Mac (upstream)

`crate-run` needs Apple's `com.apple.security.hypervisor` entitlement, so build
it with the script that signs it (ad hoc), which prints the binary's path:

    tools/crate-run/build.sh

Then, for example, a Debian image with four CPUs, its disk, the network and
SSH forwarded from port 2230:

    target/debug/crate-run --kernel vmlinuz --initrd initrd.img \
        --cmdline "console=ttyAMA0 root=/dev/vda rw" \
        --disk rootfs.img --cpus 4 --memory 2048 --forward 2230:22

The terminal is the guest's serial console; Ctrl-A x stops the machine.
`crate-run --help` lists the rest.

A screen, keyboard and tablet come with `--display 2d` or `--display virgl`,
seen through a VNC server (`--vnc vnc.sock`, `--vnc-tcp 127.0.0.1:5905`).
virgl needs virglrenderer and ANGLE, which crate loads when the machine starts,
found through dyld's paths. Set them in a script that runs crate-run itself:
macOS drops `DYLD_*` variables on the way through system binaries such as
`nohup` or `perl`.

    export DYLD_FRAMEWORK_PATH=$GPU/angle          # ANGLE's EGL.framework
    export DYLD_LIBRARY_PATH=$GPU/lib:/opt/homebrew/opt/molten-vk/lib
    target/release/crate-run ... --display virgl --vnc vnc.sock
    tools/vnc.py vnc.sock shot screen.png

## Benchmarks (upstream, Mac and iPhone)

These are upstream's numbers, taken on a Mac and an iPhone; none are from Android. A Debian 13 guest runs a fixed set of workloads once it has booted, and prints
each one's time and a hash of what it printed; every engine must print the same
hashes as native. Seconds, medians of 3, on an M3 MacBook Air with 4 CPUs and
4 GB for the guest. crate is its `jit` backend (2026-11-11). Native is QEMU on
Apple's Hypervisor framework (`-accel hvf -cpu host`), and QEMU's TCG is QEMU
10.0.2's translator (`-accel tcg,tb-size=512,split-wx=on -cpu max,sve=off`),
both measured 2026-11-07 on the same machine and guest.

| one at a time | crate `jit` | QEMU's TCG | native |
|---|---|---|---|
| boot to the benchmark | 2.97 | 13.80 | 1.82 |
| gcc -O2, one large file | 6.93 | 35.30 | 1.59 |
| gcc again | 6.67 | 34.17 | 1.48 |
| `node -e 0` | 0.41 | 1.44 | 0.13 |
| node, integer loop | 0.51 | 1.98 | 0.16 |
| node, floating-point loop | 0.91 | 5.61 | 0.32 |
| python loop | 1.36 | 12.97 | 0.26 |
| awk, sqrt loop | 0.58 | 7.94 | 0.27 |
| xz -6, 4 MB | 1.39 | 4.93 | 0.65 |
| sha256, 50 MB | 0.06 | 0.30 | 0.04 |
| 1000 process spawns | 0.52 | 4.42 | 0.13 |
| find /usr | 0.50 | 2.50 | 0.45 |
| **the whole pass** | **24.5** | **130.5** | **9.1** |

| all four CPUs at once | crate `jit` | QEMU's TCG | native |
|---|---|---|---|
| 4 x gcc -O2 | 9.20 | 56-77 | 1.83 |
| xz -T4, 50 MB | 11.40 | 43-61 | 6.09 |
| 4 x 250 process spawns | 0.13 | 2.31-2.52 | 0.03 |

QEMU's TCG had two runs of these, so its column gives both. An idle shell costs
crate about 0.65% of a host core, and QEMU's TCG 1.0%. On a fanless laptop wall
times move 5-20% between identical runs, so smaller changes in crate are judged
by the process's retired cycles instead.

**On an iPhone.** An iPhone Duo (A20, iOS 27.1), `jit` with 3 CPUs and 1950 MiB,
executable memory from StikDebug's `legacy.js`, measured 2026-11-11 (before the
last round of speed work above). Every output matched the Mac's.

| | crate `jit` |
|---|---|
| root prompt, from the app's launch | 5.3 s |
| desktop drawn, from the app's launch | 6.3 s |
| sha256, 100 MB | 84 ms |
| perl loop of 3 million | 312 ms |
| sort, 300,000 lines | 72 ms |
| gzip and gunzip, 50 MB | 363 ms |
| three sha256 of 50 MB at once | 81 ms |
| `claude --version` (Claude Code) | 165 ms |
| headless Chrome: start, then a V8 loop of 10 million | 2.4 s |

The benchmark's guest image (3 GB) is not part of this repository.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md): crate is written from public
specifications only, and contributions are too. Security issues go privately,
as [SECURITY.md](SECURITY.md) says.

## License and credits

[MPL-2.0](LICENSE). Changes to crate's own files stay open; apps of any
license, open or closed, can use it. MPL-2.0 also allows combining crate with
GPL-2.0-or-later code.

crate is by its upstream authors (<https://github.com/SimplyLinux12/crate>); this
port keeps their license, and its changes to crate's files are under the same
terms.
