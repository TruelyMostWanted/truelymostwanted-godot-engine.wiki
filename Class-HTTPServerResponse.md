# HTTPServerResponse

**Inherits:** RefCounted < Object

The answer to one [HTTPServerRequest].

Guide: [[HTTP-Server]].

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method descriptions](#method-descriptions)<br>
4\. [Example](#example)
<!-- /toc -->

## Description
`HTTPServerResponse` is passed to a route handler and to `HTTPServer.request_received`. Set headers with `set_header` or `add_header`, then answer once with `send`, `send_text` or `send_json`. Sending only queues the answer; the server writes it in its next poll and closes the connection.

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
| Return | Method |
|---|---|
| int (Error) | `add_header(name: String, value: String)` |
| bool | `is_sent() const` |
| int (Error) | `send(status_code: int, body: PackedByteArray = PackedByteArray(), content_type: String = "application/octet-stream")` |
| int (Error) | `send_json(status_code: int, data: Variant)` |
| int (Error) | `send_text(status_code: int, text: String, content_type: String = "text/plain; charset=utf-8")` |
| int (Error) | `set_header(name: String, value: String)` |

## Method descriptions
- **add_header**: adds a header line, even if one with that name exists (for example a second `Set-Cookie`). Returns `ERR_INVALID_PARAMETER` for an invalid name or a value with a line break or NUL; `ERR_ALREADY_IN_USE` after a send.
- **is_sent**: `true` once `send` or a variant returned `OK`.
- **send**: queues the answer with status `200` to `599`, body and content type. An empty content type keeps one set with `set_header`. The server writes `Content-Length` and `Connection: close` itself; such headers from the game are dropped. For HEAD only headers are written. Returns `ERR_UNAVAILABLE` if the response can no longer be sent (second send, server stopped, `408`/`500` already answered, connection closed while the request was read). A client that leaves while the handler runs is noticed only when the answer is written: `send` returns `OK`, then `request_failed` passes `0`. Returns `ERR_INVALID_PARAMETER` for a status outside `200` to `599` or a content type with a line break.
- **send_json**: sends `data` converted with `JSON.stringify`, content type `application/json`. See `send`.
- **send_text**: sends the text as UTF-8. See `send`.
- **set_header**: sets a header, replacing every header with the same name (compared without case). Same errors as `add_header`.

## Example
See [[HTTP-Server]]. Callback from the test project:

<!-- embed: godot-project/http-server/scripts/gd/Example.gd#L34-L35 -->

<!-- embed: godot-project/http-server/scripts/cs/Example.cs#L43-L47 -->

Issue: #687
