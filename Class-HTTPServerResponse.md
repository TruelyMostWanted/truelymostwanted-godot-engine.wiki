# HTTPServerResponse

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#671](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/671) [#923](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/923)

**Inherits:** RefCounted < Object

The answer to one [HTTPServerRequest].

Guide: [[HTTP-Server]].

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description
`HTTPServerResponse` is passed to a route handler and to `HTTPServer.request_received`. Set headers with `set_header` or `add_header`, then answer once with `send`, `send_text`, `send_json` or `send_file`. Sending only queues the answer; the server writes it in its next poll and closes the connection or keeps it for the next request (`HTTPServer.keep_alive`).

The response holds its connection, not the server, so a handler may keep it and send later, for example after an `await`. Set `HTTPServer.response_timeout` to `0` if that can take longer than its default.

```gdscript
func _on_status(request: HTTPServerRequest, response: HTTPServerResponse):
	response.set_header("Cache-Control", "no-store")
	await get_tree().create_timer(1.0).timeout
	response.send_json(200, {"score": 42})
```
```csharp
private async void OnStatus(HttpServerRequest request, HttpServerResponse response)
{
	response.SetHeader("Cache-Control", "no-store");
	await ToSignal(GetTree().CreateTimer(1.0), SceneTreeTimer.SignalName.Timeout);
	response.SendJson(200, new Godot.Collections.Dictionary { { "score", 42 } });
}
```

## Methods
| Version | Return | Method |
|---|---|---|
| 0.3.0 | int (Error) | `add_header(name: String, value: String)` |
| 0.3.0 | bool | `is_sent() const` |
| 0.3.0 | int (Error) | `send(status_code: int, body: PackedByteArray = PackedByteArray(), content_type: String = "application/octet-stream")` |
| 0.3.0 | int (Error) | `send_json(status_code: int, data: Variant)` |
| 0.3.0 | int (Error) | `send_text(status_code: int, text: String, content_type: String = "text/plain; charset=utf-8")` |
| 0.3.0 | int (Error) | `send_file(status_code: int, path: String, content_type: String = "")` |
| 0.3.0 | int (Error) | `set_header(name: String, value: String)` |

## Method Descriptions
- **add_header**: adds a header line, even if one with that name exists (for example a second `Set-Cookie`). Returns `ERR_INVALID_PARAMETER` for an invalid name or a value with a line break or NUL; `ERR_ALREADY_IN_USE` after a send (`ERR_ALREADY_DONE` with `application/run/specific_errors` on).
- **is_sent**: `true` once `send` or a variant returned `OK`.
- **send**: queues the answer with status `200` to `599`, body and content type. An empty content type keeps one set with `set_header`. The server writes `Content-Length` and `Connection` itself; such headers from the game are dropped. For HEAD only headers are written. Returns `ERR_UNAVAILABLE` if the response can no longer be sent (second send, server stopped, `408`/`500` already answered, connection closed while the request was read). With `application/run/specific_errors` on, the error names the cause: `ERR_ALREADY_DONE` after an earlier `send`, `ERR_CLOSED` when the connection is closed; while the connection is still open after an answer of the server itself, it stays `ERR_UNAVAILABLE`. A client that leaves while the handler runs is noticed only when the answer is written: `send` returns `OK`, then `request_failed` passes `0`. Returns `ERR_INVALID_PARAMETER` for a status outside `200` to `599` or a content type with a line break.
- **send_file**: sends the file at `path`, relative to `HTTPServer.file_root`, in chunks of 64 KiB over the next frames. An empty content type comes from the file extension, else `application/octet-stream`. `path` must stay inside the root: an empty or absolute path, any `:`, a backslash or a `..` segment returns `ERR_FILE_BAD_PATH`; percent signs are not decoded. A missing file or a folder returns `ERR_FILE_NOT_FOUND`, an empty `file_root` `ERR_UNCONFIGURED`. In all these cases the client gets `404` without your headers and the response counts as sent. If the response can no longer be sent, the errors of `send`. The timeout restarts with every chunk. Imported `res://` files (such as `.png`) need the export filter for non-resource files. Symbolic links in a `user://` root are followed.
- **send_json**: sends `data` converted with `JSON.stringify`, content type `application/json`. See `send`.
- **send_text**: sends the text as UTF-8. See `send`.
- **set_header**: sets a header, replacing every header with the same name (compared without case). Same errors as `add_header`.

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

Issues: #687, #720

## Guides

- No guide yet.
