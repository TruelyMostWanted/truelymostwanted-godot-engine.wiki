# HTTP requests

`HTTPRequestTarget` is a `Resource` that describes one HTTP request: URL, method, query, headers and a typed body (none, text, JSON, URL-encoded form, binary). It can be edited in the Inspector, saved as `.tres` and reused by many nodes. `{name}` placeholders are filled from a dictionary when the request is sent. `HTTPRequest.request_target()` sends it, and the answer arrives as an `HTTPResponse` (result, status code, headers, body, helpers) through the new signal `response_received`, which is emitted for every request, also for `request()` and `request_raw()`.

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Reference](#reference)<br>
&emsp;2.1\. [Placeholders](#placeholders)<br>
&emsp;2.2\. [Query and body encoding](#query-and-body-encoding)<br>
&emsp;2.3\. [Per-request options](#per-request-options)<br>
&emsp;2.4\. [Class names](#class-names)<br>
3\. [Platforms](#platforms)<br>
4\. [Limitations](#limitations)
<!-- /toc -->

## Quick start

Saved target (`echo_target.tres`), created in the Inspector or in code:

```
[gd_resource type="HTTPRequestTarget" format=3]

[resource]
url = "http://127.0.0.1:{port}/players/{id}"
method = 2
query = { "page": 2, "q": "{term}" }
headers = { "X-Player": "{player}" }
body_type = 2
body_fields = { "name": "{player}", "score": 100 }
timeout = 5.0
```

**GDScript**
```gdscript
var http := HTTPRequest.new()
add_child(http)
http.response_received.connect(_on_response_received)

var target := HTTPRequestTarget.new()
target.url = "https://example.com/api/players/{id}"
target.method = HTTPClient.METHOD_POST
target.query = { "page": 2, "q": "{term}" }
target.headers = { "Authorization": "Bearer {token}" }
target.body_type = HTTPRequestTarget.BODY_TYPE_JSON
target.body_fields = { "name": "{player}", "score": 100 }

var err := http.request_target(target, { "id": 7, "term": "red apple", "token": "abc", "player": "Ada" })
if err != OK:
    push_error("request_target failed: %s" % error_string(err))

func _on_response_received(response: HTTPResponse) -> void:
    if response.is_success():
        print(response.status_code, " ", response.get_json())
    else:
        print("Request failed: ", response.result, " ", response.status_code)
```

**C#**
```csharp
var http = new HttpRequest();
AddChild(http);
http.ResponseReceived += OnResponseReceived;

var target = new HttpRequestTarget
{
    Url = "https://example.com/api/players/{id}",
    Method = HttpClient.Method.Post,
    Query = new Godot.Collections.Dictionary { { "page", 2 }, { "q", "{term}" } },
    Headers = new Godot.Collections.Dictionary { { "Authorization", "Bearer {token}" } },
    BodyType = HttpRequestTarget.BodyTypeEnum.Json,
    BodyFields = new Godot.Collections.Dictionary { { "name", "{player}" }, { "score", 100 } },
};
var variables = new Godot.Collections.Dictionary { { "id", 7 }, { "term", "red apple" }, { "token", "abc" }, { "player", "Ada" } };
Error err = http.RequestTarget(target, variables);

private void OnResponseReceived(HttpResponse response)
{
    if (response.IsSuccess())
        GD.Print(response.StatusCode, " ", response.GetJson());
    else
        GD.Print("Request failed: ", response.Result, " ", response.StatusCode);
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/http_client.hpp>
#include <godot_cpp/classes/http_request.hpp>
#include <godot_cpp/classes/http_request_target.hpp>
#include <godot_cpp/classes/http_response.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

void MyNode::_ready() {
    HTTPRequest *request = memnew(HTTPRequest);
    add_child(request);
    request->connect("response_received", callable_mp(this, &MyNode::_on_response_received));

    Ref<HTTPRequestTarget> target;
    target.instantiate();
    target->set_url("https://example.com/api/players/{id}");
    target->set_method(HTTPClient::METHOD_POST);
    target->set_body_type(HTTPRequestTarget::BODY_TYPE_JSON);
    Dictionary fields;
    fields["name"] = "{player}";
    fields["score"] = 100;
    target->set_body_fields(fields);

    Dictionary variables;
    variables["id"] = 7;
    variables["player"] = "Ada";
    request->request_target(target, variables);
}

void MyNode::_on_response_received(const Ref<HTTPResponse> &p_response) {
    UtilityFunctions::print(p_response->get_status_code(), " ", p_response->get_json());
}
```

## Reference

| Member | Purpose |
|---|---|
| `HTTPRequest.request_target(target, variables = {})` | Build and send the request; same errors as `request()`, `ERR_INVALID_PARAMETER` for `null`. |
| `HTTPRequest.response_received(response)` | Emitted after `request_completed` for every request; `response.target` is the sent target, `null` for `request()`. |
| `HTTPRequestTarget.build_url()`, `build_headers()`, `build_body()` | Show the built request without sending it (all take `variables`). |
| `HTTPRequestTarget.fill_placeholders(text, variables)`, `encode_query(dict)`, `get_content_type_for(body_type)` | Static helpers. |
| `HTTPResponse` | `result`, `status_code`, `headers`, `raw_headers`, `body`, `target`; `is_success()`, `get_json()`, `get_text()`, `get_header(name)`. |

In the Inspector only the body fields of the selected body type are shown (`body_text`, `body_fields` or `body_data`), plus a read-only **Request Preview**.

### Placeholders

`{name}` in `url`, `headers`, `query`, `body_text` and `body_fields` (also inside nested arrays and dictionaries) is replaced by the matching entry of `variables`, converted to a string. Unknown placeholders stay unchanged; `body_data` is never changed. Placeholders in `url` are not URI-encoded (one can hold a host or several path segments); put user input into `query`, which is encoded. In a JSON body the filled value is escaped.

```gdscript
print(target.build_url(variables))      # https://example.com/api/players/7?page=2&q=red%20apple
print(target.build_headers(variables))  # ["Authorization: Bearer abc", "Content-Type: application/json"]
print(target.build_body(variables).get_string_from_utf8())  # {"name":"Ada","score":100}
print(HTTPRequestTarget.fill_placeholders("Hello {player}", variables))  # Hello Ada
```
```csharp
GD.Print(target.BuildUrl(variables));
GD.Print(HttpRequestTarget.FillPlaceholders("Hello {player}", variables));
```
```cpp
UtilityFunctions::print(target->build_url(variables));
UtilityFunctions::print(HTTPRequestTarget::fill_placeholders("Hello {player}", variables));
```

### Query and body encoding

- **Query:** keys and values are URI-encoded, an `Array` value repeats the key, a `null` value adds only the key (rules of `HTTPClient.query_string_from_dict()`). An existing query string in `url` is extended with `&`; a fragment stays at the end.
- **None:** no body, no `Content-Type`. **Text:** `body_text`, `text/plain; charset=utf-8`.
- **JSON:** `body_fields` through `JSON.stringify()`, `application/json`. **Form:** `body_fields` encoded like the query, `application/x-www-form-urlencoded`. For both, an empty `body_fields` sends `body_text` instead.
- **Binary:** `body_data` unchanged, `application/octet-stream`.
- **Content-Type** is added unless `headers` already has one (case-insensitive); your own header wins.

```gdscript
print(HTTPRequestTarget.encode_query({ "q": "red apple", "tag": ["a", "b"], "flag": null }))
# q=red%20apple&tag=a&tag=b&flag
```
```csharp
GD.Print(HttpRequestTarget.EncodeQuery(new Godot.Collections.Dictionary { { "q", "red apple" }, { "tag", new Godot.Collections.Array { "a", "b" } }, { "flag", default } }));
```
```cpp
Dictionary fields;
fields["q"] = "red apple";
fields["tag"] = Array::make("a", "b");
fields["flag"] = Variant();
UtilityFunctions::print(HTTPRequestTarget::encode_query(fields));
```

### Per-request options

`timeout`, `accept_gzip` and `max_redirects` of the target replace the node's values for that one request; the node's properties do not change.

```gdscript
target.timeout = 5.0       # 0.0 disables the timeout
target.accept_gzip = false
target.max_redirects = 2   # -1 allows any number
http.request_target(target, variables)
```
```csharp
target.Timeout = 5.0;
target.AcceptGzip = false;
target.MaxRedirects = 2;
http.RequestTarget(target, variables);
```
```cpp
target->set_timeout(5.0);
target->set_accept_gzip(false);
target->set_max_redirects(2);
request->request_target(target, variables);
```

### Class names

Godot writes acronyms in capitals (`HTTPRequest`, `HTTPClient`), so the new classes are `HTTPRequestTarget` and `HTTPResponse` in GDScript and C++. The C# glue turns them into `HttpRequestTarget` and `HttpResponse`, next to `HttpRequest` and `HttpClient`.

## Platforms

| Platform | Works | Notes |
|---|---|---|
| Windows, Linux, macOS, iOS | ✔ | |
| Android | ✔ | Needs the `INTERNET` permission in the export preset, as for `HTTPRequest`. |
| Web | ✔ | The browser's fetch sends the request, so CORS applies. The browser may override some headers (for example `Accept-Encoding`). `max_redirects` is ignored. `use_threads` is ignored in single-threaded builds. |

## Limitations

- Not covered: retries, backoff, caching, request queues, authentication helpers (put tokens into `headers`, for example `Bearer {token}`), multipart bodies (build the body yourself and use `BODY_TYPE_BINARY` with your own `Content-Type`).
- `CONNECT` cannot be sent through `HTTPRequest` (`HTTPClient` needs `host:port`); this was already true before.
- Placeholders without a value stay in the text unchanged. Check your `variables`.
- Do not start several requests on one `HTTPRequest` node at the same time; use one node per request, as with `request()`.

Classes: [HTTPRequestTarget](Class-HTTPRequestTarget), [HTTPResponse](Class-HTTPResponse), [HTTPRequest](Class-HTTPRequest).
Issue: #100
