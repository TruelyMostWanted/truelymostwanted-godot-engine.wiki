# City Maps

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#936](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/936)

Put a real town from [OpenStreetMap](https://www.openstreetmap.org) into a 2D game. This page does it for a parcel van in Vaduz: from the map file to the streets, the schools, your own colors and a minimap. Every name is explained in [[Class-OpenStreetMap2D]] and [[Class-OpenStreetMap]].

OpenStreetMap and OSM are trademarks of the OpenStreetMap Foundation, used here as its [trademark policy](https://osmfoundation.org/wiki/Trademark_Policy) allows. This engine and its classes are not endorsed by or affiliated with the OpenStreetMap Foundation.

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Use it](#use-it)<br>
&emsp;3.1\. [1. Get a map file](#1-get-a-map-file)<br>
&emsp;3.2\. [2. Choose a part of it](#2-choose-a-part-of-it)<br>
&emsp;3.3\. [3. Show the town](#3-show-the-town)<br>
&emsp;3.4\. [4. Start at a real place](#4-start-at-a-real-place)<br>
&emsp;3.5\. [5. Find schools, shops and streets](#5-find-schools-shops-and-streets)<br>
&emsp;3.6\. [6. Change single colors](#6-change-single-colors)<br>
&emsp;3.7\. [7. Make a look of your own](#7-make-a-look-of-your-own)<br>
&emsp;3.8\. [8. Change the colors at night](#8-change-the-colors-at-night)<br>
&emsp;3.9\. [9. Make houses solid](#9-make-houses-solid)<br>
&emsp;3.10\. [10. Add a minimap](#10-add-a-minimap)<br>
&emsp;3.11\. [11. Open a map of the player](#11-open-a-map-of-the-player)<br>
&emsp;3.12\. [The rules of the data](#the-rules-of-the-data)<br>
&emsp;3.13\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;3.14\. [C++ (GDExtension)](#c-gdextension)<br>
4\. [Example](#example)<br>
5\. [Further](#further)<br>
6\. [Measurements](#measurements)
<!-- /toc -->

## Where you see it

In the game, the town has streets, water, green areas and houses. Its source stands in the lower right corner:

![Sketch of the game: a van in the streets of Vaduz, and the same town from farther away](images/City-Maps/game-drive.png)

In the editor, the map is in the 2D view as soon as the file is set:

![Sketch of the editor: Scene dock, 2D view with the town, inspector of the OpenStreetMap2D](images/City-Maps/editor-2d-view.png)

<!-- chapter 3: screenshots of an own small town instead of the sketches -->

## Data model and files

- `res://maps/liechtenstein.osm.pbf`: the map file. The editor makes a [[Class-OpenStreetMap]] of it, like a texture of a picture.
- `res://maps/night_style.tres`: an own look, a [[Class-OpenStreetMapStyle]].
- The scene:
  - `Game` (Node2D) with the script below
    - `City` (OpenStreetMap2D)
    - `Van` (CharacterBody2D)
      - `Camera2D` (Camera2D)

A map consists of features. Every street, house and bus stop is one, with a shape in meters and tags such as `highway` = `residential` or `name` = `Städtle`.

## Use it

### 1. Get a map file

| You need | Take |
|---|---|
| A few streets | [openstreetmap.org](https://www.openstreetmap.org/export), button Export. It saves an `.osm` file. |
| A town or more | [Geofabrik](https://download.geofabrik.de/). It has countries and cities as `.osm.pbf`. |
| A town that does not exist | Draw it with [JOSM](https://josm.openstreetmap.de/) and save it as `.osm`. Never upload it to OpenStreetMap. |

Liechtenstein has 3.5 MB as `.osm.pbf` and more than 44 MB as `.osm`. So take `.osm.pbf` if you can choose.

### 2. Choose a part of it

1. Copy the file into the project and click it in the FileSystem dock.
2. In the import dock, set "Center Latitude" to 47.1392 and "Center Longitude" to 9.5215. On openstreetmap.org, a right click and "Show address" gives you both numbers for any place.
3. Set "Size" to 2000 x 2000 meters and click Reimport.

![Sketch of the import dock with center and size, and of the messages when an import fails](images/City-Maps/import-dock.png)

The game only contains this part, about 1 MB.

### 3. Show the town

1. Add an `OpenStreetMap2D` to the scene and drag the file onto "Map".
2. Set "Pixels Per Meter" to fit your pictures. With 8, a van of 5 m is 40 pixels long.
3. Run the game. There is no script yet, and the town is there.

### 4. Start at a real place

The map works in meters, and its center is (0, 0). `get_position()` turns latitude and longitude into meters, `map_to_global()` turns meters into a place in the scene.

**GDScript**
```gdscript
extends Node2D

@onready var city: OpenStreetMap2D = $City

func _ready() -> void:
	var town_hall := city.map.get_position(47.1407, 9.5219)
	$Van.global_position = city.map_to_global(town_hall)

func print_place_of_van() -> void:
	var place := city.global_to_map($Van.global_position)
	print("%.4f, %.4f" % [city.map.get_latitude(place), city.map.get_longitude(place)])
```

**C#**
```csharp
using Godot;

public partial class Game : Node2D
{
    private OpenStreetMap2D _city;
    private Node2D _van;

    public override void _Ready()
    {
        _city = GetNode<OpenStreetMap2D>(path: "City");
        _van = GetNode<Node2D>(path: "Van");
        Vector2 townHall = _city.Map.GetPosition(latitude: 47.1407, longitude: 9.5219);
        _van.GlobalPosition = _city.MapToGlobal(mapPosition: townHall);
    }

    private void PrintPlaceOfVan()
    {
        Vector2 place = _city.GlobalToMap(globalPosition: _van.GlobalPosition);
        GD.Print($"{_city.Map.GetLatitude(position: place):F4}, {_city.Map.GetLongitude(position: place):F4}");
    }
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/node2d.hpp>
#include <godot_cpp/classes/resource.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

class Game : public Node2D {
	GDCLASS(Game, Node2D)

	Node2D *city = nullptr;
	Node2D *van = nullptr;
	Ref<Resource> map;

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		city = get_node<Node2D>("City");
		van = get_node<Node2D>("Van");
		map = city->get("map");
		Vector2 town_hall = map->call("get_position", 47.1407, 9.5219);
		van->set_global_position(city->call("map_to_global", town_hall));
	}

	void print_place_of_van() {
		Vector2 place = city->call("global_to_map", van->get_global_position());
		UtilityFunctions::print(map->call("get_latitude", place), ", ", map->call("get_longitude", place));
	}
};
```

Keep latitude and longitude in two `float` values. A `Vector2` is too coarse for them and can be off by more than a meter.

### 5. Find schools, shops and streets

`find_features()` gives numbers. With such a number you get the tags, the shape and the center. The [list of all tags](https://wiki.openstreetmap.org/wiki/Map_features) is in the OpenStreetMap wiki.

**GDScript**
```gdscript
func mark_schools() -> void:
	for index in city.map.find_features("amenity", "school"):
		var label := Label.new()
		label.text = city.map.get_feature_tags(index).get("name", "School")
		add_child(label)
		label.global_position = city.map_to_global(city.map.get_feature_center(index))
```

**C#**
```csharp
private void MarkSchools()
{
    foreach (int index in _city.Map.FindFeatures(tagKey: "amenity", tagValue: "school"))
    {
        var tags = _city.Map.GetFeatureTags(index: index);
        var label = new Label();
        label.Text = tags.ContainsKey(key: "name") ? tags["name"].AsString() : "School";
        AddChild(node: label);
        label.GlobalPosition = _city.MapToGlobal(mapPosition: _city.Map.GetFeatureCenter(index: index));
    }
}
```

**C++ (GDExtension)**
```cpp
// Also needs <godot_cpp/classes/label.hpp>.
void Game::mark_schools() {
	PackedInt32Array schools = map->call("find_features", "amenity", "school");
	for (int index : schools) {
		Dictionary tags = map->call("get_feature_tags", index);
		Label *label = memnew(Label);
		label->set_text(tags.get("name", "School"));
		add_child(label);
		label->set_global_position(city->call("map_to_global", map->call("get_feature_center", index)));
	}
}
```

An address is a tag too: `find_features("addr:street", "Städtle")` gives all houses of a street, and `addr:housenumber` is the number.

The numbers of the features change when you import the file again. In a save game, keep `get_feature_id()`, such as `way/28712183`.

### 6. Change single colors

Red houses, dark water? No style is needed for that:

1. Click the node and open "Color Overrides" in the inspector. There are 15 [categories](Class-OpenStreetMap2D#enum-colorcategory), such as Main Roads, Buildings, Water and Grass.
2. Each one shows the color of the style. Tick the one you want to change.
3. Choose another color. The map changes at once. Without the tick, the style decides again.

![Sketch of the inspector with the group Color Overrides, and of a town before and after](images/City-Maps/color-overrides.png)

It works like theme overrides of a button, and only this node changes. A wide river is an area in the file and belongs to Water, a brook belongs to Rivers. Give both the same color.

The same in code, also while the game runs:

**GDScript**
```gdscript
func show_flood() -> void:
	city.set_color_override(OpenStreetMap2D.COLOR_CATEGORY_WATER, Color.SADDLE_BROWN)
	city.set_color_override(OpenStreetMap2D.COLOR_CATEGORY_RIVERS, Color.SADDLE_BROWN)

func end_flood() -> void:
	city.clear_color_override(OpenStreetMap2D.COLOR_CATEGORY_WATER)
	city.clear_color_override(OpenStreetMap2D.COLOR_CATEGORY_RIVERS)
```

**C#**
```csharp
private void ShowFlood()
{
    _city.SetColorOverride(category: OpenStreetMap2D.ColorCategory.Water, color: Colors.SaddleBrown);
    _city.SetColorOverride(category: OpenStreetMap2D.ColorCategory.Rivers, color: Colors.SaddleBrown);
}

private void EndFlood()
{
    _city.ClearColorOverride(category: OpenStreetMap2D.ColorCategory.Water);
    _city.ClearColorOverride(category: OpenStreetMap2D.ColorCategory.Rivers);
}
```

**C++ (GDExtension)**
```cpp
static constexpr int WATER = 8; // COLOR_CATEGORY_WATER
static constexpr int RIVERS = 9; // COLOR_CATEGORY_RIVERS

void Game::show_flood() {
	city->call("set_color_override", WATER, Color(0.545, 0.271, 0.075));
	city->call("set_color_override", RIVERS, Color(0.545, 0.271, 0.075));
}

void Game::end_flood() {
	city->call("clear_color_override", WATER);
	city->call("clear_color_override", RIVERS);
}
```

### 7. Make a look of your own

For other widths, fewer things or a look for several maps, make a style:

1. Click "Create Style" in the inspector of the node. You get a copy of the built-in look.
2. Open a rule and change its color, width or edge. The map changes at once.
3. Remove a rule to hide what it draws. Rules further down lie on top.
4. Save the style as `night_style.tres`, so other maps can use it.

![Sketch of three looks of the same town, and of a style in the inspector](images/City-Maps/looks.png)

| You want | Use |
|---|---|
| Another color on one map | Color override at the node |
| The same look on several maps | Style |
| Other widths, another order, hide something | Style |
| A color for something rare, such as cemeteries or bridges | A rule in the style. Cemeteries belong to Grass, so leave the tick at Grass off. |

The order is always the same: the built-in look, or your style in its place. Then the overrides of the node win. So if a color of your style has no effect, look for a tick at the node.

### 8. Change the colors at night

Swap the style when the dark mode of the [color tokens](Color-Tokens) changes:

**GDScript**
```gdscript
const NIGHT: OpenStreetMapStyle = preload("res://maps/night_style.tres")

func follow_dark_mode() -> void:
	ColorTokenServer.tokens_changed.connect(update_look)
	update_look()

func update_look() -> void:
	city.style = NIGHT if ColorTokenServer.is_dark() else null
```

**C#**
```csharp
private OpenStreetMapStyle _night = GD.Load<OpenStreetMapStyle>(path: "res://maps/night_style.tres");

private void FollowDarkMode()
{
    ColorTokenServer.TokensChanged += UpdateLook;
    UpdateLook();
}

private void UpdateLook()
{
    _city.Style = ColorTokenServer.IsDark() ? _night : null;
}
```

**C++ (GDExtension)**
```cpp
// Also needs <godot_cpp/classes/engine.hpp> and <godot_cpp/classes/resource_loader.hpp>.
void Game::follow_dark_mode() {
	night = ResourceLoader::get_singleton()->load("res://maps/night_style.tres"); // Ref<Resource> night;
	Object *tokens = Engine::get_singleton()->get_singleton("ColorTokenServer");
	tokens->connect("tokens_changed", callable_mp(this, &Game::update_look));
	update_look();
}

void Game::update_look() {
	Object *tokens = Engine::get_singleton()->get_singleton("ColorTokenServer");
	city->set("style", tokens->call("is_dark") ? Variant(night) : Variant());
}
```

`null` is the built-in look.

An override does not know day and night. It wins over both styles, so green grass would stay bright at night. If you use overrides, set them again at the same moment, for example from two tokens of your own. `update_look()` from above then becomes:

**GDScript**
```gdscript
func update_look() -> void:
	city.style = NIGHT if ColorTokenServer.is_dark() else null
	city.set_color_override(OpenStreetMap2D.COLOR_CATEGORY_BACKGROUND, ColorTokenServer.get_color(&"map_ground"))
	city.set_color_override(OpenStreetMap2D.COLOR_CATEGORY_BUILDINGS, ColorTokenServer.get_color(&"map_buildings"))
```

**C#**
```csharp
private void UpdateLook()
{
    _city.Style = ColorTokenServer.IsDark() ? _night : null;
    _city.SetColorOverride(category: OpenStreetMap2D.ColorCategory.Background, color: ColorTokenServer.GetColor(token: "map_ground"));
    _city.SetColorOverride(category: OpenStreetMap2D.ColorCategory.Buildings, color: ColorTokenServer.GetColor(token: "map_buildings"));
}
```

**C++ (GDExtension)**
```cpp
void Game::update_look() {
	Object *tokens = Engine::get_singleton()->get_singleton("ColorTokenServer");
	city->set("style", tokens->call("is_dark") ? Variant(night) : Variant());
	city->call("set_color_override", 0, tokens->call("get_color", "map_ground")); // COLOR_CATEGORY_BACKGROUND
	city->call("set_color_override", 5, tokens->call("get_color", "map_buildings")); // COLOR_CATEGORY_BUILDINGS
}
```

### 9. Make houses solid

The map only draws. For a van that bumps into houses, make shapes of the ones nearby:

**GDScript**
```gdscript
func make_houses_solid(around: Vector2, distance: float) -> void:
	var walls := StaticBody2D.new()
	city.add_child(walls)
	var to_pixels := Transform2D.IDENTITY.scaled(Vector2.ONE * city.pixels_per_meter)
	for index in city.map.find_features("building"):
		if city.map.get_feature_center(index).distance_to(around) < distance:
			var shape := CollisionPolygon2D.new()
			shape.polygon = to_pixels * city.map.get_feature_points(index)
			walls.add_child(shape)
```

**C#**
```csharp
private void MakeHousesSolid(Vector2 around, float distance)
{
    var walls = new StaticBody2D();
    _city.AddChild(node: walls);
    Transform2D toPixels = Transform2D.Identity.Scaled(scale: Vector2.One * _city.PixelsPerMeter);
    foreach (int index in _city.Map.FindFeatures(tagKey: "building"))
    {
        if (_city.Map.GetFeatureCenter(index: index).DistanceTo(to: around) < distance)
        {
            var shape = new CollisionPolygon2D();
            shape.Polygon = toPixels * _city.Map.GetFeaturePoints(index: index);
            walls.AddChild(node: shape);
        }
    }
}
```

**C++ (GDExtension)**
```cpp
// Also needs <godot_cpp/classes/static_body2d.hpp> and <godot_cpp/classes/collision_polygon2d.hpp>.
void Game::make_houses_solid(const Vector2 &around, float distance) {
	StaticBody2D *walls = memnew(StaticBody2D);
	city->add_child(walls);
	float pixels = city->get("pixels_per_meter");
	Transform2D to_pixels = Transform2D().scaled(Vector2(pixels, pixels));
	PackedInt32Array houses = map->call("find_features", "building");
	for (int index : houses) {
		Vector2 center = map->call("get_feature_center", index);
		if (center.distance_to(around) < distance) {
			CollisionPolygon2D *shape = memnew(CollisionPolygon2D);
			shape->set_polygon(to_pixels.xform(PackedVector2Array(map->call("get_feature_points", index))));
			walls->add_child(shape);
		}
	}
}
```

Call it with the place of the van and 200 meters. Houses without a tag `building`, such as some garages, stay open.

### 10. Add a minimap

1. Add a `Control` to a `CanvasLayer`, 210 x 160 pixels, and turn on "Clip Contents".
2. Put a second `OpenStreetMap2D` with the name `SmallCity` into it, with the same map and 0.4 pixels per meter.
3. Keep the van in the middle:

**GDScript**
```gdscript
func _process(_delta: float) -> void:
	var small: OpenStreetMap2D = $CanvasLayer/Minimap/SmallCity
	var place := city.global_to_map($Van.global_position)
	small.position = $CanvasLayer/Minimap.size / 2.0 - place * small.pixels_per_meter
```

**C#**
```csharp
public override void _Process(double delta)
{
    var small = GetNode<OpenStreetMap2D>(path: "CanvasLayer/Minimap/SmallCity");
    Vector2 place = _city.GlobalToMap(globalPosition: _van.GlobalPosition);
    small.Position = GetNode<Control>(path: "CanvasLayer/Minimap").Size / 2.0f - place * small.PixelsPerMeter;
}
```

**C++ (GDExtension)**
```cpp
// Also needs <godot_cpp/classes/control.hpp>.
void Game::_process(double p_delta) {
	Node2D *small = get_node<Node2D>("CanvasLayer/Minimap/SmallCity");
	Vector2 place = city->call("global_to_map", van->get_global_position());
	float pixels = small->get("pixels_per_meter");
	small->set_position(get_node<Control>("CanvasLayer/Minimap")->get_size() / 2.0 - place * pixels);
}
```

Footpaths disappear by themselves at this size. The credit is shown once in the window, not in both maps.

![Sketch of a minimap, a map screen with schools, loading, an error and the credits page](images/City-Maps/game-panels.png)

### 11. Open a map of the player

Files in `user://` are read by [[Class-OSMDeserializer]]. In the background, the game goes on and shows the progress:

**GDScript**
```gdscript
var request: LoadRequest

func open_map(path: String) -> void:
	var options := OSMOptions.new()
	options.center_latitude = 47.1392
	options.center_longitude = 9.5215
	options.size = Vector2(2000, 2000)
	var town := OpenStreetMap.new()
	request = OSMDeserializer.request_deserialize_from_file_into(path, town, options)
	request.changed.connect(func(): $CanvasLayer/Bar.value = request.get_ratio() * 100.0)
	request.finished.connect(func(): city.map = town)
	request.failed.connect(func(_error): $CanvasLayer/Message.text = request.get_result().get_error_message())
```

**C#**
```csharp
private LoadRequest _request;

private void OpenMap(string path)
{
    var options = new OsmOptions
    {
        CenterLatitude = 47.1392,
        CenterLongitude = 9.5215,
        Size = new Vector2(x: 2000, y: 2000),
    };
    var town = new OpenStreetMap();
    _request = OsmDeserializer.RequestDeserializeFromFileInto(path: path, target: town, options: options);
    _request.Changed += () => GetNode<ProgressBar>(path: "CanvasLayer/Bar").Value = _request.GetRatio() * 100.0;
    _request.Finished += () => _city.Map = town;
    _request.Failed += error => GetNode<Label>(path: "CanvasLayer/Message").Text = _request.GetResult().GetErrorMessage();
}
```

**C++ (GDExtension)**
```cpp
// Also needs <godot_cpp/classes/class_db_singleton.hpp> and <godot_cpp/classes/ref_counted.hpp>.
void Game::open_map(const String &path) {
	ClassDBSingleton *db = ClassDBSingleton::get_singleton();
	Ref<Resource> options = db->instantiate("OSMOptions");
	options->set("center_latitude", 47.1392);
	options->set("center_longitude", 9.5215);
	options->set("size", Vector2(2000, 2000));
	town = db->instantiate("OpenStreetMap"); // Ref<Resource> town;
	request = db->class_call_static("OSMDeserializer", "request_deserialize_from_file_into", path, town, options); // Ref<RefCounted> request;
	request->connect("finished", callable_mp(this, &Game::show_town));
}

void Game::show_town() {
	city->set("map", town);
	map = town;
}
```

If the file is broken, the old town stays. `request.cancel()` stops reading.

### The rules of the data

The map data is free, also for games that cost money. It has the [Open Database License](https://opendatacommons.org/licenses/odbl/1-0/) (ODbL). This is what it means for a game. It is no legal advice.

| Rule | What you do |
|---|---|
| [Name the source](https://osmfoundation.org/wiki/Licence/Attribution_Guidelines) | Nothing, `OpenStreetMap2D` shows it. Instead it may stand on a splash screen, in the menu or in the credits. Then turn off "Attribution Visible". |
| [Share changed data](https://osmfoundation.org/wiki/Licence/Licence_and_Legal_FAQ) | If you change the map data itself and publish it, offer it under the same license. Colors, game rules and your own levels are not map data. |
| [No lock without a key](https://opendatacommons.org/licenses/odbl/1-0/) | If you encrypt the PCK file of your game, also offer the map file openly, for example as a link in the credits. |

For your own credits page, use `city.map.attribution`.

The engine never loads maps from the internet. If your game does it by itself, use a server of your own or a paid one:

- The [picture tiles of openstreetmap.org](https://operations.osmfoundation.org/policies/tiles/) allow no offline use and no loading ahead.
- The [editing API](https://operations.osmfoundation.org/policies/api/) is not for apps that only read.
- [Overpass](https://dev.overpass-api.de/overpass-doc/en/preface/commons.html) asks apps with many users to run their own server.
- A request for a place can tell a server where your player lives. Ask the player first.

### When something goes wrong

![Sketch of the completion in the script editor, warnings in the Scene dock and errors in the debugger](images/City-Maps/script-and-errors.png)

| What you see | Why | What to do |
|---|---|---|
| A red cross at the file, "more than 2000000 points" | The whole file is too large. | Set center and size in the import dock. |
| "Nothing found around ..." | The center is outside of the file, or latitude and longitude are mixed up. | The message names the area of the file. |
| The sea looks like land | The file only has the coastline, not the sea. | Draw the sea by hand, as a blue `Polygon2D` along the coast. |
| A forest around the town is missing | None of its points is inside the square. | Choose a larger size. |
| The van starts far outside of the town | Latitude and longitude are mixed up. | Latitude comes first. |
| No street names on the map | The map draws no text. | Put labels where you need them, as in step 5. |
| A color of the style has no effect | The node has an override for this category. | Remove its tick in "Color Overrides". |
| An override has no effect | The style has no rule that draws this category. | Add the rule, or start from "Create Style". |
| A bridge lies below the street it crosses | The order comes from the rules, not from the height. | Give `bridge` = `yes` a rule of its own, further down. |

### C++ (GDExtension)

The C++ examples above reach `OpenStreetMap2D`, `OpenStreetMap` and the other classes with `call()`, `get()`, `set()` and `connect()`. godot-cpp knows them by name only if you regenerate `extension_api.json` with this engine. Until then, the node is a `Node2D` and the map is a `Resource`. Register `Game` in your extension like any other class.

<!-- chapter 3: embed of the C++ example -->

## Example

<!-- chapter 3: embed of the parcel game from the test project, with an invented town, GDScript and C# -->

The parcel van from above, with a minimap, a night look and a credits page.

## Further

- Works on Windows, Linux, macOS, Android, iOS and the web, with every renderer. On the web, files of the player come from `user://`, and reading goes on between the frames.
- Within 20 km of the center, distances are less than 1 % wrong.
- Not part of it: a control to move and zoom, maps from the internet, and finding ways. For roads drawn by hand, see [[Free-Paths-In-2D]].
- 3D comes later as a feature of its own, with the working name `OpenStreetMap3D`.
- The maps in the pictures: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).
- Issue: [#936](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/936)

## Measurements

<!-- chapter 3: time to read 2 km from .osm and .osm.pbf, size of the map, time per frame while the camera moves -->
