# Usage Examples

## CMake integration

```cmake
set(PCAP_IFACE_MGR_BUILD_TESTS OFF CACHE BOOL "" FORCE)
add_subdirectory(../pcap_iface_mgr ${CMAKE_CURRENT_BINARY_DIR}/pcap_iface_mgr)

target_link_libraries(my_app PRIVATE pcap_iface_mgr)
```

Include headers directly:

```cpp
#include "interface_manager.hpp"
```

## Discover interfaces

```cpp
std::string error;
const auto interfaces = pcap_iface_mgr::discover_interfaces(&error);
if (!error.empty()) {
  // handle discovery error
}

for (const auto& info : interfaces) {
  // info.name, info.mac, info.ipv4
}
```

## Capture packets

```cpp
#include "interface_manager.hpp"
#include <atomic>
#include <cstdio>
#include <vector>

pcap_iface_mgr::InterfaceManager mgr;
mgr.refresh();

auto* session = mgr.find("eth0");
if (session == nullptr) {
  return;
}

if (session->set_filter("udp port 5000") != pcap_iface_mgr::Status::Ok) {
  std::fprintf(stderr, "filter error: %s\n", session->last_error().c_str());
  return;
}

if (session->open() != pcap_iface_mgr::Status::Ok) {
  std::fprintf(stderr, "open error: %s\n", session->last_error().c_str());
  return;
}

session->start_capture([](pcap_iface_mgr::InterfaceSession& s,
                          const pcap_iface_mgr::CapturedPacket& packet,
                          void* user) {
  auto* count = static_cast<std::atomic<uint64_t>*>(user);
  count->fetch_add(1);
  // packet.data is only valid during this callback.
  (void)s;
  (void)packet;
}, nullptr);

// Later, from a thread other than the capture callback:
mgr.close("eth0");
```

## Direct frame injection

```cpp
auto* session = mgr.find("eth0");
std::vector<uint8_t> frame = { /* complete Ethernet frame */ };
const auto status =
    session->send(frame.data(), static_cast<uint32_t>(frame.size()));
if (status != pcap_iface_mgr::Status::Ok) {
  std::fprintf(stderr, "inject error: %s\n", session->last_error().c_str());
}
```

`send()` requires an open interface, a non-empty frame, and a frame length of at
most `kMaxCaptureBytes` (2048).

## Transmit with worker threads

```cpp
#include "interface_manager.hpp"
#include <atomic>
#include <vector>

struct TxState {
  std::vector<std::vector<uint8_t>> frames;
  size_t next = 0;
  std::atomic<uint64_t> injected{0};
};

TxState state;
state.frames.push_back({ /* frame 1 */ });
state.frames.push_back({ /* frame 2 */ });

mgr.start_transmit("eth0", 2,
    [](pcap_iface_mgr::InterfaceSession&,
       pcap_iface_mgr::TransmitFrame& frame,
       void* user) {
      auto* tx = static_cast<TxState*>(user);
      if (tx->next >= tx->frames.size()) {
        return false; // stop this worker
      }
      frame.bytes = tx->frames[tx->next++];
      frame.period_us = 1000; // pacing after injection
      return true;
    },
    &state,
    [](pcap_iface_mgr::InterfaceSession&,
       const uint8_t*,
       uint32_t,
       bool injected,
       void* user) {
      if (injected) {
        static_cast<TxState*>(user)->injected.fetch_add(1);
      }
    });

// Stop and join all workers from outside callbacks:
mgr.stop_transmit("eth0");
```

If a provider throws an exception, that worker records a TX error, sets
`last_error()`, and exits.

## Read per-interface statistics

```cpp
auto* session = mgr.find("eth0");
if (session != nullptr) {
  const pcap_iface_mgr::PacketStats& stats = session->stats();
  const uint64_t rx_packets = stats.total_rx_packets();
  const uint64_t rx_bytes = stats.total_rx_bytes();
  const uint64_t rx_wire_bytes = stats.total_rx_wire_bytes();
  const uint64_t rx_bps = stats.rx_bits_per_second();
  const uint64_t oversize = stats.rx_oversize_packets();
  const uint64_t errors = stats.rx_errors() + stats.tx_errors();
  (void)rx_packets; (void)rx_bytes; (void)rx_wire_bytes;
  (void)rx_bps; (void)oversize; (void)errors;
}
```

## Configure automatic stats updates

```cpp
pcap_iface_mgr::InterfaceManager mgr;

// Defaults: update every 1000 ms over a 1000 ms bandwidth window.
mgr.start_stats_updates(500, 2000); // update every 500 ms, 2 s window
mgr.stop_stats_updates();
mgr.start_stats_updates(); // restart with 1000/1000 defaults
```

## Reload interfaces while preserving state

`refresh()` preserves sessions with matching names, including their stats and
filters, while closing and removing interfaces that disappeared:

```cpp
mgr.refresh();
```

After a refresh, re-check `find(name)` because removed sessions are destroyed.
