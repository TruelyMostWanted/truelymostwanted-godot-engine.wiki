# HTTPServer

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#671](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/671) [#923](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/923)

**Inherits:** RefCounted < Object

A small HTTP server for HTTP and HTTPS, polled by the engine every frame.

Guide: [[HTTP-Server]].

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
5\. [Enumerations](#enumerations)<br>
6\. [Property Descriptions](#property-descriptions)<br>
7\. [Method Descriptions](#method-descriptions)<br>
8\. [Example](#example)<br>
9\. [Guides](#guides)
<!-- /toc -->

## Description
[HTTPServer] answers HTTP/1.0 and HTTP/1.1 requests on one port, for example OAuth callbacks, local tool APIs or a remote control from a phone on the same network. It is built on [TCPServer]. Connections are kept for further requests unless `keep_alive` is off; a body is read only with `Content-Length`.

Register a handler per method and path with `add_route`. A handler receives an [HTTPServerRequest] and an [HTTPServerResponse] and answers with `HTTPServerResponse.send` or its variants. It may keep the response and send later. Requests that match no route go to `request_received`, or get `404` if nothing is connected to it.

While the server listens, the engine polls it once per frame after `MainLoop._process`. All listening servers share a budget of 2 ms per frame; a running handler is never cut. Handlers and `poll` run on the main thread only. In C++ and GDExtension, hold the server in a `Ref`.

Security: binds to `127.0.0.1` by default and serves only requests whose `Host` header is in `allowed_hosts`. HTTPS with `tls_options` in `listen`.

Not available on the web: `listen` returns `ERR_UNAVAILABLE`, `is_available` returns `false`.

## Properties
| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.0 | PackedStringArray | allowed_hosts | `PackedStringArray("localhost", "127.0.0.1")` |
| 0.3.0 | String | file_root | `""` |
| 0.3.0 | bool | keep_alive | `true` |
| 0.3.0 | float | keep_alive_timeout | `5.0` |
| 0.3.0 | int | max_body_size | `1048576` |
| 0.3.0 | int | max_connections | `32` |
| 0.3.0 | int | max_connections_per_address | `8` |
| 0.3.0 | int | max_header_size | `8192` |
| 0.3.0 | int | max_requests_per_connection | `100` |
| 0.3.0 | float | request_timeout | `10.0` |
| 0.3.0 | float | response_timeout | `30.0` |

## Methods
| Version | Return | Method |
|---|---|---|
| 0.3.0 | void | `add_route(method: HTTPClient.Method, pattern: String, callable: Callable)` |
| 0.3.0 | int (Error) | `listen(port: int, bind_address: String = "127.0.0.1", tls_options: TLSOptions = null)` |
| 0.3.0 | void | `poll()` |
| 0.3.0 | void | `remove_route(method: HTTPClient.Method, pattern: String)` |
| 0.3.0 | void | `stop()` |
| 0.3.0 | int | `get_local_port() const` |
| 0.3.0 | bool | `is_available() static` |

## Signals
- `request_failed(remote_address: String, status_code: int)`
- `request_received(request: HTTPServerRequest, response: HTTPServerResponse)`

## Enumerations
None.

## Property Descriptions
- **allowed_hosts**: host names a request's `Host` header may have, compared without case and without the port. Other requests get `403`. An empty array turns the check off.
- **file_root**: the `res://` or `user://` folder `HTTPServerResponse.send_file` serves from; no path can leave it. Empty turns `send_file` off. A response keeps the root it had when its request arrived.
- **keep_alive**: if `true`, a connection waits for the next request after an answer (`Connection: keep-alive`). A client's `Connection: close`, an HTTP/1.0 request without `keep-alive`, the last request of `max_requests_per_connection` and every error the server answers itself (except `404` and `405`) close it.
- **keep_alive_timeout**: seconds a kept connection may idle; then it is closed without a status and without `request_failed`. Then `request_timeout` applies. Must be above `0`.
- **max_body_size**: largest request body in bytes. A larger `Content-Length` gets `413` before the body is read.
- **max_connections**: connections served at the same time. Further clients wait in the listen backlog.
- **max_connections_per_address**: open connections one client address may have, kept ones included; `0` turns the limit off. A further connection is closed at once without a status; `request_failed` reports it with status `0`, at most once per address and second.
- **max_header_size**: largest request line plus headers in bytes. Larger gets `431`.
- **max_requests_per_connection**: requests answered on one connection when `keep_alive` is on; the last answer has `Connection: close`. At least `1`.
- **request_timeout**: seconds from accepting a connection until the request is complete (`408` if slower), and from the first byte of a further request on a kept connection (the TLS handshake counts), and from `send` until the answer is written. Must be above `0`.
- **response_timeout**: seconds from calling a handler until it sends; then the server answers `500`. `0` turns it off.

## Method Descriptions
- **add_route**: calls the callable for every request with the method whose path matches the pattern. `{name}` segments match one non-empty segment and go to `HTTPServerRequest.parameters`. A second call with the same method and pattern replaces the handler. HEAD uses the GET route unless a HEAD route exists. Other methods on a matching path get `405` with `Allow`, except OPTIONS, which goes to `request_received`. If the callable fails, the server answers `500`.
- **get_local_port**: returns the listening port, or `0` if not listening. After `listen(0)` it is the port the system chose.
- **is_available**: `false` on the web, `true` elsewhere.
- **listen**: starts listening on the port (`0` = system choice) and the bind address (an IP or `"*"` for every interface). With `tls_options` (from `TLSOptions.server()`) every connection is HTTPS; client options return `ERR_INVALID_PARAMETER`, a build without TLS `ERR_UNAVAILABLE`. A plain HTTP request on a TLS port is closed without an answer. Returns `ERR_ALREADY_IN_USE` if already listening (`ERR_ALREADY_RUNNING` with `application/run/specific_errors` on), `ERR_UNAVAILABLE` on the web, or the error of `TCPServer.listen`. Prints a warning for a non-loopback address while `allowed_hosts` has its default.
- **poll**: accepts, reads, calls handlers and writes. The engine calls it every frame, so only call it yourself for an answer within the same frame. No time budget. Main thread only.
- **remove_route**: removes the route for the method and pattern.
- **stop**: stops listening and closes every connection. Later `send` calls on an unanswered response return `ERR_UNAVAILABLE` (`ERR_CLOSED` with `application/run/specific_errors` on). The server also stops when its last reference is dropped.

## Example
See [[HTTP-Server]]. Callback from the test project:

<!-- embed: minimal-test-projects/http-server/scripts/gd/Example.gd#L34-L35 -->
```gdscript
func _ask(path: String, tls_options: TLSOptions) -> String:
    var client := HTTPClient.new()
```
<sub>[`minimal-test-projects/http-server/scripts/gd/Example.gd`, lines 34–35](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/blob/main/minimal-test-projects/http-server/scripts/gd/Example.gd#L34-L35)</sub>
<!-- /embed -->

<!-- embed: minimal-test-projects/http-server/scripts/cs/Example.cs#L43-L47 -->
```csharp
client.ConnectToHost("127.0.0.1", _server.GetLocalPort(), tlsOptions);
while (client.GetStatus() is HttpClient.Status.Connecting or HttpClient.Status.Resolving)
{
    client.Poll();
    await ToSignal(GetTree(), SceneTree.SignalName.ProcessFrame);
```
<sub>[`minimal-test-projects/http-server/scripts/cs/Example.cs`, lines 43–47](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/blob/main/minimal-test-projects/http-server/scripts/cs/Example.cs#L43-L47)</sub>
<!-- /embed -->

Issues: #687, #688, #718, #719

## Guides

- No guide yet.
