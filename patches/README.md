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


Problem and reproduction

This change addresses failures in the standalone router, investigated against Beckhoff/ADS commit 24e598a113edfdc0d34414bfefb847930d94cb87.

Two AdsDevice instances connect to the same target address and AMS Net ID, using runtime ports 851 and 852. They share one TCP connection.

After that connection fails, requests may return errors or time out, recreating one device may reuse the failed connection, and application shutdown may hang while destroying the connection.

The failures can be reproduced without a PLC using a loopback ADS peer:

1. Connect both devices and successfully read their state.
2. Inject a TCP reset, orderly closure, silent connection, or reset during a response.
3. Recreate one device while the other still holds its route.
4. Check recovery, pending-request completion and process shutdown.

1. Stop the receiver when a TCP read makes no progress

Socket::read() returns zero for some socket errors. AmsConnection::Receive() previously retried without reducing bytesToRead, allowing an endless receive loop.

The connection destructor shuts down the socket and joins the receiver. If the receiver never finishes, destruction can block while the router mutex is held, preventing other router operations.

The patch throws when a TCP receive returns zero. The existing receiver exception handler then terminates the receive loop.

This change is confined to AmsConnection::Receive(). It does not change Socket::read() or its UDP discovery/routing users.

2. Complete a claimed response when receiving its body fails

There is a separate hang when the connection breaks after receiving the AMS header but before completing the response body.

GetPending() has already consumed the response’s invoke ID. Consequently, AmsResponse::Wait() waits for the receiver to finish processing the response. If the receiver exits without notifying it, that wait can remain blocked.

The patch catches runtime socket failures in ReceiveFrame(), marks the connection unusable, notifies the claimed response with ADSERR_CLIENT_SYNCRESINVALID, and rethrows to terminate reception.

Other requests that have not been claimed by the receiver retain their existing timeout behavior.

3. Retain connection ownership for active requests

Replacing a route must not destroy connection storage still used by another request.

GetConnection() previously returned a raw pointer after releasing the router lock. A request could then be waiting on an AmsResponse owned by that connection.

The patch makes the router hold shared connection ownership and return an owning reference to callers. An active request retains its original connection until the call finishes.

The existing route reference count remains responsible for device registrations. Shared ownership separately protects the connection’s memory lifetime.

Existing requests are not transferred or replayed: they finish on the old connection, or return an error/timeout. Subsequent requests use the replacement route.

4. Avoid reusing failed or unresponsive connections during explicit reconnect

Matching the target address alone is insufficient to decide whether a connection should be reused.

The patch excludes connections whose receiver has ended. It also records request timeouts so an open-but-silent connection can be replaced when a device explicitly reconnects. A successful request clears that timeout marker.

When a replacement is established, routes referencing the old connection move to it with their existing route reference counts. Active calls can still retain the old connection safely.

A timeout itself does not shut down the shared transport, initiate an automatic reconnect, or replay an operation.

Validation

Testing used Windows x64, MSVC Release with /MT, and a read-only loopback ADS peer.

| Scenario | Unpatched baseline | Revised patches |
|---|---|---|
| Idle connection | Pass | Pass |
| Fragmented valid responses | Pass | Pass |
| 851 times out while 852 remains healthy | Pass | Pass |
| Orderly closure followed by reconnect | Fail | Pass |
| TCP reset followed by reconnect | Fail | Pass |
| Open but silent connection | Fail | Pass |
| Reset during a response body | Hang | Pass |
| Reconnect with another request pending | Fail | Pass |
| Healthy delayed request completes during reconnect | Not in initial baseline | Pass |

The baseline mid-response test reached its eight-second watchdog with approximately 7.56 seconds of process CPU time.

All nine cases passed against the rebuilt package. Thirty additional failure/concurrency cases passed against the locally built revised archive.

Scope and review points

- No automatic operation replay, including writes.
- No detached threads or forced process exit.
- No application changes are required for these fixes.
- The public ADS operations and wire format are unchanged.
- Internal router headers change and must match the rebuilt library.
- The timeout marker expresses suitability for reuse, not definitive TCP failure; this recovery policy deserves explicit maintainer review.
- Linux, real TwinCAT restart/network tests, notification recovery and sanitizer validation have not been completed.

