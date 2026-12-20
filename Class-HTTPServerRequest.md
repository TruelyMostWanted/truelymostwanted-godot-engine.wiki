# HTTPServerRequest

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#671](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/671)

**Inherits:** RefCounted < Object

One request received by an [HTTPServer].

Guide: [[HTTP-Server]].

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
5\. [Method Descriptions](#method-descriptions)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description
`HTTPServerRequest` is passed to a route handler and to `HTTPServer.request_received`, together with the [HTTPServerResponse]. All properties are read-only.

For `GET /items/42?sort=name+asc` on the route `"/items/{id}"`: `path` is `"/items/42"`, `query_string` is `"sort=name+asc"`, `query` is `{"sort": "name asc"}` and `parameters` is `{"id": "42"}`.

```gdscript
func _on_item(request: HTTPServerRequest, response: HTTPServerResponse):
	var id: String = request.parameters["id"]
	var data = request.get_json()
	response.send_json(200, {"id": id, "received": data})
```
```csharp
private void OnItem(HttpServerRequest request, HttpServerResponse response)
{
	string id = request.Parameters["id"].AsString();
	Variant data = request.GetJson();
	response.SendJson(200, new Godot.Collections.Dictionary { { "id", id }, { "received", data } });
}
```

## Properties
| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.0 | PackedByteArray | body | |
| 0.3.0 | Dictionary | headers | |
| 0.3.0 | HTTPClient.Method | method | |
| 0.3.0 | Dictionary | parameters | |
| 0.3.0 | String | path | |
| 0.3.0 | Dictionary | query | |
| 0.3.0 | String | query_string | |
| 0.3.0 | PackedStringArray | raw_headers | |
| 0.3.0 | String | remote_address | |
| 0.3.0 | int | remote_port | |
| 0.3.0 | bool | secure | |

## Methods
| Version | Return | Method |
|---|---|---|
| 0.3.0 | Dictionary | `get_form() const` |
| 0.3.0 | String | `get_header(name: String, default: String = "") const` |
| 0.3.0 | Variant | `get_json() const` |
| 0.3.0 | String | `get_text() const` |

## Property Descriptions
- **body**: the request body, as long as its `Content-Length`. Empty without a body.
- **headers**: lower-case names mapped to values; repeated headers joined with `", "`.
- **method**: the request method.
- **parameters**: values of the `{name}` segments of the matched pattern. Empty for `request_received`.
- **path**: path without the query, each segment decoded by the server (invalid UTF-8 from the client is not printed; a segment that does not decode gets `400`). Segments `.`, `..` or decoding to `/` or NUL get `400`.
- **query**: names mapped to values, decoded with `+` as space. For a repeated name the last value wins. A key or value that is not valid UTF-8 is kept as received.
- **query_string**: the query as received, without `?`.
- **raw_headers**: header lines as `"Name: value"`, in the order received.
- **remote_address**: client IP without brackets for IPv6. IPv4 clients show as `127.0.0.1`.
- **remote_port**: client port.
- **secure**: `true` if the request arrived over TLS, on a server that listens with `TLSOptions`.

## Method Descriptions
- **get_form**: the body of an `application/x-www-form-urlencoded` request as names mapped to values. Other content types, also `multipart/form-data`, print an error and return an empty dictionary.
- **get_header**: value of the header, compared without case, or `default`.
- **get_json**: body parsed as JSON, or `null` if empty or not JSON. No error printed.
- **get_text**: body decoded as UTF-8, or an empty string if not valid UTF-8. No error printed.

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

Issues: #687, #688

## Guides

- No guide yet.
