# HTTP Server

What it is in one or two sentences. [HTTPServer] answers plain HTTP/1.0 and HTTP/1.1 requests on one port, polled by the engine every frame, so a game can receive an OAuth callback or serve a small local tool API without a poll loop. Related: [[Class-HTTPServer]], [[Class-HTTPServerRequest]], [[Class-HTTPServerResponse]].

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Use it](#use-it)<br>
&emsp;3.1\. [GDScript](#gdscript)<br>
&emsp;3.2\. [C#](#c)<br>
&emsp;3.3\. [C++ (GDExtension)](#c-gdextension)<br>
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
- Every answer closes its connection (`Connection: close`). A body is read only with `Content-Length`.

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

## Example
Full example from the test project, the snippets above in order (it answers its own request once and quits):

GDScript:
<!-- embed: godot-project/http-server/scripts/gd/Example.gd#L5-L35 -->

C#:
<!-- embed: godot-project/http-server/scripts/cs/Example.cs#L8-L47 -->

Test project folder: [http-server](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/http-server) (scenes `example_gd`, `example_cs`; API tests `test_gd`, `test_cs`).

## Further
- Security: the server binds to `127.0.0.1` by default and serves only requests whose `Host` header is in `allowed_hosts`. A non-loopback bind is for trusted networks only; there is no per-client limit and no TLS (TLS is out of scope, see #688).
- Limits: `max_body_size` 1 MiB, `max_header_size` 8 KiB, `max_connections` 32, `request_timeout` 10 s, `response_timeout` 30 s (0 turns it off).
- Frame budget: all listening servers share 2 ms per frame in the engine poll; a running handler is never cut. `poll()` has no budget.
- Handlers and `poll()` run on the main thread only.
- Percent decoding: the server decodes `path`, `query` and `get_form()` with its own decoder, which prints no error for invalid UTF-8 from a client. A query key or value that is not valid UTF-8 stays as received; a path segment that does not decode gets `400`.
- Script errors: a GDScript runtime error in a handler cannot be seen by the server. It looks like a handler that keeps the response, so the client gets `500` only after `response_timeout`; with `response_timeout = 0` it waits until `stop()`.
- Client that leaves: while a handler runs, the server does not check the socket, so a half-closed request (FIN, as `nc -N` sends) still gets its answer. A client that really left is noticed when the answer is written: `send()` returns `OK`, then `request_failed` passes `0`.
- Malformed `Host`: a port that is not empty or `:` plus 1 to 5 digits gets `400`, also with an empty `allowed_hosts`.
- `get_text()` on invalid UTF-8 returns `""` without an error, so `get_json()` returns `null` and `get_form()` an empty dictionary.
- Related classes: [[Class-HTTPServer]], [[Class-HTTPServerRequest]], [[Class-HTTPServerResponse]].
- Issue: #687 (parent #679; plan and contract in #686).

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

Not measured: write timeout (Windows takes 8 to 64 MiB in one send), web export, port 0 and backlog on other platforms.
