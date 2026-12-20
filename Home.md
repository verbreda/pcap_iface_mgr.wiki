# pcap_iface_mgr

[![CI](https://github.com/verbreda/pcap_iface_mgr/actions/workflows/ci.yml/badge.svg)](https://github.com/verbreda/pcap_iface_mgr/actions/workflows/ci.yml)

`pcap_iface_mgr` is a small C++17 library for Linux interface discovery, libpcap
capture and raw-frame transmit, and per-interface packet statistics. It is based
on the interface/pcap handling patterns used in `babyshark`, while keeping
packet parsing, protocol construction, and application policy outside the
library.

## Key features

- Interface discovery via `pcap_findalldevs` with MAC and IPv4 lookup.
- One capture thread per opened interface with a per-packet callback.
- Configurable transmit workers driven by an application-supplied provider.
- Direct raw Ethernet frame injection via `InterfaceSession::send()`.
- Per-interface RX/TX counters, errors, oversize records, and wire-bandwidth
  statistics.
- Automatic background stats updates (default period/window both 1000 ms).
- BPF filter validation before open and live filter updates while open.
- Capture setup using `snaplen=2048`, promiscuous mode, immediate mode,
  nonblocking reads, and best-effort GRO/LRO disable.

## Quick start

```bash
cmake -S . -B build/debug -DCMAKE_BUILD_TYPE=Debug
cmake --build build/debug -j
ctest --test-dir build/debug --output-on-failure
```

See [Build and Testing](Build-and-Testing) for test privileges and CI details.

## Usage sketch

```cpp
#include "interface_manager.hpp"

pcap_iface_mgr::InterfaceManager mgr;
mgr.refresh();

auto* session = mgr.find("eth0");
if (session != nullptr) {
  session->set_filter("tcp port 443");
  session->open();
  session->start_capture([](pcap_iface_mgr::InterfaceSession&,
                            const pcap_iface_mgr::CapturedPacket& packet,
                            void*) {
    // packet.data is valid only during this callback.
    (void)packet;
  }, nullptr);
}
```

## Wiki pages

- [API Guide](API-Guide)
- [Usage Examples](Usage-Examples)
- [Build and Testing](Build-and-Testing)
- [Behavior and Limitations](Behavior-and-Limitations)
- [License](License)

Source code and issues: <https://github.com/verbreda/pcap_iface_mgr>
