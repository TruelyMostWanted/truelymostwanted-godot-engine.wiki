# HTTP requests

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#100](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/100) [!114](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/114)

Describe a web request once, as a resource, and send it from anywhere with different values: a leaderboard upload, a login, a news feed. An `HTTPRequestTarget` holds the URL, method, query, headers and a typed body with `{name}` placeholders; `HTTPRequest.request_target()` fills them in and sends it, and the answer arrives as an `HTTPResponse`.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Post a score as JSON](#post-a-score-as-json)<br>
3\. [Describe the request in the Inspector](#describe-the-request-in-the-inspector)<br>
4\. [Check what will be sent](#check-what-will-be-sent)<br>
5\. [Give one request a shorter timeout](#give-one-request-a-shorter-timeout)<br>
6\. [Wire a request to the node](#wire-a-request-to-the-node)<br>
7\. [Further](#further)<br>
&emsp;7.1\. [Platforms](#platforms)<br>
&emsp;7.2\. [Limitations](#limitations)
<!-- /toc -->

## How it works

When a target is sent, every `{name}` in `url`, `headers`, `query` and the body is replaced by the matching entry of a `variables` dictionary; unknown placeholders stay as they are. The query is URI-encoded, placeholders in `url` are not (they may hold a host or several path segments), so put user input into `query`. The body type decides the encoding and the `Content-Type`: text, JSON, URL-encoded form or binary. The node's new signal `response_received` delivers an `HTTPResponse` with result, status code, headers and body, for every request, also for `request()`. The keys of `HTTPResponse.headers` are lowercase (`response.get_header("X-Echo")` ignores the case), and `get_json()` returns numbers as floats. In C#, the classes are called `HttpRequestTarget` and `HttpResponse`.

Full API: [HTTPRequestTarget](Class-HTTPRequestTarget), [HTTPResponse](Class-HTTPResponse), [HTTPRequest](Class-HTTPRequest).

## Post a score as JSON

**GDScript**
```gdscript
func _ready() -> void:
	var http := HTTPRequest.new()
	add_child(http)
	http.response_received.connect(_on_response_received)

	var target := HTTPRequestTarget.new()
	target.url = "https://example.com/api/players/{id}"
	target.method = HTTPClient.METHOD_POST
	target.headers = { "Authorization": "Bearer {token}" }
	target.body_type = HTTPRequestTarget.BODY_TYPE_JSON
	target.body_fields = { "name": "{player}", "score": 100 }
	http.request_target(target, { "id": 7, "token": "abc", "player": "Ada" })

func _on_response_received(response: HTTPResponse) -> void:
	if response.is_success():
		print(response.status_code, " ", response.get_json())
	else:
		print("Request failed: ", response.result, " ", response.status_code)
```

**C#**
```csharp
public override void _Ready()
{
    var http = new HttpRequest();
    AddChild(http);
    http.ResponseReceived += OnResponseReceived;

    var target = new HttpRequestTarget
    {
        Url = "https://example.com/api/players/{id}",
        Method = HttpClient.Method.Post,
        Headers = new Godot.Collections.Dictionary { { "Authorization", "Bearer {token}" } },
        BodyType = HttpRequestTarget.BodyTypeEnum.Json,
        BodyFields = new Godot.Collections.Dictionary { { "name", "{player}" }, { "score", 100 } },
    };
    http.RequestTarget(target, new Godot.Collections.Dictionary { { "id", 7 }, { "token", "abc" }, { "player", "Ada" } });
}

private void OnResponseReceived(HttpResponse response)
{
    if (response.IsSuccess())
    {
        GD.Print(response.StatusCode, " ", response.GetJson());
    }
    else
    {
        GD.Print("Request failed: ", response.Result, " ", response.StatusCode);
    }
}
```

**C++ (GDExtension)**
```cpp
void Leaderboard::_ready() {
	HTTPRequest *http = memnew(HTTPRequest);
	add_child(http);
	http->connect("response_received", callable_mp(this, &Leaderboard::on_response_received));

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
	http->request_target(target, variables);
}

void Leaderboard::on_response_received(const Ref<HTTPResponse> &p_response) {
	UtilityFunctions::print(p_response->get_status_code(), " ", p_response->get_json());
}
```

Send one request at a time per `HTTPRequest` node; use one node per parallel request.

## Describe the request in the Inspector

Create an `HTTPRequestTarget` (**New Resource... > HTTPRequestTarget**), fill in the URL, method and body, and save it, for example as `res://api/post_score.tres`. The **Body** group shows only the fields the chosen type uses (for JSON: **Fields**, and **Text** for a body without fields). Then send it with `http.request_target(load("res://api/post_score.tres"), variables)`.

![Inspector of an HTTPRequestTarget with a JSON body](images/HTTP-Requests/insp-http-request-target.png)

A target with a query, saved as `.tres`:

```ini
[gd_resource type="HTTPRequestTarget" format=3]

[resource]
url = "https://example.com/api/players/{id}"
method = 2
query = {
"page": 2,
"q": "{term}"
}
headers = {
"Authorization": "Bearer {token}"
}
body_type = 2
body_fields = {
"name": "{player}",
"score": 100
}
```

## Check what will be sent

The `build_*()` methods return what `request_target()` would send, for a test or a log.

**GDScript**
```gdscript
var variables := { "id": 7, "term": "red apple", "token": "abc", "player": "Ada" }
print(target.build_url(variables))
print(target.build_headers(variables))
print(target.build_body(variables).get_string_from_utf8())
```

**C#**
```csharp
var variables = new Godot.Collections.Dictionary { { "id", 7 }, { "term", "red apple" }, { "token", "abc" }, { "player", "Ada" } };
GD.Print(target.BuildUrl(variables));
GD.Print(target.BuildHeaders(variables));
GD.Print(target.BuildBody(variables).GetStringFromUtf8());
```

**C++ (GDExtension)**
```cpp
UtilityFunctions::print(target->build_url(variables));
UtilityFunctions::print(target->build_headers(variables));
UtilityFunctions::print(target->build_body(variables).get_string_from_utf8());
```

Output for the target above, with the query `{ "page": 2, "q": "{term}" }`:

```text
https://example.com/api/players/7?page=2&q=red%20apple
["Authorization: Bearer abc", "Content-Type: application/json"]
{"name":"Ada","score":100}
```

`HTTPRequestTarget.encode_query({ "q": "red apple", "tag": ["a", "b"], "flag": null })` returns `q=red%20apple&tag=a&tag=b&flag`: an array repeats the key, `null` adds only the key. A `Content-Type` in your own `headers` wins over the one of the body type.

## Give one request a shorter timeout

`timeout`, `gzip` and `max_redirects` of a target replace the node's values for that request only. A new target inherits them: `timeout = -1`, `max_redirects = -2` and `gzip = GZIP_MODE_INHERIT` (C#: `GZip`, `GZipMode.Inherit`) use the `timeout`, `max_redirects` and `accept_gzip` of the node, which never change.

**GDScript**
```gdscript
target.timeout = 5.0
target.max_redirects = 2
http.request_target(target, variables)
```

**C#**
```csharp
target.Timeout = 5.0;
target.MaxRedirects = 2;
http.RequestTarget(target, variables);
```

**C++ (GDExtension)**
```cpp
target->set_timeout(5.0);
target->set_max_redirects(2);
http->request_target(target, variables);
```

## Wire a request to the node

`HTTPRequest.target` holds the request that the node sends, so a scene can set it in the Inspector. Call `request_target()` with `null` to send it. `request()` and `request_raw()` ignore `target`.

**GDScript**
```gdscript
$HTTPRequest.timeout = 10.0
$HTTPRequest.target = preload("res://api/get_user.tres")
$HTTPRequest.request_target(null, { "id": "42" })
```

**C#**
```csharp
var http = GetNode<HttpRequest>("HTTPRequest");
http.Timeout = 10.0;
http.Target = GD.Load<HttpRequestTarget>("res://api/get_user.tres");
http.RequestTarget(null, new Godot.Collections.Dictionary { { "id", "42" } });
```

**C++ (GDExtension)**
```cpp
http->set_timeout(10.0);
http->set_target(ResourceLoader::get_singleton()->load("res://api/get_user.tres"));
http->request_target(nullptr, Dictionary());
```

The target keeps the inherit values, so the request uses the timeout of 10 s from the node. The Inspector preview of a selected node's target shows these values and says that they come from the node.

## Further

### Platforms

All platforms. Android needs the `INTERNET` permission in the export preset. On the Web, the browser sends the request: CORS applies, some headers may be replaced, and `max_redirects` is ignored.

### Limitations

- No retries, caching, request queues or multipart bodies (build a multipart body yourself and send it as binary with your own `Content-Type`).
- `CONNECT` can't be sent through `HTTPRequest`.
- Placeholders without a value stay in the text.

Issue: #100
