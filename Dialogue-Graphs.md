# Dialogue graphs

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#259](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/259) [!317](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/317)

Write dialogue as a [FlowGraph](Class-FlowGraph): [DialogueLineNode](Class-DialogueLineNode) says a line, [DialogueChoiceNode](Class-DialogueChoiceNode) offers [DialogueOption](Class-DialogueOption)s. [FlowGraphPlayback](Class-FlowGraphPlayback) and [FlowGraphPlayer](Class-FlowGraphPlayer) from [Flow Graph Playback](Flow-Graph-Playback) run them. Conditions, events, variables, save and restore, and translation are covered. The engine has no dialogue UI; your game builds one from signals.

*Flow graph series:* [Flow Graphs](Flow-Graphs) > [Flow Graph Editor](Flow-Graph-Editor) > [Flow Graph Playback](Flow-Graph-Playback) > **Dialogue Graphs** > [Flow Graph Formats](Flow-Graph-Formats) > [Flow Graph Debugger](Flow-Graph-Debugger)

To follow along, open the folder `dialogue-graphs/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing): `resources/shop.tres` is the shop dialogue of this page, and `scenes/example_gd.tscn` (or `example_cs.tscn`) plays the same dialogue, built in code, with the dialogue box from step 9.

<!-- toc -->
**Contents**

1\. [First dialogue in 10 steps](#first-dialogue-in-10-steps)<br>
2\. [Lines](#lines)<br>
&emsp;2.1\. [Voice](#voice)<br>
&emsp;2.2\. [Subtitle file per line](#subtitle-file-per-line)<br>
&emsp;2.3\. [Auto-advance](#auto-advance)<br>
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
4. **Add a DialogueLineNode**: `speaker = merchant` (a [DialogueSpeaker](Class-DialogueSpeaker) id, see [Dialogue Speakers](Dialogue-Speakers)), `text = "Welcome, traveler!"`. Connect `Start.out` to `in`.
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
		text_label.text = node.get_translated_text(player.get_playback().get_blackboard())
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
            _textLabel.Text = line.GetTranslatedText(_player.GetPlayback().GetBlackboard());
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
		text_label->set_text(line->get_translated_text(player->get_playback()->get_blackboard()));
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

A [DialogueLineNode](Class-DialogueLineNode) has the ports `in` and `out` and waits until the UI calls `advance()` (or continues by itself, see [Auto-advance](#auto-advance)).

`speaker` is the id of a [DialogueSpeaker](Class-DialogueSpeaker) (name, portrait, color and text-to-speech voice, see [Dialogue Speakers](Dialogue-Speakers)); `get_translated_speaker_name()` returns the speaker's name, or the id for an unknown speaker. `text` holds the sentence or a translation key. `voice_path` is a recorded `AudioStream` and `portrait_path` a `Texture2D` for this line; both are paths and load only when the line is shown.

**GDScript**
```gdscript
var line := DialogueLineNode.new()
line.speaker = &"merchant"
line.text = "Welcome, traveler!"
line.voice_path = "res://audio/merchant_hello.ogg"
line.portrait_path = "res://portraits/merchant_smile.png"
```

**C#**
```csharp
var line = new DialogueLineNode
{
    Speaker = "merchant",
    Text = "Welcome, traveler!",
    VoicePath = "res://audio/merchant_hello.ogg",
    PortraitPath = "res://portraits/merchant_smile.png",
};
```

**C++ (GDExtension)**
```cpp
Ref<DialogueLineNode> line;
line.instantiate();
line->set_speaker("merchant");
line->set_text("Welcome, traveler!");
line->set_voice_path("res://audio/merchant_hello.ogg");
line->set_portrait_path("res://portraits/merchant_smile.png");
```

### Voice

`get_voice_source()` tells how a line is voiced, in this order: `VOICE_SOURCE_STREAM` if `voice_path` is set, `VOICE_SOURCE_TTS` if the speaker has a `tts_persona`, otherwise `VOICE_SOURCE_NONE` (text only). A recorded voice always wins. Without a speech engine (for example a browser without voices) a TTS line stays text only.

Set `FlowGraphPlayer.voice_player` to an `AudioStreamPlayer`, `AudioStreamPlayer2D` or `AudioStreamPlayer3D` and the player voices every waiting line before `node_waiting` is emitted: the stream of `load_voice()` on that player, or text to speech with the speaker's persona. The voice stops when the line is left; `is_voicing()` is `true` meanwhile. Text to speech needs no `voice_player`; without it, recorded voices are left to your game. To show a TTS line in a [SubtitleLabel](Class-SubtitleLabel), `to_subtitle(duration)` returns a [Subtitle](Class-Subtitle) with one dialog segment whose text is the raw key when `auto_translate` is on (the label translates it when shown); a negative `duration` (the default) is the voice length. With `CALLBACK_MODE_PROCESS_MANUAL`, call `FlowGraphPlayer.process(delta)` so an `ADVANCE_MODE_AFTER_VOICE` line waits for its voice.

**GDScript**
```gdscript
player.voice_player = ^"VoicePlayer" # an AudioStreamPlayer in the scene
print(line.get_voice_source() == DialogueLineNode.VOICE_SOURCE_STREAM) # true: voice_path is set
var stream := line.load_voice()
subtitle_label.subtitle = line.to_subtitle(3.0)
```

**C#**
```csharp
player.VoicePlayer = "VoicePlayer"; // an AudioStreamPlayer in the scene
GD.Print(line.GetVoiceSource() == DialogueLineNode.VoiceSource.Stream); // true: VoicePath is set
AudioStream stream = line.LoadVoice();
subtitleLabel.Subtitle = line.ToSubtitle(3.0);
```

**C++ (GDExtension)**
```cpp
player->set_voice_player(NodePath("VoicePlayer")); // an AudioStreamPlayer in the scene
bool is_stream = line->get_voice_source() == DialogueLineNode::VOICE_SOURCE_STREAM; // true: voice_path is set
Ref<AudioStream> stream = line->load_voice();
subtitle_label->set_subtitle(line->to_subtitle(3.0));
```

### Subtitle file per line

A line can run from a text-only subtitle file with several speakers, with no audio. Set `subtitle_path` (`.srt` or `.vtt`, loaded when the line is shown). Without a recorded voice, `FlowGraphPlayer` plays the file on its own clock and shows it on `FlowGraphPlayer.subtitle_player` (a `SubtitlePlayer` without `sync_node`). Each segment is spoken with the `tts_persona` of its `SubtitleSegment.speaker`; the times of the file decide, and when speaking takes longer, the next segment waits for `utterance_ended`. The line ends after the last segment, then `advance_delay` applies. Without a speech engine the segments stay text only. `load_subtitle()` returns the subtitle in this order: the voice's subtitle, then `subtitle_path`, then `to_subtitle()`.

**GDScript**
```gdscript
line.subtitle_path = "res://dialogue/shop_intro.srt"
player.subtitle_player = ^"SubtitlePlayer"
var subtitle := line.load_subtitle()
```

**C#**
```csharp
line.SubtitlePath = "res://dialogue/shop_intro.srt";
player.SubtitlePlayer = "SubtitlePlayer";
Subtitle subtitle = line.LoadSubtitle();
```

**C++ (GDExtension)**
```cpp
line->set_subtitle_path("res://dialogue/shop_intro.srt");
player->set_subtitle_player(NodePath("SubtitlePlayer"));
Ref<Subtitle> subtitle = line->load_subtitle();
```

### Auto-advance

`advance_mode` is `ADVANCE_MODE_INPUT` (wait for `advance()`, the default) or `ADVANCE_MODE_AFTER_VOICE`: the line continues `advance_delay` seconds after its voice ends. A line without voice waits only `advance_delay`. The end of the voice is known when `voice_player` voices the line; without it only `advance_delay` counts. A looping voice never ends, so the line waits for `advance()`. `advance()` still continues at once.

**GDScript**
```gdscript
line.advance_mode = DialogueLineNode.ADVANCE_MODE_AFTER_VOICE
line.advance_delay = 0.5
```

**C#**
```csharp
line.AdvanceMode = DialogueLineNode.AdvanceModeEnum.AfterVoice;
line.AdvanceDelay = 0.5f;
```

**C++ (GDExtension)**
```cpp
line->set_advance_mode(DialogueLineNode::ADVANCE_MODE_AFTER_VOICE);
line->set_advance_delay(0.5);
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
- **Read translated.** `line.get_translated_text(blackboard)` translates in the `subtitles` locale channel (Godot `Translation`s of the domain `subtitles` and the text localization catalogs of that channel). `line.get_translated_speaker_name()` returns the speaker's translated name. Option labels in `get_available_exits()` are already translated, in the `interface` channel.
- **Placeholders.** Write `"You have {gold} gold."`. `get_translated_text(blackboard)` fills `{name}` from the blackboard variables first, then from `TextInsertionServer`. Option texts of a `DialogueChoiceNode` get the same placeholders.
- **Plurals.** Set `count_variable` to a blackboard variable (or a `TextInsertionServer` placeholder) and `get_translated_text()` picks the plural form of the catalog entry for its value, for example `"You found {coins} coin."` / `"You found {coins} coins."` with `count_variable = &"coins"`. Empty means no plural.
- **POT generation.** Add the graph files (`.tres`, `.res` or `.mmd`) in Project Settings > Localization > POT Generation (**Add...** or **Quick Add...**), then press **Generate**. The editor collects `text` and option texts, with the context and a comment for translators: `Speaker: merchant`, `Voice: <voice_path>` (a `res://` path, also for a `uid://`) and `Plural by: <count_variable>` when set; a plural line gets its text as plural id (`msgid_plural`). PO files made from the POT go to `internationalization/locale/translations` (General tab, Advanced Settings; listed under Legacy Translations in the Localization tab): line texts that the `subtitles` channel has no translation for are looked up there, for the `subtitles` locale. `.mmd` files need the Mermaid loader of [Flow Graph Formats](Flow-Graph-Formats) to load.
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
label.text = line.get_translated_text(playback.get_blackboard())
```

**C#**
```csharp
TranslationServer.SetLocale("de");
label.Text = line.GetTranslatedText(playback.GetBlackboard());
```

**C++ (GDExtension)**
```cpp
TranslationServer::get_singleton()->set_locale("de");
label->set_text(line->get_translated_text(playback->get_blackboard()));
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

Dialogue nodes run on Windows, Linux, macOS, Android, iOS and Web: they are synchronous, use no threads, and voices and portraits are paths loaded when a line is shown (the load is synchronous on every platform, one stream per shown line, released when the voice is over). On Web, audio starts only after the first user input: before it a recorded voice may never finish, so an `ADVANCE_MODE_AFTER_VOICE` line then waits for `advance()`. Text to speech needs a speech engine of the platform (Windows, macOS, iOS, Android, Web `speechSynthesis`, Linux speech-dispatcher); without one a line stays text only. The POT parser is part of the editor and only runs in desktop editors.

### Not included

- No dialogue UI node. Build the box from `node_waiting`, `get_available_exits()`, `advance()` and `choose()`.
- No separate translation keys per node. The sentence or your own key in `text` is the key.

- Previous: [Flow Graph Playback](Flow-Graph-Playback) · Next: [Flow Graph Formats](Flow-Graph-Formats)

Issue: #259
