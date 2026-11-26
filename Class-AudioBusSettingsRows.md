# AudioBusSettingsRows

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

The settings file of [AudioBusSettingsServer](Class-AudioBusSettingsServer): one row per bus.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [buses](#buses)
<!-- /toc -->

## Description

The storage form of an [AudioBusListSettings](Class-AudioBusListSettings): what [AudioBusSettingsServer](Class-AudioBusSettingsServer) writes to its settings file and reads back from it. It holds nothing but the list, so the file can also be a CSV file with one line per bus.

Games do not need this class: use [AudioBusSettingsServer](Class-AudioBusSettingsServer) and [AudioBusListSettings](Class-AudioBusListSettings).

## Tutorials

None.

## Properties

| Type | Name | Default |
|---|---|---|
| `AudioBusSettingsRow[]` | [buses](#buses) | `[]` |

## Property Descriptions

### buses
`AudioBusSettingsRow[]` **buses** = `[]`
- `void set_buses(value: AudioBusSettingsRow[])`
- `AudioBusSettingsRow[] get_buses()`

The rows, one per bus, identified by [`AudioBusSettingsRow.bus_name`](Class-AudioBusSettingsRow#bus_name).
