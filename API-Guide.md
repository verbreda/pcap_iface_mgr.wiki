# API Guide

Public headers are installed directly under `include/`:

```cpp
#include "interface_manager.hpp"
#include "interface_session.hpp"
#include "packet_stats.hpp"
#include "types.hpp"
```

All types live in namespace `pcap_iface_mgr`.

## Types (`types.hpp`)

### `InterfaceInfo`

```cpp
struct InterfaceInfo {
  std::string name;
  MacAddress mac;
  Ipv4Address ipv4;
};
```

Returned by `discover_interfaces()` and `InterfaceManager::interfaces()`.

### `CapturedPacket`

```cpp
struct CapturedPacket {
  const uint8_t* data;
  uint32_t length;
  struct timeval timestamp;
};
```

`data` points to the capture thread's reusable buffer and is valid only for the
duration of the capture callback. Copy the bytes if they need to outlive it.

### `TransmitFrame`

```cpp
struct TransmitFrame {
  std::vector<uint8_t> bytes;
  uint32_t period_us;
};
```

`period_us` is the pacing delay applied after the frame is handled. Set
`period_us = 0` to transmit without sleeping.

### Callback aliases

- `CaptureCallback`: `void(InterfaceSession&, const CapturedPacket&, void*)`
- `TransmitProvider`: `bool(InterfaceSession&, TransmitFrame&, void*)`
- `TransmitResultCallback`: `void(InterfaceSession&, const uint8_t*, uint32_t, bool injected, void*)`

## Discovery

```cpp
std::vector<InterfaceInfo> discover_interfaces(std::string* error = nullptr);
```

Enumerates interfaces with libpcap in libpcap enumeration order. On failure
returns an empty vector and writes an error string when `error` is non-null.

## `InterfaceManager` (`interface_manager.hpp`)

The manager owns all `InterfaceSession` objects and an automatic stats-update
thread. It is non-copyable.

### Lifecycle and discovery

| Method | Description |
| --- | --- |
| `Status refresh()` | Re-discovers interfaces. Existing sessions are preserved by name (stats/filter survive); removed interfaces are closed and destroyed. |
| `std::vector<InterfaceInfo> interfaces() const` | Returns current sessions in name-sorted order. |
| `bool has_interface(const std::string& name) const` | Checks whether a session exists. |
| `InterfaceSession* find(const std::string& name)` | Returns the session for an interface name, or `nullptr`. The pointer is valid until `refresh()` removes the session or the manager is destroyed. |

### Open, close, capture, transmit, filters

| Method | Description |
| --- | --- |
| `Status open(const std::string& name)` | Opens the pcap handle for the interface. Does not start capture. |
| `Status close(const std::string& name)` | Stops capture/transmit workers and closes the pcap handle. |
| `void close_all()` | Closes all sessions. |
| `Status start_capture(const std::string& name, CaptureCallback, void* user)` | Starts one capture thread. The interface must already be open. |
| `void stop_capture(const std::string& name)` | Stops and joins the capture thread. |
| `Status start_transmit(const std::string& name, uint32_t thread_count, TransmitProvider, void* user, TransmitResultCallback = nullptr)` | Starts transmit workers. The interface must already be open and `thread_count` must be at least 1. |
| `void stop_transmit(const std::string& name)` | Sets transmit inactive and joins the transmit workers. |
| `Status set_filter(const std::string& name, const std::string& filter_expression)` | Validates a BPF filter and, if open, installs it on the live handle. |

### Statistics scheduling

| Method | Description |
| --- | --- |
| `void start_stats_updates(uint32_t period_ms = 1000, uint32_t window_ms = 1000)` | Starts or reconfigures automatic background updates. Zero values are normalized to 1000. |
| `void stop_stats_updates()` | Stops the background stats thread. |
| `bool stats_updates_active() const` | Whether the background stats thread is active. |
| `uint32_t stats_update_period_ms() const` | Current update cadence. |
| `uint32_t stats_update_window_ms() const` | Current bandwidth window. |
| `void update_stats(uint32_t window_ms = 1000)` | Performs one manual bandwidth update for all sessions. |
| `const std::string& last_error() const` | Last manager-level error message. |

The manager constructor starts automatic stats updates with the `1000/1000`
defaults.

## `InterfaceSession` (`interface_session.hpp`)

Each session owns one pcap handle and one `PacketStats` instance.

### Interface information

- `const std::string& name() const`
- `MacAddress mac() const`
- `Ipv4Address ipv4() const`
- `void update_addresses(MacAddress mac, Ipv4Address ipv4)`

### pcap lifecycle

- `Status open()` — configures `snaplen=2048`, promiscuous mode, immediate
  mode, applies any pre-configured filter, and sets nonblocking mode.
- `Status close()` — stops capture and transmit, closes the handle, and restores
  GRO/LRO settings changed by the library.
- `bool is_open() const`
- `std::string last_error() const`

### Capture and transmit

- `Status start_capture(CaptureCallback callback, void* user)`
- `void stop_capture()`
- `bool capture_active() const`
- `Status start_transmit(uint32_t thread_count, TransmitProvider provider, void* user, TransmitResultCallback result_callback = nullptr)`
- `void stop_transmit()`
- `bool transmit_active() const`
- `Status send(const uint8_t* data, uint32_t length)` — injects one complete
  raw Ethernet frame via `pcap_inject()`. Frames must be non-empty and at most
  `kMaxCaptureBytes` (2048) bytes.

### Filters

- `Status set_filter(const std::string& filter_expression)` — compiles the BPF
  filter against a dead Ethernet handle so it can be validated before open, and
  installs it on the live handle if open.

### Statistics

- `PacketStats& stats()`
- `const PacketStats& stats() const`

## `PacketStats` (`packet_stats.hpp`)

Thread-safe per-interface statistics.

### Mutation

- `AddRxPacket(uint32_t frame_len_bytes)`
- `AddTxPacket(uint32_t frame_len_bytes)`
- `AddOversizePacket()`
- `AddRxError()`
- `AddTxError()`
- `Clear()`
- `UpdateBandwidth(uint32_t window_ms)`

### Read-only accessors

- Packet/byte counters: `total_rx_packets()`, `total_tx_packets()`,
  `total_rx_bytes()`, `total_tx_bytes()`
- Wire byte counters: `total_rx_wire_bytes()`, `total_tx_wire_bytes()`
  (adds 24 bytes per frame for preamble/FCS/IFG overhead)
- Error/oversize counters: `rx_oversize_packets()`, `rx_errors()`, `tx_errors()`
- Bandwidth: `rx_bits_per_second()`, `tx_bits_per_second()`,
  `peak_rx_bits_per_second()`, `peak_tx_bits_per_second()`
- `age_ms()`
- `GetRxWireMbps(double* out_mbps, uint32_t points, uint64_t window_ms)`
- `GetTxWireMbps(double* out_mbps, uint32_t points, uint64_t window_ms)`
- Static helper: `WireBytesFromFrame(uint32_t frame_len_bytes)`

## Constants

`pcap_iface_mgr::kMaxCaptureBytes` is `2048`.
