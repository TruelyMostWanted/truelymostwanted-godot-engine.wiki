# Saved HTTP responses

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#925](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/925)

Keep the answer of a server as a file, or write one by hand. On this page a leaderboard still shows its last list when the network is gone, and you test what happens when the server is down. Sending a request is explained in [[HTTP-Requests]], every name in [[Class-HTTPResponse]].

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Use it](#use-it)<br>
&emsp;3.1\. [1. Show the board](#1-show-the-board)<br>
&emsp;3.2\. [2. Save a good answer](#2-save-a-good-answer)<br>
&emsp;3.3\. [3. Show the saved answer when the network is gone](#3-show-the-saved-answer-when-the-network-is-gone)<br>
&emsp;3.4\. [4. Write an answer by hand](#4-write-an-answer-by-hand)<br>
&emsp;3.5\. [5. Test an error](#5-test-an-error)<br>
&emsp;3.6\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;3.7\. [C++ (GDExtension)](#c-gdextension)<br>
4\. [Example](#example)<br>
5\. [Further](#further)
<!-- /toc -->

## Where you see it

A saved answer is a resource. It opens in the inspector:

![Sketch of the inspector: a new answer, a text body, a picture as body and an error answer](images/Saved-HTTP-Responses/inspector.png)

A saved answer with a text body in the inspector:

![Inspector of a saved HTTPResponse with Result, Status Code, Headers and Text](images/Saved-HTTP-Responses/insp-http-response.png)

## Data model and files

An [HTTPResponse](Class-HTTPResponse) holds the result, the status, the headers and the body. As a `.tres` file, a short text body is readable:

```ini
[gd_resource type="HTTPResponse" format=3]

[resource]
raw_headers = PackedStringArray("Content-Type: application/json")
text = "{\"players\": [{\"name\": \"Ada\", \"score\": 1200}]}"
```

Success and status 200 are the defaults, so they are not written. A picture or a body above 64 KiB is saved as bytes.

## Use it

### 1. Show the board

One function shows an answer. It does not care where the answer comes from.

**GDScript**
```gdscript
# leaderboard.gd
extends Control

const SAVED_PATH = "user://leaderboard.tres"

func _ready() -> void:
	$HTTPRequest.response_received.connect(_on_response_received)
	$HTTPRequest.request("https://example.com/api/leaderboard")

func show_board(response: HTTPResponse) -> void:
	for player in response.get_json()["players"]:
		var label := Label.new()
		label.text = "%s  %d" % [player["name"], player["score"]]
		$Players.add_child(label)
```

**C#**
```csharp
// Leaderboard.cs
public partial class Leaderboard : Control
{
    private const string SavedPath = "user://leaderboard.tres";

    public override void _Ready()
    {
        var http = GetNode<HttpRequest>(path: "HTTPRequest");
        http.ResponseReceived += OnResponseReceived;
        http.Request(url: "https://example.com/api/leaderboard");
    }

    private void ShowBoard(HttpResponse response)
    {
        var data = response.GetJson().AsGodotDictionary();
        foreach (Variant entry in data["players"].AsGodotArray())
        {
            var player = entry.AsGodotDictionary();
            var label = new Label { Text = $"{player["name"]}  {player["score"]}" };
            GetNode(path: "Players").AddChild(node: label);
        }
    }
}
```

### 2. Save a good answer

Take out what is secret, then save it like every resource.

**GDScript**
```gdscript
func _on_response_received(response: HTTPResponse) -> void:
	if response.is_success():
		show_board(response)
		response.remove_header("Set-Cookie")
		var error := ResourceSaver.save(response, SAVED_PATH)
		if error != OK:
			push_warning("Leaderboard not saved: ", error_string(error))
	else:
		show_saved_board()
```

**C#**
```csharp
private void OnResponseReceived(HttpResponse response)
{
    if (response.IsSuccess())
    {
        ShowBoard(response: response);
        response.RemoveHeader(name: "Set-Cookie");
        Error error = ResourceSaver.Save(resource: response, path: SavedPath);
        if (error != Error.Ok)
        {
            GD.PushWarning("Leaderboard not saved: ", error);
        }
    }
    else
    {
        ShowSavedBoard();
    }
}
```

The request itself is never saved with the answer, so your keys stay out of the file.

### 3. Show the saved answer when the network is gone

![Sketch of the game: the board online, offline with the saved list, without a file and with a broken file](images/Saved-HTTP-Responses/game.png)

**GDScript**
```gdscript
func show_saved_board() -> void:
	if not ResourceLoader.exists(SAVED_PATH):
		$Hint.text = "No connection. Play online once to see the board."
		return
	var saved := load(SAVED_PATH) as HTTPResponse
	if saved == null:
		$Hint.text = "The saved board is broken."
		return
	show_board(saved)
	$Hint.text = "No connection. Board from " + saved.get_header("Date", "an earlier day")
```

**C#**
```csharp
private void ShowSavedBoard()
{
    var hint = GetNode<Label>(path: "Hint");
    if (!ResourceLoader.Exists(path: SavedPath))
    {
        hint.Text = "No connection. Play online once to see the board.";
        return;
    }
    var saved = ResourceLoader.Load(path: SavedPath) as HttpResponse;
    if (saved == null)
    {
        hint.Text = "The saved board is broken.";
        return;
    }
    ShowBoard(response: saved);
    hint.Text = "No connection. Board from " + saved.GetHeader(name: "Date", @default: "an earlier day");
}
```

`Date` is a header that most servers send.

### 4. Write an answer by hand

The server is not ready yet, but you know what it will send. In the FileSystem dock choose **Create New > Resource...**, pick `HTTPResponse` and save it as `res://samples/board.tres`.

![Sketch: the dialog for a new resource with HTTPResponse, and the new file in the FileSystem dock](images/Saved-HTTP-Responses/create-file.png)

Write the body into **Text**. Then hand the file to the function that shows it:

**GDScript**
```gdscript
show_board(load("res://samples/board.tres"))
```

**C#**
```csharp
ShowBoard(response: GD.Load<HttpResponse>(path: "res://samples/board.tres"));
```

Loading the same file twice gives the same object. To change a sample in a script, take a copy with `duplicate()` first.

### 5. Test an error

Set **Result** or **Status Code** in the inspector, or build the answer in a script:

**GDScript**
```gdscript
var server_down := HTTPResponse.new()
server_down.result = HTTPRequest.RESULT_CANT_CONNECT
server_down.status_code = 0
_on_response_received(server_down)  # shows the saved board

var not_found := HTTPResponse.new()
not_found.status_code = 404
not_found.set_header("Content-Type", "application/json")
not_found.text = '{"error": "no such board"}'
_on_response_received(not_found)
```

**C#**
```csharp
var serverDown = new HttpResponse();
serverDown.Result = HttpRequest.Result.CantConnect;
serverDown.StatusCode = 0;
OnResponseReceived(response: serverDown);  // shows the saved board

var notFound = new HttpResponse();
notFound.StatusCode = 404;
notFound.SetHeader(name: "Content-Type", value: "application/json");
notFound.Text = "{\"error\": \"no such board\"}";
OnResponseReceived(response: notFound);
```

### When something goes wrong

| You see | Why | What to do |
|---|---|---|
| A header is still in the file after `headers.erase()` | `headers` is a copy. | Use `remove_header()`. |
| `target` is `null` after loading | The request is never saved, it can hold keys. | Load the request from its own file. |
| An old answer after saving a new one | The old one is still in use, and `load()` returns the one in memory. | `ResourceLoader.load(path, "", ResourceLoader.CACHE_MODE_REPLACE)` |
| **Body** instead of **Text** in the inspector | The body is no text, has Windows line ends or is above 64 KiB. | Nothing, it is saved byte for byte. |
| `get_json()` returns `null` | The text is not valid JSON. | Check **Text** in the inspector. |

### C++ (GDExtension)

godot-cpp knows the new methods of `HTTPResponse` by name only if you regenerate `extension_api.json` with this engine, so the example uses `call()`.

```cpp
#include <godot_cpp/classes/resource_loader.hpp>
#include <godot_cpp/classes/resource_saver.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

// Save a good answer.
void save_answer(const Ref<Resource> &p_response) {
    if (bool(p_response->call("is_success"))) {
        p_response->call("remove_header", "Set-Cookie"); // a secret of this player
        ResourceSaver::get_singleton()->save(p_response, "user://leaderboard.tres");
    }
}

// Show the saved answer when the network is gone.
void show_saved() {
    Ref<Resource> saved = ResourceLoader::get_singleton()->load("user://leaderboard.tres");
    if (saved.is_valid()) {
        UtilityFunctions::print(saved->call("get_json"));
    }
}
```

## Example

The leaderboard of this page in GDScript and C#: [`minimal-test-projects/saved-http-responses`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/saved-http-responses)

## Further

- Load only files that your game or your project wrote. A `.tres` file from somebody else can contain a script.
- For a large download take `HTTPRequest.download_file`. It writes the file directly and the body stays empty.
- For a test with a real connection on your own computer, see [[HTTP-Server]].
- Platforms: all. On the web the browser keeps `user://` until the player deletes the data of the page.
- Issue: [#925](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/925)
