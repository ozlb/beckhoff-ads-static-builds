# AdsLib fixes

Patches applied by both workflows (input `apply_fixes`, default on) to the upstream
[Beckhoff/ADS](https://github.com/Beckhoff/ADS) source before building, in file-name order. Each patch
is made against upstream commit `24e598a113edfdc0d34414bfefb847930d94cb87` (upstream `master` on
2026-11-27). The workflow fails if a patch does not apply to the selected `ads_ref`; then update or drop
the patch (drop it if upstream fixed the problem). The applied patches and their SHA-256 are listed in
`build-info.txt` (`fixes=`) and copied into the artifact under `patches/`.

## 0001-amsconnection-receive-ends-on-socket-error.patch

**Problem.** When the TCP connection to the target breaks with an error other than `WSAESHUTDOWN` /
`WSAECONNABORTED` (Linux: `ENOTCONN` / `ECONNABORTED`), for example `WSAECONNRESET` after TwinCAT restarts
on the target or `WSAETIMEDOUT` after a network loss, `Socket::read()` logs the error and returns 0.
`AmsConnection::Receive()` retries in `while (bytesToRead)`, so the receiver thread loops forever at full
CPU and never ends. Every request then fails with `-1` (socket write failed). When the application drops
its `AdsDevice`, `AmsRouter::DelRoute()` destroys the `AmsConnection` while holding the router mutex, and
`~AmsConnection()` hangs in `receiver.join()`. From then on every AdsLib call that needs the router mutex
blocks: reconnecting is impossible and the application cannot exit.

**Fix.** `AmsConnection::Receive()` throws `std::runtime_error("connection lost: socket read failed")` when
`Socket::read()` returns 0. `AmsConnection::TryRecv()` already catches `std::runtime_error`, so the
receiver thread ends, the connection can be destroyed and a new `AdsDevice` opens a new TCP connection.
`Socket::read()` itself is unchanged, so the UDP service path (`GetRemoteAddress`, `AddRemoteRoute`)
behaves as before. Pending requests on the dead connection end with `ADSERR_CLIENT_SYNCTIMEOUT` at their
deadline.

## 0002-router-replaces-dead-connection.patch

Needs 0001 (a broken connection must end its receiver thread to count as dead).

**Problem.** AdsLib opens one TCP connection per target address and shares it between all `AdsDevice`
objects for that target, for example two PLC runtimes on one IPC (ports 851 and 852). When that connection
breaks, nothing removes it from the router: `AmsRouter::AddRoute()` hands the same dead connection to every
new `AdsDevice` for that address (`IsConnectedTo` still matches), and it is only destroyed when the
reference count of all devices reaches 0 at the same time. With two devices that reconnect independently
this never happens, so neither device can reconnect (every request fails with `-1` or
`ADSERR_CLIENT_SYNCTIMEOUT`) until the application restarts.

**Fix (revised after fault testing).**

- `IsAlive()` excludes connections whose receiver ended or whose last request timed out. A successful request clears the timeout flag. This marks a connection as replaceable on an explicit `AddRoute`; a timeout itself does not shut down a shared connection or retry an operation.
- `AddRoute` moves routes/reference counts to a usable connection. The router stores shared connection ownership and `GetConnection` gives each request its own reference. Removing old routes therefore cannot destroy a connection or its response storage while another request is using it.
- A runtime socket failure while receiving a claimed response marks the connection dead and notifies that response before leaving the receiver. Other, unclaimed requests finish through the existing request timeout. No detached threads or process-exit workaround is introduced.
- Healthy requests already using a retired connection can finish there. Later requests use the replacement route. Operations, particularly writes, are never replayed by these patches.

Local Windows Release validation: all nine transport tests passed, including the original eight acceptance cases and a delayed healthy request during reconnect. Thirty repeated mid-response-reset, healthy-overlap and single-runtime cases also passed. See `tests/README.md`. The revised patch still needs the published workflow rebuild; application dependencies have not been replaced. Notification resubscription and real PLC interoperability are outside this transport test coverage.

The header changes (`AmsConnection.h`, `AmsRouter.h`) are part of the artifact; use the headers of the same
build as the archive.
