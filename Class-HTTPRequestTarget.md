# HTTPRequestTarget

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#100](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/100) [!767](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/767)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A reusable description of one HTTP request, sent by [HTTPRequest](Class-HTTPRequest).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [enum BodyType](#enum-bodytype)<br>
&emsp;4.2\. [enum GzipMode](#enum-gzipmode)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [body_data](#body_data)<br>
&emsp;5.2\. [body_fields](#body_fields)<br>
&emsp;5.3\. [body_text](#body_text)<br>
&emsp;5.4\. [body_type](#body_type)<br>
&emsp;5.5\. [gzip](#gzip)<br>
&emsp;5.6\. [headers](#headers)<br>
&emsp;5.7\. [max_redirects](#max_redirects)<br>
&emsp;5.8\. [method](#method)<br>
&emsp;5.9\. [query](#query)<br>
&emsp;5.10\. [timeout](#timeout)<br>
&emsp;5.11\. [url](#url)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [build_body](#build_body)<br>
&emsp;6.2\. [build_headers](#build_headers)<br>
&emsp;6.3\. [build_url](#build_url)<br>
&emsp;6.4\. [encode_query](#encode_query)<br>
&emsp;6.5\. [fill_placeholders](#fill_placeholders)<br>
&emsp;6.6\. [get_content_type](#get_content_type)<br>
&emsp;6.7\. [get_content_type_for](#get_content_type_for)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)
<!-- /toc -->

## Description

`HTTPRequestTarget` describes one HTTP request: the `url`, the HTTP `method`, the `query` parameters, the `headers` and a typed body. It can be edited in the Inspector and saved as a `.tres` file, so one target can be reused by many nodes and calls. Send it with [`HTTPRequest.request_target()`](Class-HTTPRequest#request_target); the answer arrives as an [HTTPResponse](Class-HTTPResponse) through [`HTTPRequest.response_received`](Class-HTTPRequest#response_receivedresponse-httpresponse).

Placeholders written as `{name}` in `url`, `headers`, `query`, `body_text` and `body_fields` are replaced with the values of the `variables` dictionary passed to [`HTTPRequest.request_target()`](Class-HTTPRequest#request_target) or to the `build_*` methods. Unknown placeholders stay unchanged.

**Note:** Placeholders in `url` are inserted without URI encoding, so a placeholder can hold a host or several path segments. Put values entered by users into `query`, which is encoded.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `PackedByteArray` | [body_data](#body_data) | `PackedByteArray()` |
| 0.1.0 | `Dictionary` | [body_fields](#body_fields) | `{}` |
| 0.1.0 | `String` | [body_text](#body_text) | `""` |
| 0.1.0 | `BodyType` | [body_type](#body_type) | `0` |
| 0.1.0 | `GzipMode` | [gzip](#gzip) | `0` |
| 0.1.0 | `Dictionary` | [headers](#headers) | `{}` |
| 0.1.0 | `int` | [max_redirects](#max_redirects) | `-2` |
| 0.1.0 | `HTTPClient.Method` | [method](#method) | `0` |
| 0.1.0 | `Dictionary` | [query](#query) | `{}` |
| 0.1.0 | `float` | [timeout](#timeout) | `-1.0` |
| 0.1.0 | `String` | [url](#url) | `""` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `PackedByteArray` | [build_body](#build_body)(variables: `Dictionary` = `{}`) const |
| 0.1.0 | `PackedStringArray` | [build_headers](#build_headers)(variables: `Dictionary` = `{}`) const |
| 0.1.0 | `String` | [build_url](#build_url)(variables: `Dictionary` = `{}`) const |
| 0.1.0 | `String` | [encode_query](#encode_query)(fields: `Dictionary`) static |
| 0.1.0 | `String` | [fill_placeholders](#fill_placeholders)(text: `String`, variables: `Dictionary`) static |
| 0.1.0 | `String` | [get_content_type](#get_content_type)() const |
| 0.1.0 | `String` | [get_content_type_for](#get_content_type_for)(body_type: `BodyType`) static |

## Enumerations

### enum BodyType

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `BODY_TYPE_NONE` | 0 | The request has no body. |
| 0.1.0 | `BODY_TYPE_TEXT` | 1 | The body is `body_text`, sent as `text/plain; charset=utf-8`. |
| 0.1.0 | `BODY_TYPE_JSON` | 2 | The body is JSON built from `body_fields` (or `body_text`), sent as `application/json`. |
| 0.1.0 | `BODY_TYPE_FORM_URLENCODED` | 3 | The body is a URL-encoded form built from `body_fields` (or `body_text`), sent as `application/x-www-form-urlencoded`. |
| 0.1.0 | `BODY_TYPE_BINARY` | 4 | The body is `body_data`, sent as `application/octet-stream`. |

### enum GzipMode

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `GZIP_MODE_INHERIT` | 0 | The `HTTPRequest.accept_gzip` value of the node that sends the request is used. |
| 0.1.0 | `GZIP_MODE_ON` | 1 | The request accepts compressed response bodies, whatever the node says. |
| 0.1.0 | `GZIP_MODE_OFF` | 2 | The request does not ask for compressed response bodies, whatever the node says. |

## Property Descriptions

### body_data
`PackedByteArray` **body_data** = `PackedByteArray()`
- `void set_body_data(value: PackedByteArray)`
- `PackedByteArray get_body_data()`

The raw body sent with `BODY_TYPE_BINARY`. Placeholders are not replaced.

### body_fields
`Dictionary` **body_fields** = `{}`
- `void set_body_fields(value: Dictionary)`
- `Dictionary get_body_fields()`

The fields of a `BODY_TYPE_JSON` or `BODY_TYPE_FORM_URLENCODED` body. Placeholders are replaced in keys and in [String](https://docs.godotengine.org/en/stable/classes/class_string.html) values, also inside nested arrays and dictionaries. If empty, `body_text` is sent instead.

### body_text
`String` **body_text** = `""`
- `void set_body_text(value: String)`
- `String get_body_text()`

The body text sent with `BODY_TYPE_TEXT`, and with `BODY_TYPE_JSON` or `BODY_TYPE_FORM_URLENCODED` when `body_fields` is empty. Placeholders are replaced as plain text.

### body_type
`BodyType` **body_type** = `0`
- `void set_body_type(value: BodyType)`
- `BodyType get_body_type()`

The kind of body that is sent. It selects the body property that is used and the `Content-Type` header (see `get_content_type()`). The Inspector shows only the body properties of the selected type.

### gzip
`GzipMode` **gzip** = `0`
- `void set_gzip(value: GzipMode)`
- `GzipMode get_gzip()`

Whether the request accepts compressed response bodies and decompresses them. With `GZIP_MODE_INHERIT`, [`HTTPRequest.accept_gzip`](https://docs.godotengine.org/en/latest/classes/class_httprequest.html#class-httprequest-property-accept-gzip) of the node decides. In C# the property is `GZip`.

**Note:** Targets saved with an `accept_gzip` value are read into this property when they are loaded.

### headers
`Dictionary` **headers** = `{}`
- `void set_headers(value: Dictionary)`
- `Dictionary get_headers()`

The request headers as header names mapped to values, for example `{ "Authorization": "Bearer {token}" }`. Placeholders are replaced in names and values.

### max_redirects
`int` **max_redirects** = `-2`
- `void set_max_redirects(value: int)`
- `int get_max_redirects()`

The maximum number of redirects that are followed. `-1` allows any number. `-2` uses [`HTTPRequest.max_redirects`](https://docs.godotengine.org/en/latest/classes/class_httprequest.html#class-httprequest-property-max-redirects) of the node that sends the request. Other values replace it for this request only.

**Note:** On the Web platform, the browser follows redirects and this value is ignored.

### method
`HTTPClient.Method` **method** = `0`
- `void set_method(value: HTTPClient.Method)`
- `HTTPClient.Method get_method()`

The HTTP method (verb) of the request.

### query
`Dictionary` **query** = `{}`
- `void set_query(value: Dictionary)`
- `Dictionary get_query()`

The query parameters appended to `url`, encoded with `encode_query()`. Placeholders are replaced in keys and [String](https://docs.godotengine.org/en/stable/classes/class_string.html) values before encoding.

### timeout
`float` **timeout** = `-1.0`
- `void set_timeout(value: float)`
- `float get_timeout()`

The time in seconds before the request times out. `0.0` disables the timeout. `-1.0` (any negative value is stored as `-1.0`) uses [`HTTPRequest.timeout`](https://docs.godotengine.org/en/latest/classes/class_httprequest.html#class-httprequest-property-timeout) of the node that sends the request. Other values replace it for this request only.

### url
`String` **url** = `""`
- `void set_url(value: String)`
- `String get_url()`

The URL of the request, without the `query` parameters, for example `https://example.com/api/players/{id}`.

## Method Descriptions

### build_body
`PackedByteArray` **build_body**(variables: `Dictionary` = `{}`) const

Returns the request body for `body_type` with the placeholders replaced from `variables`:

- `BODY_TYPE_NONE`: an empty array.
- `BODY_TYPE_TEXT`: `body_text` as UTF-8.
- `BODY_TYPE_JSON`: `body_fields` written with [`JSON.stringify()`](Class-JSON#stringify) (keys keep their order), or `body_text` if `body_fields` is empty.
- `BODY_TYPE_FORM_URLENCODED`: `body_fields` encoded like `encode_query()`, or `body_text` if `body_fields` is empty.
- `BODY_TYPE_BINARY`: `body_data`, unchanged.

### build_headers
`PackedStringArray` **build_headers**(variables: `Dictionary` = `{}`) const

Returns the request headers as `"Name: value"` lines, with the placeholders replaced from `variables`. A `Content-Type` header from `get_content_type()` is added unless `headers` already has one (the name is compared without case).

### build_url
`String` **build_url**(variables: `Dictionary` = `{}`) const

Returns the full URL: `url` with the placeholders replaced from `variables`, followed by the encoded `query`. If `url` already contains a query string, the parameters are appended with `&`; a fragment (`#...`) stays at the end.

### encode_query
`String` **encode_query**(fields: `Dictionary`) static

Encodes `fields` as a URL query string, with the same rules as `HTTPClient.query_string_from_dict()`: keys and values are URI-encoded, an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) value repeats the key for each element, and a `null` value adds only the key.

**GDScript**
```gdscript
print(HTTPRequestTarget.encode_query({ "q": "red apple", "tag": ["a", "b"], "flag": null }))
# Prints "q=red%20apple&tag=a&tag=b&flag"
```

### fill_placeholders
`String` **fill_placeholders**(text: `String`, variables: `Dictionary`) static

Returns `text` with every `{key}` replaced by the matching value of `variables`, converted to [String](https://docs.godotengine.org/en/stable/classes/class_string.html). Placeholders without a value stay unchanged.

### get_content_type
`String` **get_content_type**() const

Returns the `Content-Type` for the current `body_type`. See `get_content_type_for()`.

### get_content_type_for
`String` **get_content_type_for**(body_type: `BodyType`) static

Returns the `Content-Type` that is sent for `body_type`: `text/plain; charset=utf-8`, `application/json`, `application/x-www-form-urlencoded` or `application/octet-stream`. Returns an empty string for `BODY_TYPE_NONE`.

## Example

**GDScript**
```gdscript
var target = HTTPRequestTarget.new()
target.url = "https://example.com/api/players/{id}"
target.method = HTTPClient.METHOD_POST
target.body_type = HTTPRequestTarget.BODY_TYPE_JSON
target.body_fields = { "name": "{name}", "score": 100 }

$HTTPRequest.response_received.connect(func(response): print(response.status_code, " ", response.get_json()))
$HTTPRequest.request_target(target, { "id": 7, "name": "Ada" })
```

**C#**
```csharp
var target = new HttpRequestTarget();
target.Url = "https://example.com/api/players/{id}";
target.Method = HttpClient.Method.Post;
target.BodyType = HttpRequestTarget.BodyTypeEnum.Json;
target.BodyFields = new Godot.Collections.Dictionary { { "name", "{name}" }, { "score", 100 } };

var request = GetNode<HttpRequest>("HTTPRequest");
request.ResponseReceived += response => GD.Print(response.StatusCode, " ", response.GetJson());
request.RequestTarget(target, new Godot.Collections.Dictionary { { "id", 7 }, { "name", "Ada" } });
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/http_client.hpp>
#include <godot_cpp/classes/http_request.hpp>
#include <godot_cpp/classes/http_request_target.hpp>

using namespace godot;

Ref<HTTPRequestTarget> target;
target.instantiate();
target->set_url("https://example.com/api/players/{id}");
target->set_method(HTTPClient::METHOD_POST);
target->set_body_type(HTTPRequestTarget::BODY_TYPE_JSON);
Dictionary fields;
fields["name"] = "{name}";
fields["score"] = 100;
target->set_body_fields(fields);

Dictionary variables;
variables["id"] = 7;
variables["name"] = "Ada";
request->connect("response_received", callable_mp(this, &MyNode::_on_response_received));
request->request_target(target, variables);
```

## Guides

- [Guide: HTTP-Requests](HTTP-Requests)
