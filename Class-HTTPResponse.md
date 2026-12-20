# HTTPResponse

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#100](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/100)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

The typed result of a request sent by [HTTPRequest](Class-HTTPRequest).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Planned changes](#planned-changes)<br>
&emsp;2.1\. [Planned: body](#planned-body)<br>
&emsp;2.2\. [Planned: headers](#planned-headers)<br>
&emsp;2.3\. [Planned: raw_headers](#planned-raw_headers)<br>
&emsp;2.4\. [Planned: result](#planned-result)<br>
&emsp;2.5\. [Planned: status_code](#planned-status_code)<br>
&emsp;2.6\. [Planned: target](#planned-target)<br>
&emsp;2.7\. [Why no second class for the saved answer?](#why-no-second-class-for-the-saved-answer)<br>
&emsp;2.8\. [Why `text` and not `body_text` as in HTTPRequestTarget?](#why-text-and-not-body_text-as-in-httprequesttarget)<br>
&emsp;2.9\. [Why is a new answer a success?](#why-is-a-new-answer-a-success)<br>
&emsp;2.10\. [Why does it not send?](#why-does-it-not-send)<br>
3\. [Tutorials](#tutorials)<br>
4\. [Properties](#properties)<br>
5\. [Methods](#methods)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [body](#body)<br>
&emsp;6.2\. [headers](#headers)<br>
&emsp;6.3\. [raw_headers](#raw_headers)<br>
&emsp;6.4\. [result](#result)<br>
&emsp;6.5\. [status_code](#status_code)<br>
&emsp;6.6\. [target](#target)<br>
&emsp;6.7\. [text](#text)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [get_header](#get_header)<br>
&emsp;7.2\. [get_json](#get_json)<br>
&emsp;7.3\. [get_text](#get_text)<br>
&emsp;7.4\. [is_success](#is_success)<br>
&emsp;7.5\. [remove_header](#remove_header)<br>
&emsp;7.6\. [set_header](#set_header)
<!-- /toc -->

## Description

`HTTPResponse` holds the result of one request sent by an [HTTPRequest](Class-HTTPRequest) node: the `result` of the transfer, the HTTP `status_code`, the response `headers` and the `body`. It is passed to [`HTTPRequest.response_received`](Class-HTTPRequest#response_receivedresponse-httpresponse) after every completed request, including requests started with [`HTTPRequest.request()`](https://docs.godotengine.org/en/latest/classes/class_httprequest.html#class-httprequest-method-request) and [`HTTPRequest.request_raw()`](https://docs.godotengine.org/en/latest/classes/class_httprequest.html#class-httprequest-method-request-raw). All properties are read-only.

**GDScript**
```gdscript
func _on_response_received(response: HTTPResponse):
	if response.is_success():
		var data = response.get_json()
		print(data)
	else:
		print("Request failed: ", response.result, " ", response.status_code)
```

**C#**
```csharp
private void OnResponseReceived(HttpResponse response)
{
	if (response.IsSuccess())
	{
		Variant data = response.GetJson();
		GD.Print(data);
	}
	else
	{
		GD.Print("Request failed: ", response.Result, " ", response.StatusCode);
	}
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/http_response.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

void MyNode::_on_response_received(const Ref<HTTPResponse> &p_response) {
    if (p_response->is_success()) {
        UtilityFunctions::print(p_response->get_json());
    } else {
        UtilityFunctions::print("Request failed: ", p_response->get_result(), " ", p_response->get_status_code());
    }
}
```

## Planned changes

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#925](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/925)

`HTTPResponse` becomes a [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html), so an answer can be saved, loaded and written by hand. See the guide [Saved HTTP Responses](Saved-HTTP-Responses).

- **Does:** holds one answer of a server: result, status, headers and body.
- **Does not:** send anything (that is [HTTPRequest](Class-HTTPRequest)), or describe a request (that is [HTTPRequestTarget](Class-HTTPRequestTarget)).
- **Used by:** scripts, the inspector, `HTTPRequest.response_received`.
- **Stays the same:** every name, and every value of an answer that comes from the node. Scripts that only read an answer run unchanged. Only `HTTPResponse.new()` now starts with status 200 instead of 0.

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html), until now `RefCounted`.

| Member | Before | After |
|---|---|---|
| `body` | read-only | can be set |
| `headers` | read-only | can be set |
| `raw_headers` | read-only | can be set |
| `result` | read-only | can be set |
| `status_code` | read-only | can be set |
| `target` | read-only | still read-only |

Members: [text](#text), [remove_header](#remove_header), [set_header](#set_header).

**GDScript**
```gdscript
func _on_response_received(response: HTTPResponse) -> void:
	if response.is_success():
		response.remove_header("Set-Cookie")  # a secret of this player
		ResourceSaver.save(response, "user://leaderboard.tres")

func load_saved() -> HTTPResponse:
	return load("user://leaderboard.tres") as HTTPResponse
```

**C#**
```csharp
private void OnResponseReceived(HttpResponse response)
{
    if (response.IsSuccess())
    {
        response.RemoveHeader(name: "Set-Cookie");  // a secret of this player
        ResourceSaver.Save(resource: response, path: "user://leaderboard.tres");
    }
}

private HttpResponse LoadSaved()
{
    return GD.Load<HttpResponse>(path: "user://leaderboard.tres");
}
```

**Note:** Headers are saved as they came from the server. `Set-Cookie` and others can hold a secret. Remove them before the file goes into a repository or to somebody else.

**Note:** A `.tres` or `.res` file can contain a script. Load only files that your game or your project wrote.

Use one response in one thread at a time. On the web, `user://` is kept by the browser until the player deletes the data of the page.

### Planned: body
`PackedByteArray` **body** = `PackedByteArray()`
- `void set_body(value: PackedByteArray)`
- `PackedByteArray get_body()`

The body as bytes. Every array is valid. `text` shows the same body as text.

- Saved only when the body cannot be saved as `text`.
- The inspector shows `body` only then, otherwise `text`.

### Planned: headers
`Dictionary` **headers** = `{}`
- `void set_headers(value: Dictionary)`
- `Dictionary get_headers()`

The headers as lower-case names mapped to values. Setting it replaces all headers and writes `raw_headers` anew.

- The dictionary is a copy. `response.headers.erase("set-cookie")` changes nothing, take `remove_header()`.
- On invalid input: a value that is not a text is turned into one. An entry with an empty name, or with a line break or colon in its name, is left out with an error. So is a value with a line break.

### Planned: raw_headers
`PackedStringArray` **raw_headers** = `PackedStringArray()`
- `void set_raw_headers(value: PackedStringArray)`
- `PackedStringArray get_raw_headers()`

The header lines as received, for example `Content-Type: application/json`. They are saved, `headers` is read from them. The inspector does not show them.

- On invalid input: a line without a colon stays here and is left out of `headers`, as today.

### Planned: result
`HTTPRequest.Result` **result** = `0`
- `void set_result(value: HTTPRequest.Result)`
- `HTTPRequest.Result get_result()`

How the transfer ended. Set it to write an error answer, for example `HTTPRequest.RESULT_TIMEOUT`.

- On invalid input: a number that is no `Result` gives an error and changes nothing.

### Planned: status_code
`int` **status_code** = `200`
- `void set_status_code(value: int)`
- `int get_status_code()`

The HTTP status, for example `404`. Use `0` together with a `result` that is not `RESULT_SUCCESS`: no answer came.

- On invalid input: a number below 0 or above 999 gives an error and changes nothing.

### Planned: target
`HTTPRequestTarget` **target** = `null`
- `HTTPRequestTarget get_target()`

The request that belongs to this answer. It is never saved and never copied by `duplicate()`, because it can hold keys and passwords. After loading it is `null`, as it is for a request sent with `HTTPRequest.request()`.




### Why no second class for the saved answer?

One class, so one function takes an answer from the server and one from a file. (decided by the agent, 2026-12-19)

```gdscript
show_board(response)                            # from the server
show_board(load("res://samples/board.tres"))    # from a file
```

### Why `text` and not `body_text` as in HTTPRequestTarget?

`get_text()` exists already and must keep its name. (decided by the agent, 2026-12-19)

```gdscript
response.text = '{"players": []}'
print(response.get_text())  # the same text
```

### Why is a new answer a success?

A good test answer then needs only its text. An error needs one line more. (decided by the agent, 2026-12-19)

```gdscript
var server_down := HTTPResponse.new()
server_down.result = HTTPRequest.RESULT_CANT_CONNECT
server_down.status_code = 0
```

### Why does it not send?

One file is shared by everybody who loads it, so it must not hold a running connection. The node [HTTPRequest](Class-HTTPRequest) sends. (decided by the agent, 2026-12-19)

```gdscript
$HTTPRequest.request_target(preload("res://api/get_board.tres"))
```

## Tutorials

- [Guide: HTTP-Requests](HTTP-Requests)

## Properties

| Version | Type | Name |
|---|---|---|
| 0.1.0 | `PackedByteArray` | [body](#body) |
| 0.1.0 | `Dictionary` | [headers](#headers) |
| 0.1.0 | `PackedStringArray` | [raw_headers](#raw_headers) |
| 0.1.0 | `HTTPRequest.Result` | [result](#result) |
| 0.1.0 | `int` | [status_code](#status_code) |
| 0.1.0 | `HTTPRequestTarget` | [target](#target) |
| 0.4.0 | `String` | [text](#text) = `""` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `String` | [get_header](#get_header)(name: `String`, default: `String` = `""`) const |
| 0.1.0 | `Variant` | [get_json](#get_json)() const |
| 0.1.0 | `String` | [get_text](#get_text)() const |
| 0.1.0 | `bool` | [is_success](#is_success)() const |
| 0.4.0 | `void` | [remove_header](#remove_header)(name: `String`) |
| 0.4.0 | `void` | [set_header](#set_header)(name: `String`, value: `String`) |

## Property Descriptions

### body
`PackedByteArray` **body**
- `PackedByteArray get_body()`

The response body. It is already decompressed if the server sent it compressed. It is empty if [`HTTPRequest.download_file`](https://docs.godotengine.org/en/latest/classes/class_httprequest.html#class-httprequest-property-download-file) was set.

### headers
`Dictionary` **headers**
- `Dictionary get_headers()`

The response headers as lower-case names mapped to values. Values of repeated headers are joined with `", "`. See `raw_headers` for the unchanged lines.

### raw_headers
`PackedStringArray` **raw_headers**
- `PackedStringArray get_raw_headers()`

The response header lines as received, as in [`HTTPRequest.request_completed`](Class-HTTPRequest#request_completedresult-int-response_code-int-headers-packedstringarray-body-packedbytearray).

### result
`HTTPRequest.Result` **result**
- `HTTPRequest.Result get_result()`

The result of the transfer. Only `HTTPRequest.RESULT_SUCCESS` means that a response arrived; the other values describe why the request failed.

### status_code
`int` **status_code**
- `int get_status_code()`

The HTTP status code of the response, for example `200` or `404`. It is `0` if no response arrived.

### target
`HTTPRequestTarget` **target**
- `HTTPRequestTarget get_target()`

The [HTTPRequestTarget](Class-HTTPRequestTarget) that was sent with [`HTTPRequest.request_target()`](Class-HTTPRequest#request_target), or `null` for requests started with [`HTTPRequest.request()`](https://docs.godotengine.org/en/latest/classes/class_httprequest.html#class-httprequest-method-request) or [`HTTPRequest.request_raw()`](https://docs.godotengine.org/en/latest/classes/class_httprequest.html#class-httprequest-method-request-raw).

### text
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#925](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/925)
`String` **text** = `""`
- `void set_text(value: String)`
- `String get_text()`

The body as UTF-8 text. Setting it replaces `body`. `get_text()` stays as it is, the property uses it.

- Saved instead of `body` if the text gives exactly the same bytes back, has no carriage return and at most 64 KiB. So a JSON answer is readable in the `.tres` file.
- On invalid input: every text is valid. Bytes that are no UTF-8 are shown with replacement characters, `body` keeps them unchanged.

## Method Descriptions

### get_header
`String` **get_header**(name: `String`, default: `String` = `""`) const

Returns the value of the response header `name`, compared without case, or `default` if the response has no such header.

### get_json
`Variant` **get_json**() const

Parses the `body` as JSON and returns the result, or `null` if the body is empty or not valid JSON. No error is printed for a body that is not JSON.

### get_text
`String` **get_text**() const

Returns the `body` decoded as UTF-8 text.

### is_success
`bool` **is_success**() const

Returns `true` if `result` is `HTTPRequest.RESULT_SUCCESS` and `status_code` is between `200` and `299`.

### remove_header
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#925](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/925)
`void` **remove_header**(name: `String`)

Removes every header with this name, from `headers` and from `raw_headers`. Upper and lower case do not matter. On invalid input: a name that does not exist changes nothing, without an error.

### set_header
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#925](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/925)
`void` **set_header**(name: `String`, value: `String`)

Sets a header and replaces every header with the same name, as `HTTPServerResponse.set_header()` does. On invalid input: an empty name, a colon in the name or a line break gives an error and changes nothing.
