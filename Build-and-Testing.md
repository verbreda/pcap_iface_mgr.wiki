# Build and Testing

## Requirements

- Linux
- C++17 compiler (GCC/Clang)
- CMake 3.16 or newer
- libpcap development headers and library
- `CAP_NET_RAW`/`CAP_NET_ADMIN` or root for live capture and injection

On Debian/Ubuntu:

```bash
sudo apt-get update
sudo apt-get install --yes cmake g++ libpcap-dev
```

## Build

```bash
cmake -S . -B build/debug -DCMAKE_BUILD_TYPE=Debug
cmake --build build/debug -j
```

For Release with warnings-as-errors:

```bash
cmake -S . -B build/release \
  -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_TESTING=ON \
  -DPCAP_IFACE_MGR_BUILD_TESTS=ON \
  -DPCAP_IFACE_MGR_WERROR=ON
cmake --build build/release -j
```

Build options:

- `BUILD_TESTING` — standard CMake/CTest test switch (default ON via `include(CTest)`)
- `PCAP_IFACE_MGR_BUILD_TESTS` — build library tests (default ON)
- `PCAP_IFACE_MGR_WERROR` — add `-Werror` to library compilation (default OFF)

## Run tests

```bash
ctest --test-dir build/debug --output-on-failure
```

### Test executables

| CTest name | Source | Coverage |
| --- | --- | --- |
| `pcap_iface_mgr_packet_stats` | `tests/packet_stats_test.cpp` | RX/TX counters, wire overhead, errors, oversize, bandwidth decay, peak retention, finite Mbps series |
| `pcap_iface_mgr_auto_stats` | `tests/interface_manager_test.cpp` | default 1000/1000 updates, reconfiguration, stop/restart |
| `pcap_iface_mgr_loopback` | `tests/loopback_test.cpp` | loopback filter validation, send/capture matching, manager capture/transmit workers, BPF filtering, RX/TX stats |

### Loopback test privileges

The loopback integration test opens `lo` and injects raw frames. Without
`CAP_NET_RAW`/root it exits with code 77 and CTest reports it as skipped rather
than failing.

To run it with privileges:

```bash
sudo ip link set lo up
sudo -E ctest --test-dir build/debug --output-on-failure -R loopback
```

In a user/network namespace with `lo` enabled, it can also be run unprivileged
on systems that allow unprivileged user namespaces:

```bash
unshare -Urn sh -c 'ip link set lo up && \
  ctest --test-dir build/debug --output-on-failure -R loopback'
```

## CI

GitHub Actions runs:

- Debug build with `-Werror`, unprivileged unit tests, privileged loopback test
- Release build with `-Werror`, unprivileged unit tests, privileged loopback test
- Debug AddressSanitizer + UBSan build, unprivileged unit tests, privileged
  loopback test
- CodeQL default code scanning for C/C++ and Actions

The workflow runs on pushes, pull requests, and manual dispatch.
