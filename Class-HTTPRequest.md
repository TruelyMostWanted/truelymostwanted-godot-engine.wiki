# HTTPRequest

**Inherits:** [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A node with the ability to send HTTP requests.

> This page lists only what this engine adds to `HTTPRequest`. Everything else is described in the official [HTTPRequest](https://docs.godotengine.org/en/stable/classes/class_httprequest.html) class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [request_completed(result: `int`, response_code: `int`, headers: `PackedStringArray`, body: `PackedByteArray`)](#request_completedresult-int-response_code-int-headers-packedstringarray-body-packedbytearray)<br>
&emsp;4.2\. [response_received(response: `HTTPResponse`)](#response_receivedresponse-httpresponse)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [request_target](#request_target)
<!-- /toc -->

## Description

This engine adds the method `request_target()`, which sends a request described by an [HTTPRequestTarget](Class-HTTPRequestTarget) resource, and the signal `response_received`, which delivers every result as a typed [HTTPResponse](Class-HTTPResponse). The signal is emitted for all requests, also for `request()` and `request_raw()`. `request_completed` is unchanged.

In C# the class is `HttpRequest`; the method is `RequestTarget()` and the signal is the event `ResponseReceived`.

**GDScript**
```gdscript
$HTTPRequest.response_received.connect(func(response): print(response.status_code, " ", response.get_json()))
$HTTPRequest.request_target(target, { "id": 7, "name": "Ada" })
```

**C#**
```csharp
var request = GetNode<HttpRequest>("HTTPRequest");
request.ResponseReceived += response => GD.Print(response.StatusCode, " ", response.GetJson());
request.RequestTarget(target, new Godot.Collections.Dictionary { { "id", 7 }, { "name", "Ada" } });
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/http_request.hpp>

request->connect("response_received", callable_mp(this, &MyNode::_on_response_received));
Dictionary variables;
variables["id"] = 7;
variables["name"] = "Ada";
request->request_target(target, variables);
```

## Tutorials

- [Guide: HTTP-Requests](HTTP-Requests)

## Methods

| Return | Signature |
|---|---|
| `Error` | [request_target](#request_target)(target: `HTTPRequestTarget`, variables: `Dictionary` = `{}`) |

## Signals

### request_completed(result: `int`, response_code: `int`, headers: `PackedStringArray`, body: `PackedByteArray`)

Emitted when a request is completed.

### response_received(response: `HTTPResponse`)

Emitted after `request_completed` for every completed request, with the same values as a typed [HTTPResponse](Class-HTTPResponse). For requests sent with [request_target](#request_target), `HTTPResponse.target` is the sent [HTTPRequestTarget](Class-HTTPRequestTarget).

## Method Descriptions

### request_target

`Error` **request_target**(target: `HTTPRequestTarget`, variables: `Dictionary` = `{}`)

Sends the request described by `target`: `HTTPRequestTarget.build_url()`, `HTTPRequestTarget.build_headers()` and `HTTPRequestTarget.build_body()` are called with `variables` to fill the `{name}` placeholders, and the method of `HTTPRequestTarget.method` is used. The target's `timeout`, `accept_gzip` and `max_redirects` replace the node's `timeout`, `accept_gzip` and `max_redirects` for this request only; the node's properties do not change.

When the request is completed, `request_completed` and then `response_received` are emitted; `HTTPResponse.target` is `target`.

Returns the same errors as `request()`, and `ERR_INVALID_PARAMETER` if `target` is `null`.

**Note:** `HTTPClient.METHOD_CONNECT` is refused by `HTTPClient` when sent through `HTTPRequest` (it needs `host:port`, but `HTTPRequest` sends a path). **Web:** the browser sends the request, so CORS applies and `max_redirects` is ignored.
