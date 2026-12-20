# HTTP Server

> [!IMPORTANT]
> **VERSION:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#671](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/671) [!698](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/698) [!726](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/726)

What it is in one or two sentences. [HTTPServer] answers HTTP/1.0 and HTTP/1.1 requests, plain or over TLS (HTTPS), on one port, polled by the engine every frame, so a game can receive an OAuth callback or serve a small local tool API without a poll loop. Related: [[Class-HTTPServer]], [[Class-HTTPServerRequest]], [[Class-HTTPServerResponse]].

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Use it](#use-it)<br>
&emsp;3.1\. [GDScript](#gdscript)<br>
&emsp;3.2\. [HTTPS, keep-alive and files](#https-keep-alive-and-files)<br>
&emsp;3.3\. [C#](#c)<br>
&emsp;3.4\. [C++ (GDExtension)](#c-gdextension)<br>
4\. [Example](#example)<br>
5\. [Further](#further)<br>
&emsp;5.1\. [Platforms](#platforms)<br>
6\. [Measurements](#measurements)
<!-- /toc -->

## Where you see it
TODO: no editor screenshot yet. Game profile: a script in the scene tree that holds the server in a variable.

## Data model and files
- Nothing is stored on disk. A server is a `RefCounted` object: keep it in a variable while it listens.
- Requests are matched to routes by method and path pattern, for example `"/callback"` or `"/items/{id}"`.
- Connections are kept open for further requests (`keep_alive`, default on) until `keep_alive_timeout` or `max_requests_per_connection`. Errors the server answers itself close the connection. A body is read only with `Content-Length`.
- `file_root` (`res://` or `user://`) is the folder `HTTPServerResponse.send_file()` serves from; empty = off.

## Use it
Example data for the whole page: a loopback server on port 8080 with a `GET /callback?code=...` route.

### GDScript
```gdscript
var server := HTTPServer.new()

func _ready():
	server.add_route(HTTPClient.METHOD_GET, "/callback", _on_callback)
	var error := server.listen(8080)
	if error != OK:
		print("Could not listen: ", error_string(error))

func _on_callback(request: HTTPServerRequest, response: HTTPServerResponse):
	response.send_text(200, "Signed in as %s" % request.query.get("code", ""))
```
### HTTPS, keep-alive and files
```gdscript
var crypto := Crypto.new()
var key := crypto.generate_rsa(2048)
var certificate := crypto.generate_self_signed_certificate(key, "CN=localhost")
server.keep_alive_timeout = 5.0
server.max_requests_per_connection = 100
server.max_connections_per_address = 8
server.file_root = "user://web"
server.add_route(HTTPClient.METHOD_GET, "/files/{name}", func(request, response):
	response.send_file(200, request.parameters["name"]))
server.listen(8443, "127.0.0.1", TLSOptions.server(key, certificate))
```
C#: `_server.Listen(8443, "127.0.0.1", TlsOptions.Server(key, certificate))`, `_server.FileRoot = "user://web"`, `response.SendFile(200, name)`. `request.secure` is `true` over TLS.

- `send_file()` path is relative to `file_root`. An empty or absolute path, any `:`, a backslash or a `..` segment is refused. A refused path, a missing file or a folder, or an empty `file_root` answers `404`. The file is sent in 64 KiB chunks.
- A plain HTTP request on a TLS port is closed without an answer. `listen()` returns `ERR_INVALID_PARAMETER` for client TLS options and `ERR_UNAVAILABLE` without TLS support.

### C#
```csharp
private HttpServer _server = new HttpServer();

public override void _Ready()
{
	_server.AddRoute(HttpClient.Method.Get, "/callback", Callable.From<HttpServerRequest, HttpServerResponse>(OnCallback));
	Error error = _server.Listen(8080);
	if (error != Error.Ok)
	{
		GD.Print("Could not listen: ", error);
	}
}

private void OnCallback(HttpServerRequest request, HttpServerResponse response)
{
	string code = request.Query.TryGetValue("code", out Variant value) ? value.AsString() : "";
	response.SendText(200, $"Signed in as {code}");
}
```
### C++ (GDExtension)
Not built: written from the API of the class pages, no test project code yet, not compiled.
```cpp
Ref<HTTPServer> server;

void MyNode::_ready() {
	server.instantiate();
	server->add_route(HTTPClient::METHOD_GET, "/callback", callable_mp(this, &MyNode::_on_callback));
	Error error = server->listen(8080);
}
```

![Editor Output panel: listen OK, response 200 with the signed-in name, then the same over TLS with secure: true](images/HTTP-Server/http-and-https-example.png)

## Example
Full example from the test project, the snippets above in order (it answers its own request once and quits):

GDScript:
<!-- embed: minimal-test-projects/http-server/scripts/gd/Example.gd#L5-L35 -->
```gdscript
var server := HTTPServer.new()


func _ready() -> void:
    # Answer a route
    server.add_route(HTTPClient.METHOD_GET, "/callback", _on_callback)
    var error := server.listen(0)
    print("listen: ", error_string(error))

    # Ask it once from the same process (the engine polls the server every frame)
    print("response: ", await _ask("/callback?code=abc", null))
    server.stop()

    # HTTPS: the game makes its own key and self-signed certificate
    var crypto := Crypto.new()
    var key := crypto.generate_rsa(2048)
    var certificate := crypto.generate_self_signed_certificate(key, "CN=localhost")
    error = server.listen(0, "127.0.0.1", TLSOptions.server(key, certificate))
    print("listen with TLS: ", error_string(error))
    # A client that trusts this certificate; client_unsafe() skips the check for this example only
    print("response over HTTPS: ", await _ask("/callback?code=abc", TLSOptions.client_unsafe()))
    server.stop()
    get_tree().quit()


func _on_callback(request: HTTPServerRequest, response: HTTPServerResponse) -> void:
    response.send_text(200, "Signed in as %s (secure: %s)" % [request.query.get("code", ""), request.secure])


func _ask(path: String, tls_options: TLSOptions) -> String:
    var client := HTTPClient.new()
```
<sub>[`minimal-test-projects/http-server/scripts/gd/Example.gd`, lines 5–35](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/blob/main/minimal-test-projects/http-server/scripts/gd/Example.gd#L5-L35)</sub>
<!-- /embed -->

C#:
<!-- embed: minimal-test-projects/http-server/scripts/cs/Example.cs#L8-L47 -->
```csharp
{
    private readonly Godot.HttpServer _server = new();

    public override async void _Ready()
    {
        // Answer a route
        _server.AddRoute(HttpClient.Method.Get, "/callback", Callable.From<HttpServerRequest, HttpServerResponse>(OnCallback));
        Error error = _server.Listen(0);
        GD.Print("listen: ", error);

        // Ask it once from the same process (the engine polls the server every frame)
        GD.Print("response: ", await Ask("/callback?code=abc", null));
        _server.Stop();

        // HTTPS: the game makes its own key and self-signed certificate
        var crypto = new Crypto();
        CryptoKey key = crypto.GenerateRsa(2048);
        X509Certificate certificate = crypto.GenerateSelfSignedCertificate(key, "CN=localhost");
        error = _server.Listen(0, "127.0.0.1", TlsOptions.Server(key, certificate));
        GD.Print("listen with TLS: ", error);
        // A client that trusts this certificate; ClientUnsafe() skips the check for this example only
        GD.Print("response over HTTPS: ", await Ask("/callback?code=abc", TlsOptions.ClientUnsafe()));
        _server.Stop();
        GetTree().Quit();
    }

    private void OnCallback(HttpServerRequest request, HttpServerResponse response)
    {
        string code = request.Query.TryGetValue("code", out var value) ? (string)value : "";
        response.SendText(200, $"Signed in as {code} (secure: {(request.Secure ? "true" : "false")})");
    }

    private async Task<string> Ask(string path, TlsOptions tlsOptions)
    {
        var client = new HttpClient();
        client.ConnectToHost("127.0.0.1", _server.GetLocalPort(), tlsOptions);
        while (client.GetStatus() is HttpClient.Status.Connecting or HttpClient.Status.Resolving)
        {
            client.Poll();
            await ToSignal(GetTree(), SceneTree.SignalName.ProcessFrame);
```
<sub>[`minimal-test-projects/http-server/scripts/cs/Example.cs`, lines 8–47](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/blob/main/minimal-test-projects/http-server/scripts/cs/Example.cs#L8-L47)</sub>
<!-- /embed -->

Test project folder: [http-server](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/http-server) (scenes `example_gd`, `example_cs`; API tests `test_gd`, `test_cs`).

## Further
- Security: the server binds to `127.0.0.1` by default and serves only requests whose `Host` header is in `allowed_hosts`. A non-loopback bind is for trusted networks only; `max_connections_per_address` (8, `0` = off) limits open connections per client address; clients behind one NAT share it. HTTPS needs `tls_options` in `listen()`.
- Limits: `max_body_size` 1 MiB, `max_header_size` 8 KiB, `max_connections` 32, `max_connections_per_address` 8, `keep_alive_timeout` 5 s, `max_requests_per_connection` 100, `request_timeout` 10 s (the TLS handshake counts against it), `response_timeout` 30 s (0 turns it off).
- Frame budget: all listening servers share 2 ms per frame in the engine poll; a running handler is never cut. `poll()` has no budget.
- Handlers and `poll()` run on the main thread only.
- Percent decoding: the server decodes `path`, `query` and `get_form()` with its own decoder, which prints no error for invalid UTF-8 from a client. A query key or value that is not valid UTF-8 stays as received; a path segment that does not decode gets `400`.
- Script errors: a GDScript runtime error in a handler cannot be seen by the server. It looks like a handler that keeps the response, so the client gets `500` only after `response_timeout`; with `response_timeout = 0` it waits until `stop()`.
- Client that leaves: while a handler runs, the server does not check the socket, so a half-closed request (FIN, as `nc -N` sends) still gets its answer. A client that really left is noticed when the answer is written: `send()` returns `OK`, then `request_failed` passes `0`.
- Malformed `Host`: a port that is not empty or `:` plus 1 to 5 digits gets `400`, also with an empty `allowed_hosts`.
- `get_text()` on invalid UTF-8 returns `""` without an error, so `get_json()` returns `null` and `get_form()` an empty dictionary.
- Related classes: [[Class-HTTPServer]], [[Class-HTTPServerRequest]], [[Class-HTTPServerResponse]].
- Issues: #687 (parent #679; plan and contract in #686), #688 (HTTPS), #718 (keep-alive), #719 (per-address limit), #720 (`send_file`).

### Platforms
- Windows, Linux, macOS: supported.
- Android: the export needs the `INTERNET` permission; the server runs only while the app is in the foreground.
- iOS: the server runs only while the app is in the foreground.
- macOS sandboxed export: needs `codesign/entitlements/app_sandbox/network_server` in the export preset.
- Web: unavailable. `HTTPServer.is_available()` returns `false` and `listen()` returns `ERR_UNAVAILABLE`.

## Measurements
Machine: AMD Ryzen 9 9900X, 62 GB RAM, Windows 11, editor build (Mono). Timeouts were shortened for the test (1 to 2 s instead of 10 s and 30 s); the behaviour is the same.

| Case | Expected | Measured |
|---|---|---|
| `408` after `request_timeout` 1 s | about 1 s | 1.02 s |
| `500` after `response_timeout` 1 s | about 1 s | 1.02 s |
| Longest frame while sending 8 MiB | below 100 ms | 17 ms |
| `listen(0)` gives a free port | port != 0 | yes |
| Backlog of 50 connecting clients | not set in knowledge.md | 31 to 44 accepted per run (Windows, flaky); logged only |
| Console while the tests run | no errors | 0 ERROR; 4 WARNING, the intended `listen("*")` warning, one per call |

Tests: engine 2929 cases passed, 0 failed, 5 skipped; 20 HTTPServer cases with 471 assertions. Test project: example gd and cs passed; test gd 116 passed, 0 failed; test cs 116 passed, 0 failed.

Added for HTTPS, keep-alive, per-address limit and `send_file` (Windows 11, AMD Ryzen 9 9900X, 62 GiB RAM, editor build `target=editor`, Mono, `tests=yes`; server and client in one process on loopback):

| Case | Expected | Measured |
|---|---|---|
| HTTP, new connection per request (30 requests) | below 1 ms | 0.58 ms per request; server poll 0.07 ms |
| HTTPS (RSA 2048, self-signed), new connection per request (30) | a few ms more, handshake on the main thread | 10.98 ms per request; server poll 9.19 ms, longest poll 10.60 ms |
| GET, new connection per request (300) | open | 10.3 ms per request, 97 requests/s |
| GET, one kept connection (300, reconnect after 100) | faster than above | 0.126 ms per request, 7915 requests/s |
| Per-address count at accept | not measurable next to the accept | not measured separately; covered by the rows above (limit 8 on) |
| 64 MiB `send_file`, peak static memory | about 64 KiB plus head | 57.0 KiB above baseline; sent in 0.03 s |
| 64 MiB `send_file`, longest server poll | below 16.6 ms | 3.11 ms |
| Same file loaded whole | 64 MiB | +64.0 MiB |

Engine tests of the HTTPServer: 33 of 33 cases passed.

Not measured: write timeout (Windows takes 8 to 64 MiB in one send), web export, port 0 and backlog on other platforms.
