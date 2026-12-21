# HTTPRequest

> [!IMPORTANT]
> **CREATED IN:** Godot<br>
> **LAST UPDATED IN:** [0.3.1](Whats-New-0.3.1)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#100](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/100) [!767](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/767)

**Inherits:** [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A node with the ability to send HTTP requests.

> This page lists only what this engine adds to `HTTPRequest`. Everything else is described in the official [HTTPRequest](https://docs.godotengine.org/en/stable/classes/class_httprequest.html) class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [request_completed(result: `int`, response_code: `int`, headers: `PackedStringArray`, body: `PackedByteArray`)](#request_completedresult-int-response_code-int-headers-packedstringarray-body-packedbytearray)<br>
&emsp;4.2\. [response_received(response: `HTTPResponse`)](#response_receivedresponse-httpresponse)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [target](#target)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [request_target](#request_target)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)
<!-- /toc -->

## Description

This engine adds the method `request_target()`, which sends a request described by an [HTTPRequestTarget](Class-HTTPRequestTarget) resource, and the signal `response_received`, which delivers every result as a typed [HTTPResponse](Class-HTTPResponse). The signal is emitted for all requests, also for `request()` and `request_raw()`. `request_completed` is unchanged.

In C# the class is `HttpRequest`; the method is `RequestTarget()` and the signal is the event `ResponseReceived`.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.1 | `HTTPRequestTarget` | [target](#target) | `null` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `Error` | [request_target](#request_target)(target: `HTTPRequestTarget`, variables: `Dictionary` = `{}`) |

## Signals

### request_completed(result: `int`, response_code: `int`, headers: `PackedStringArray`, body: `PackedByteArray`)

Emitted when a request is completed.

### response_received(response: `HTTPResponse`)

Emitted after `request_completed` for every completed request, with the same values as a typed [HTTPResponse](Class-HTTPResponse). For requests sent with [request_target](#request_target), `HTTPResponse.target` is the sent [HTTPRequestTarget](Class-HTTPRequestTarget).

## Property Descriptions

### target
`HTTPRequestTarget` **target**
- `void set_target(value: HTTPRequestTarget)`
- `HTTPRequestTarget get_target()`

The request that [request_target](#request_target) sends when it is called with `null`. It lets a scene wire "this node sends that request" in the Inspector. The shared fields `timeout`, `max_redirects` and `gzip` of the target can inherit the values of this node. `request()` and `request_raw()` ignore this property.

## Method Descriptions

### request_target

`Error` **request_target**(target: `HTTPRequestTarget`, variables: `Dictionary` = `{}`)

Sends the request described by `target`, or by the `target` property if `target` is `null`: `HTTPRequestTarget.build_url()`, `HTTPRequestTarget.build_headers()` and `HTTPRequestTarget.build_body()` are called with `variables` to fill the `{name}` placeholders, and the method of `HTTPRequestTarget.method` is used. A target field replaces the node's value for this request only, unless it inherits: `timeout` (`-1`), `max_redirects` (`-2`) and `gzip` (`GZIP_MODE_INHERIT`) then use `timeout`, `max_redirects` and `accept_gzip` of the node. The node's properties never change.

When the request is completed, `request_completed` and then `response_received` are emitted; `HTTPResponse.target` is the sent target (`target`, or the `target` property when `target` is `null`).

Returns the same errors as `request()`, and `ERR_INVALID_PARAMETER` if `target` and the `target` property are both `null`.

**Note:** `HTTPClient.METHOD_CONNECT` is refused by `HTTPClient` when sent through `HTTPRequest` (it needs `host:port`, but `HTTPRequest` sends a path). **Web:** the browser sends the request, so CORS applies and `max_redirects` is ignored.

## Example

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

## Guides

- [Guide: HTTP-Requests](HTTP-Requests)
