# Behavior and Limitations

## Capture behavior

- Uses libpcap with `snaplen=2048`, promiscuous mode, immediate mode, and
  nonblocking reads.
- One capture thread is started per interface by `start_capture()`.
- The capture callback is invoked on that capture thread after `PacketStats`
  records the received frame.
- `CapturedPacket::data` points to a reusable capture buffer owned by the
  session and is valid only during the callback.
- `rx_oversize_packets` increments when a capture record has a captured length
  above `kMaxCaptureBytes` (2048) and that record is dropped.
- The library does **not** track original wire length separately from captured
  length. Because the capture snaplen is 2048, libpcap may truncate larger wire
  frames to 2048 bytes; there is no captured-vs-original length distinction.

## Filters

- `InterfaceSession::set_filter()` and `InterfaceManager::set_filter()` compile
  the BPF expression against a dead Ethernet handle, so invalid filters can be
  rejected before an interface is opened.
- If a pcap handle is open, the filter is also installed on the live handle.
- A filter configured before `open()` is re-applied when the interface opens.

## Transmit behavior

- `start_transmit()` starts `thread_count` workers (must be >= 1).
- Each worker repeatedly calls the `TransmitProvider` until it returns `false`.
- `TransmitFrame::bytes` contains the complete raw Ethernet frame; `period_us`
  controls the sleep after handling the frame.
- If `frame.bytes` is empty, no packet is injected, but `period_us` still applies.
- Returning `false` stops the worker, but `transmit_active()` remains true until
  `stop_transmit()` (or `close()`) is called. Call `stop_transmit()` to set the
  interface inactive and join all workers.
- `send()` and transmit workers use `pcap_inject()`. Failed injections increment
  `tx_errors` and update `last_error()`.
- Frames longer than 2048 bytes are rejected by `send()` and count as TX errors.
- Provider exceptions are caught by the worker, count as a TX error, set
  `last_error()`, and stop that worker.

## Statistics

- Each `InterfaceSession` owns a `PacketStats` object; `PacketStats` accessors
  are protected by an internal mutex.
- Wire-byte accounting adds 24 bytes per frame (8-byte preamble + 4-byte FCS +
  12-byte inter-frame gap).
- Bandwidth values are wire-bit rates derived from a coarse 10 ms ring for
  recent history; `GetRxWireMbps()`/`GetTxWireMbps()` expose series data.
- `InterfaceManager` starts automatic bandwidth updates in its constructor with
  a 1000 ms period and 1000 ms window. Both are configurable; stopping and
  restarting restores defaults.
- `InterfaceManager::interfaces()` returns sessions in name-sorted map order.
  Use `discover_interfaces()` for libpcap enumeration order.

## Threading and lifetime rules

- `InterfaceManager` and `InterfaceSession` protect their internal state with
  mutexes and are intended to be used from multiple threads.
- `InterfaceSession*` returned by `find()` stays valid until `refresh()` removes
  that interface or the manager is destroyed.
- Do **not** call `close()`, `stop_capture()`, `stop_transmit()`, or destroy the
  manager/session from inside a capture callback or transmit provider. Those
  operations join the calling thread and would deadlock; stop from another
  thread instead.
- Capture callbacks must copy packet bytes if the data is needed after the
  callback returns.
- `InterfaceManager::~InterfaceManager()` stops the stats thread and closes all
  sessions, which joins capture/transmit threads.

## Platform and scope limits

- Linux-only implementation: uses `ifreq` ioctls, Linux ethtool ioctls,
  `AF_PACKET`/libpcap behavior, and `pcap_inject()`.
- Capture requires `CAP_NET_RAW`/`CAP_NET_ADMIN` (or root) in the target
  environment.
- GRO/LRO disable is best-effort and restored on close when the library changed
  the setting.
- This library intentionally does not parse packets, build protocol headers, or
  make application policy decisions; those remain application-owned.
- There is currently no installed `find_package()`/pkg-config configuration.
  Consumers should use `add_subdirectory()` or install paths manually until that
  is added (tracked in `TODO.txt`).
