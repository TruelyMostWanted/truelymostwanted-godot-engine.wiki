# Dialogue graphs

Write dialogue as a [FlowGraph](Class-FlowGraph): [DialogueLineNode](Class-DialogueLineNode) says a line, [DialogueChoiceNode](Class-DialogueChoiceNode) offers [DialogueOption](Class-DialogueOption)s. [FlowGraphPlayback](Class-FlowGraphPlayback) and [FlowGraphPlayer](Class-FlowGraphPlayer) from [Flow Graph Playback](Flow-Graph-Playback) run them. Conditions, events, variables, save and restore, and translation are covered. The engine has no dialogue UI; your game builds one from signals.

*Flow graph series:* [Flow Graphs](Flow-Graphs) > [Flow Graph Editor](Flow-Graph-Editor) > [Flow Graph Playback](Flow-Graph-Playback) > **Dialogue Graphs** > [Flow Graph Formats](Flow-Graph-Formats) > [Flow Graph Debugger](Flow-Graph-Debugger)

To follow along, open the folder `dialogue-graphs/` of the [test project](https://github.com/TruelyMostWanted/godot-custom-build-project): `resources/shop.tres` is the shop dialogue of this page, and `scenes/example_gd.tscn` (or `example_cs.tscn`) plays the same dialogue, built in code, with the dialogue box from step 9.

<!-- toc -->
**Contents**

1\. [First dialogue in 10 steps](#first-dialogue-in-10-steps)<br>
2\. [Lines](#lines)<br>
3\. [Choices and options](#choices-and-options)<br>
4\. [Events, branches and variables](#events-branches-and-variables)<br>
5\. [Save and restore](#save-and-restore)<br>
6\. [Localization](#localization)<br>
7\. [Full example](#full-example)<br>
8\. [Further](#further)<br>
&emsp;8.1\. [Platforms](#platforms)<br>
&emsp;8.2\. [Not included](#not-included)
<!-- /toc -->

## First dialogue in 10 steps

Goal: a merchant says hello, the player can buy a sword (needs 10 gold), ask for news (once) or leave.

1. **Create a FlowGraph resource** (FileSystem > New Resource > `FlowGraph`), save it as `res://shop.tres`.
2. **Declare a variable** `gold` (`int`, default `5`) in `FlowGraph.variables`. Conditions read it by name.
3. **Add a Start node** ([FlowStartNode](Class-FlowStartNode)).
4. **Add a DialogueLineNode**: `speaker = merchant`, `speaker_name = "Merchant"`, `text = "Welcome, traveler!"`. Connect `Start.out` to `in`.
5. **Add a DialogueChoiceNode** and three options (the **Add Option** button on the node adds one with its own output; set the details in the inspector): `buy` ("Buy a sword", condition `gold >= 10`), `chat` ("Any news?", `once` on), and one without a name ("Bye", no condition: the fallback). Connect `line.out` to `in`.
6. **Add two End nodes** ([FlowEndNode](Class-FlowEndNode)) named `bought` and `bye`.
7. **Connect the outputs**: `buy` to `bought`, `option_2` (the unnamed option) to `bye`. A node can't connect to itself, so connect `chat` to a news line, and the news line back to the choice `in`.
8. **Add a FlowGraphPlayer** to a scene and set its `graph` to `shop.tres`.
9. **Add a Control dialogue box** that connects to `node_waiting`. It shows the line and a Continue button that calls `advance()`, or the available options as buttons that call `choose(index)`.
10. **Test**: run the scene, call `player.play()` (or enable `autostart`). Raise `gold` with `set_variable()` and the Buy option turns on.

Opened in the FlowGraph dock, `shop.tres` reads from left to right: Start, the merchant's line, the choice with one output per option and its **Add Option** button, and the two End nodes; **Any news?** leads to the news line below, which leads back into the choice.

![FlowGraph dock with the shop dialogue: Start, Dialogue Line "Welcome, traveler!", Dialogue Choice with Buy a sword, Any news? and Bye and an Add Option button, the news line "The king is coming.", End nodes bought and bye](images/Dialogue-Graphs/flow-graph-dock-shop.png)

The same graph in code, then the dialogue box:

**GDScript**
```gdscript
func make_shop_graph() -> FlowGraph:
	var graph := FlowGraph.new()
	var gold := FlowVariable.new()
	gold.name = &"gold"
	gold.type = TYPE_INT
	gold.default_value = 5
	graph.variables = [gold]

	var start := graph.add_node(FlowStartNode.new())

	var hello := DialogueLineNode.new()
	hello.speaker = &"merchant"
	hello.speaker_name = "Merchant"
	hello.text = "Welcome, traveler!"
	var hello_id := graph.add_node(hello)

	var buy := DialogueOption.new()
	buy.port = &"buy"
	buy.text = "Buy a sword"
	buy.condition = "gold >= 10"
	var chat := DialogueOption.new()
	chat.port = &"chat"
	chat.text = "Any news?"
	chat.once = true
	var bye := DialogueOption.new()
	bye.text = "Bye"
	var choice := DialogueChoiceNode.new()
	choice.options = [buy, chat, bye]
	var choice_id := graph.add_node(choice)

	var bought := FlowEndNode.new()
	bought.end_name = &"bought"
	var bought_id := graph.add_node(bought)
	var left := FlowEndNode.new()
	left.end_name = &"bye"
	var left_id := graph.add_node(left)
	var news := DialogueLineNode.new()
	news.speaker = &"merchant"
	news.text = "The king is coming."
	var news_id := graph.add_node(news)

	graph.connect_nodes(start, &"out", hello_id, &"in")
	graph.connect_nodes(hello_id, &"out", choice_id, &"in")
	graph.connect_nodes(choice_id, &"buy", bought_id, &"in")
	graph.connect_nodes(choice_id, &"chat", news_id, &"in") # A node can't connect to itself: back through a line.
	graph.connect_nodes(news_id, &"out", choice_id, &"in")
	graph.connect_nodes(choice_id, choice.get_option_port(2), left_id, &"in")
	return graph
```
```gdscript
class_name DialogueBox
extends VBoxContainer

@onready var speaker_label: Label = $Speaker
@onready var text_label: Label = $Text
@onready var choice_box: VBoxContainer = $Choices
@onready var continue_button: Button = $Continue

var player: FlowGraphPlayer

func attach(p_player: FlowGraphPlayer) -> void:
	player = p_player
	player.node_waiting.connect(_on_node_waiting)
	player.finished.connect(func(_end_id: int): hide())
	continue_button.pressed.connect(func(): player.get_playback().advance())

func _on_node_waiting(_node_id: int, node: FlowNode) -> void:
	show()
	for child in choice_box.get_children():
		child.queue_free()
	continue_button.visible = node is DialogueLineNode
	if node is DialogueLineNode:
		speaker_label.text = node.get_translated_speaker_name()
		text_label.text = node.get_translated_text().format(player.get_playback().get_blackboard().get_variables())
	elif node is DialogueChoiceNode:
		var exits := player.get_playback().get_available_exits()
		for i in exits.size():
			if not exits[i].enabled:
				continue # or gray it out: button.disabled = true
			var button := Button.new()
			button.text = exits[i].label
			button.pressed.connect(func(): player.get_playback().choose(i))
			choice_box.add_child(button)
```

**C#**
```csharp
public static FlowGraph MakeShopGraph()
{
    var graph = new FlowGraph
    {
        Variables = [new FlowVariable { Name = "gold", Type = Variant.Type.Int, DefaultValue = 5 }],
    };
    int start = graph.AddNode(new FlowStartNode());
    int hello = graph.AddNode(new DialogueLineNode
    {
        Speaker = "merchant",
        SpeakerName = "Merchant",
        Text = "Welcome, traveler!",
    });
    var choice = new DialogueChoiceNode
    {
        Options =
        [
            new DialogueOption { Port = "buy", Text = "Buy a sword", Condition = "gold >= 10" },
            new DialogueOption { Port = "chat", Text = "Any news?", Once = true },
            new DialogueOption { Text = "Bye" },
        ],
    };
    int choiceId = graph.AddNode(choice);
    int bought = graph.AddNode(new FlowEndNode { EndName = "bought" });
    int left = graph.AddNode(new FlowEndNode { EndName = "bye" });
    int news = graph.AddNode(new DialogueLineNode { Speaker = "merchant", Text = "The king is coming." });

    graph.ConnectNodes(start, "out", hello, "in");
    graph.ConnectNodes(hello, "out", choiceId, "in");
    graph.ConnectNodes(choiceId, "buy", bought, "in");
    graph.ConnectNodes(choiceId, "chat", news, "in"); // A node can't connect to itself: back through a line.
    graph.ConnectNodes(news, "out", choiceId, "in");
    graph.ConnectNodes(choiceId, choice.GetOptionPort(2), left, "in");
    return graph;
}
```
```csharp
public partial class DialogueBox : VBoxContainer
{
    private FlowGraphPlayer _player;
    private Label _speakerLabel, _textLabel;
    private VBoxContainer _choiceBox;
    private Button _continueButton;

    public void Attach(FlowGraphPlayer player)
    {
        _player = player;
        _speakerLabel = GetNode<Label>("Speaker");
        _textLabel = GetNode<Label>("Text");
        _choiceBox = GetNode<VBoxContainer>("Choices");
        _continueButton = GetNode<Button>("Continue");
        _player.NodeWaiting += OnNodeWaiting;
        _player.Finished += endId => Hide();
        _continueButton.Pressed += () => _player.GetPlayback().Advance();
    }

    private void OnNodeWaiting(long nodeId, FlowNode node)
    {
        Show();
        foreach (Node child in _choiceBox.GetChildren())
        {
            child.QueueFree();
        }
        _continueButton.Visible = node is DialogueLineNode;
        if (node is DialogueLineNode line)
        {
            _speakerLabel.Text = line.GetTranslatedSpeakerName();
            _textLabel.Text = TextInsertionServer.Insert(line.GetTranslatedText(), _player.GetPlayback().GetBlackboard().Variables);
        }
        else if (node is DialogueChoiceNode)
        {
            var exits = _player.GetPlayback().GetAvailableExits();
            for (int i = 0; i < exits.Count; i++)
            {
                if (!exits[i].Enabled)
                {
                    continue;
                }
                int index = i;
                var button = new Button { Text = exits[i].Label };
                button.Pressed += () => _player.GetPlayback().Choose(index);
                _choiceBox.AddChild(button);
            }
        }
    }
}
```

**C++ (GDExtension)**
```cpp
Ref<FlowGraph> make_shop_graph() {
	Ref<FlowGraph> graph;
	graph.instantiate();
	Ref<FlowVariable> gold;
	gold.instantiate();
	gold->set_variable_name("gold");
	gold->set_variable_type(Variant::INT);
	gold->set_default_value(5);
	TypedArray<FlowVariable> variables;
	variables.push_back(gold);
	graph->set_variables(variables);

	Ref<FlowStartNode> start;
	start.instantiate();
	int start_id = graph->add_node(start);

	Ref<DialogueLineNode> hello;
	hello.instantiate();
	hello->set_speaker("merchant");
	hello->set_speaker_name("Merchant");
	hello->set_text("Welcome, traveler!");
	int hello_id = graph->add_node(hello);

	Ref<DialogueOption> buy;
	buy.instantiate();
	buy->set_port("buy");
	buy->set_text("Buy a sword");
	buy->set_condition("gold >= 10");
	Ref<DialogueOption> chat;
	chat.instantiate();
	chat->set_port("chat");
	chat->set_text("Any news?");
	chat->set_once(true);
	Ref<DialogueOption> bye;
	bye.instantiate();
	bye->set_text("Bye");
	TypedArray<DialogueOption> options;
	options.push_back(buy);
	options.push_back(chat);
	options.push_back(bye);
	Ref<DialogueChoiceNode> choice;
	choice.instantiate();
	choice->set_options(options);
	int choice_id = graph->add_node(choice);

	Ref<FlowEndNode> bought;
	bought.instantiate();
	bought->set_end_name("bought");
	int bought_id = graph->add_node(bought);
	Ref<FlowEndNode> left;
	left.instantiate();
	left->set_end_name("bye");
	int left_id = graph->add_node(left);
	Ref<DialogueLineNode> news;
	news.instantiate();
	news->set_speaker("merchant");
	news->set_text("The king is coming.");
	int news_id = graph->add_node(news);

	graph->connect_nodes(start_id, "out", hello_id, "in");
	graph->connect_nodes(hello_id, "out", choice_id, "in");
	graph->connect_nodes(choice_id, "buy", bought_id, "in");
	graph->connect_nodes(choice_id, "chat", news_id, "in"); // A node can't connect to itself: back through a line.
	graph->connect_nodes(news_id, "out", choice_id, "in");
	graph->connect_nodes(choice_id, choice->get_option_port(2), left_id, "in");
	return graph;
}

void DialogueBox::attach(FlowGraphPlayer *p_player) {
	player = p_player;
	player->connect("node_waiting", Callable(this, "_on_node_waiting"));
	player->connect("finished", Callable(this, "_on_finished"));
	continue_button->connect("pressed", Callable(player->get_playback().ptr(), "advance"));
}

void DialogueBox::_on_node_waiting(int p_node_id, const Ref<FlowNode> &p_node) {
	show();
	TypedArray<Node> old_buttons = choice_box->get_children();
	for (int i = 0; i < old_buttons.size(); i++) {
		Object::cast_to<Node>(old_buttons[i])->queue_free();
	}
	Ref<DialogueLineNode> line = p_node;
	continue_button->set_visible(line.is_valid());
	if (line.is_valid()) {
		speaker_label->set_text(line->get_translated_speaker_name());
		text_label->set_text(line->get_translated_text().format(player->get_playback()->get_blackboard()->get_variables()));
	} else if (Ref<DialogueChoiceNode>(p_node).is_valid()) {
		TypedArray<FlowExit> exits = player->get_playback()->get_available_exits();
		for (int i = 0; i < exits.size(); i++) {
			Ref<FlowExit> flow_exit = exits[i];
			if (!flow_exit->is_enabled()) {
				continue;
			}
			Button *button = memnew(Button);
			button->set_text(flow_exit->get_label());
			button->connect("pressed", Callable(player->get_playback().ptr(), "choose").bind(i));
			choice_box->add_child(button);
		}
	}
}

void DialogueBox::_on_finished(int p_end_node_id) {
	hide();
}
```

## Lines

A [DialogueLineNode](Class-DialogueLineNode) has the ports `in` and `out` and waits until the UI calls `advance()`.

`speaker` is an id for your game (portrait, color, voice bus) and is not shown; `speaker_name` is the name the player sees, translatable, and `get_translated_speaker_name()` falls back to `speaker` when it is empty. `text` holds the sentence or a translation key. `voice` (an `AudioStream`) and `subtitle` (a `Subtitle` for that recording) are for your UI to play and show; the node itself doesn't play them.

**GDScript**
```gdscript
var line := DialogueLineNode.new()
line.speaker = &"merchant"
line.speaker_name = "Merchant"
line.text = "Welcome, traveler!"
line.voice = preload("res://audio/merchant_hello.ogg")
```

**C#**
```csharp
var line = new DialogueLineNode
{
    Speaker = "merchant",
    SpeakerName = "Merchant",
    Text = "Welcome, traveler!",
    Voice = GD.Load<AudioStream>("res://audio/merchant_hello.ogg"),
};
```

**C++ (GDExtension)**
```cpp
Ref<DialogueLineNode> line;
line.instantiate();
line->set_speaker("merchant");
line->set_speaker_name("Merchant");
line->set_text("Welcome, traveler!");
line->set_voice(ResourceLoader::get_singleton()->load("res://audio/merchant_hello.ogg"));
```

## Choices and options

A [DialogueChoiceNode](Class-DialogueChoiceNode) has `in` and one flow output per [DialogueOption](Class-DialogueOption). It waits; `get_available_exits()` returns one [FlowExit](Class-FlowExit) per option (label = translated text), `choose(index)` takes one, `advance()` takes the first enabled one.

- **Port names.** An option leaves through its `port`, or `option_<index>` if empty. Name the port to keep connections when you reorder options. `choice.get_option_port(i)` returns the name for `connect_nodes()`.
- **Conditions.** `condition` is an [Expression](https://docs.godotengine.org/en/stable/classes/class_expression.html) over blackboard variables by name: `gold >= 10 and not met_king`. Empty is always true; a broken expression is false and prints an error. Variables must be declared in `FlowGraph.variables` (or set before) to be visible.
- **`once`.** A taken option is disabled for the rest of the run. It lives in the node memory of the playback, so [FlowGraphState](Class-FlowGraphState) saves it and `start()` clears it. For "once per savegame across runs" set a variable and test it in the condition.
- **Disabled exits.** An option whose condition is false or whose `once` is used up stays in the list with `enabled = false`. Hide it or gray it out; `choose()` on it returns `ERR_UNAVAILABLE`.
- **Fallback option.** If every option has a condition or `once`, the node shows a configuration warning: the dialogue can get stuck when none is available. Add an option with no condition.

**GDScript**
```gdscript
var buy := DialogueOption.new()
buy.port = &"buy"
buy.text = "Buy a sword"
buy.condition = "gold >= 10"
var bye := DialogueOption.new()
bye.text = "Bye"
var choice := DialogueChoiceNode.new()
choice.options = [buy, bye]
graph.connect_nodes(choice_id, &"buy", bought_id, &"in")
graph.connect_nodes(choice_id, choice.get_option_port(1), left_id, &"in") # "option_1"
```

**C#**
```csharp
var choice = new DialogueChoiceNode
{
    Options =
    [
        new DialogueOption { Port = "buy", Text = "Buy a sword", Condition = "gold >= 10" },
        new DialogueOption { Text = "Bye" },
    ],
};
graph.ConnectNodes(choiceId, "buy", boughtId, "in");
graph.ConnectNodes(choiceId, choice.GetOptionPort(1), leftId, "in"); // "option_1"
```

**C++ (GDExtension)**
```cpp
Ref<DialogueChoiceNode> choice;
choice.instantiate();
choice->set_options(options); // buy (port "buy"), bye (no port)
graph->connect_nodes(choice_id, "buy", bought_id, "in");
graph->connect_nodes(choice_id, choice->get_option_port(1), left_id, "in"); // "option_1"
```

## Events, branches and variables

There are no dialogue-specific event or branch nodes. Reuse the flow nodes:

- [FlowEmitEventNode](Class-FlowEmitEventNode): tells the game something (`event_emitted(name, arguments)`), for example `give_item`, `play_animation`.
- [FlowBranchNode](Class-FlowBranchNode): branches on a data input, with [FlowExpressionNode](Class-FlowExpressionNode) or [FlowGetVariableNode](Class-FlowGetVariableNode) as source.
- [FlowSetVariableNode](Class-FlowSetVariableNode): sets a variable, for example `met_king = true` after a line. Later conditions see it.

## Save and restore

`playback.get_state()` stores the waiting flag, the node memory (including taken `once` options) and the variables. `set_state()` emits `node_waiting` again, so a dialogue box that listens to the signal shows the same line or choice again. You do not need to reconnect anything or ask the playback where it is.

**GDScript**
```gdscript
ResourceSaver.save(player.get_playback().get_state(), "user://dialogue_state.tres")
# later, after loading the scene again:
player.get_playback().set_state(load("user://dialogue_state.tres"))
```

**C#**
```csharp
ResourceSaver.Save(player.GetPlayback().GetState(), "user://dialogue_state.tres");
// later, after loading the scene again:
player.GetPlayback().SetState(GD.Load<FlowGraphState>("user://dialogue_state.tres"));
```

**C++ (GDExtension)**
```cpp
ResourceSaver::get_singleton()->save(player->get_playback()->get_state(), "user://dialogue_state.tres");
// later, after loading the scene again:
player->get_playback()->set_state(ResourceLoader::get_singleton()->load("user://dialogue_state.tres"));
```

## Localization

- **Text.** `text` and option texts are either a sentence in the source language or a translation key (`SHOP_HELLO`) for CSV translations. There are no separate keys per node.
- **Context.** `translation_context` on a line and on a choice node separates texts that are equal in the source language but differ in translation.
- **Read translated.** `line.get_translated_text()` and `line.get_translated_speaker_name()` use `Object.tr()` with the context. Option labels in `get_available_exits()` are already translated.
- **Variables in text.** Write `"You have {gold} gold."`. The engine does not format it; the UI calls `String.format()` with the blackboard variables, as in the dialogue box above. In C#, which has no `String.format()`, use `TextInsertionServer.Insert(text, variables)`.
- **POT generation.** Add the graph files (`.tres`, `.res` or `.mmd`) to Project Settings > Localization > POT Generation. The editor collects `text`, `speaker_name` and option texts, with the context and a comment ("Speaker: merchant"). `.mmd` files need the Mermaid loader of [Flow Graph Formats](Flow-Graph-Formats) to load.
- **Script node types.** A script that extends `DialogueLineNode` (or any `FlowNode`) adds strings with `_get_translatable_strings()`. They are added to the built-in strings; they do not replace them.
- **Any resource.** The POT parser (`ResourceTranslationParserPlugin`, editor only, not exposed to scripts) works for any resource with a `get_translatable_strings()` method, native or script. Each entry is `[msgid, msgctxt, plural, comment]`.

**GDScript**
```gdscript
@tool
class_name MoodLineNode
extends DialogueLineNode

@export var mood := ""

func _get_translatable_strings() -> Array[PackedStringArray]:
	if mood.is_empty():
		return []
	return [PackedStringArray([mood, "", "", "Mood of a line"])]
```

**C#**
```csharp
[Tool]
[GlobalClass]
public partial class MoodLineNode : DialogueLineNode
{
    [Export] public string Mood { get; set; } = "";

    public override Godot.Collections.Array<string[]> _GetTranslatableStrings()
    {
        if (Mood.Length == 0)
        {
            return [];
        }
        return [new[] { Mood, "", "", "Mood of a line" }];
    }
}
```

**C++ (GDExtension)**
```cpp
class MoodLineNode : public DialogueLineNode {
	GDCLASS(MoodLineNode, DialogueLineNode);

	String mood;

protected:
	static void _bind_methods() {
		ClassDB::bind_method(D_METHOD("set_mood", "mood"), &MoodLineNode::set_mood);
		ClassDB::bind_method(D_METHOD("get_mood"), &MoodLineNode::get_mood);
		ADD_PROPERTY(PropertyInfo(Variant::STRING, "mood"), "set_mood", "get_mood");
	}

public:
	void set_mood(const String &p_mood) { mood = p_mood; }
	String get_mood() const { return mood; }

	TypedArray<PackedStringArray> _get_translatable_strings() const override {
		TypedArray<PackedStringArray> strings;
		if (!mood.is_empty()) {
			PackedStringArray entry;
			entry.push_back(mood);
			entry.push_back("");
			entry.push_back("");
			entry.push_back("Mood of a line");
			strings.push_back(entry);
		}
		return strings;
	}
};
```

Reading a translated text at runtime:

**GDScript**
```gdscript
TranslationServer.set_locale("de")
label.text = line.get_translated_text().format(playback.get_blackboard().get_variables())
```

**C#**
```csharp
TranslationServer.SetLocale("de");
label.Text = TextInsertionServer.Insert(line.GetTranslatedText(), playback.GetBlackboard().Variables);
```

**C++ (GDExtension)**
```cpp
TranslationServer::get_singleton()->set_locale("de");
label->set_text(line->get_translated_text().format(playback->get_blackboard()->get_variables()));
```

## Full example

A dialogue box (step 9 above) plus a scene script that plays the graph and shows the Buy option after the player earns gold:

**GDScript**
```gdscript
extends Control

@onready var player: FlowGraphPlayer = $FlowGraphPlayer
@onready var box: DialogueBox = $DialogueBox

func _ready() -> void:
	player.graph = make_shop_graph()
	box.attach(player)
	player.play()                                   # shows the first line
	player.get_playback().set_variable(&"gold", 20) # "Buy a sword" is available now
```

**C#**
```csharp
public partial class Shop : Control
{
    public override void _Ready()
    {
        var player = GetNode<FlowGraphPlayer>("FlowGraphPlayer");
        var box = GetNode<DialogueBox>("DialogueBox");
        player.Graph = DialogueGraphs.MakeShopGraph();
        box.Attach(player);
        player.Play();
        player.GetPlayback().SetVariable("gold", 20);
    }
}
```

**C++ (GDExtension)**
```cpp
void Shop::_ready() {
	player = get_node<FlowGraphPlayer>("FlowGraphPlayer");
	box = get_node<DialogueBox>("DialogueBox");
	player->set_graph(make_shop_graph());
	box->attach(player);
	player->play();
	player->get_playback()->set_variable("gold", 20);
}
```

## Further

### Platforms

Dialogue nodes run on Windows, Linux, macOS, Android, iOS and Web: they are synchronous, use no threads or files, and `voice` and `subtitle` are plain resources. The POT parser is part of the editor and only runs in desktop editors.

### Not included

- No dialogue UI node. Build the box from `node_waiting`, `get_available_exits()`, `advance()` and `choose()`.
- No `DialogueSpeaker` resource. `speaker` is a plain id; the game maps it to portraits, colors or buses.
- No separate translation keys per node. The sentence or your own key in `text` is the key.

- Previous: [Flow Graph Playback](Flow-Graph-Playback) · Next: [Flow Graph Formats](Flow-Graph-Formats)

Issue: #259
