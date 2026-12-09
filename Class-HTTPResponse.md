# HTTPResponse

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

The typed result of a request sent by [HTTPRequest](Class-HTTPRequest).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [body](#body)<br>
&emsp;5.2\. [headers](#headers)<br>
&emsp;5.3\. [raw_headers](#raw_headers)<br>
&emsp;5.4\. [result](#result)<br>
&emsp;5.5\. [status_code](#status_code)<br>
&emsp;5.6\. [target](#target)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [get_header](#get_header)<br>
&emsp;6.2\. [get_json](#get_json)<br>
&emsp;6.3\. [get_text](#get_text)<br>
&emsp;6.4\. [is_success](#is_success)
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

## Tutorials

- [Guide: HTTP-Requests](HTTP-Requests)

## Properties

| Type | Name | Default |
|---|---|---|
| `PackedByteArray` | [body](#body) |  |
| `Dictionary` | [headers](#headers) |  |
| `PackedStringArray` | [raw_headers](#raw_headers) |  |
| `HTTPRequest.Result` | [result](#result) |  |
| `int` | [status_code](#status_code) |  |
| `HTTPRequestTarget` | [target](#target) |  |

## Methods

| Return | Signature |
|---|---|
| `String` | [get_header](#get_header)(name: `String`, default: `String` = `""`) const |
| `Variant` | [get_json](#get_json)() const |
| `String` | [get_text](#get_text)() const |
| `bool` | [is_success](#is_success)() const |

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
