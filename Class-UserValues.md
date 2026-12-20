# UserValues

> [!IMPORTANT]
> **CREATED IN:** [0.3.1](Whats-New-0.3.1)<br>
> **LAST UPDATED IN:** [0.3.1](Whats-New-0.3.1)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#759](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/759) [!776](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/776)

Inherits: Resource

A copy of the small values a game keeps between runs. See [User Values](User-Values) for the guide.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Example](#example)<br>
4\. [Guides](#guides)
<!-- /toc -->

## Description

- Holds the values of [UserValuesServer](Class-UserValuesServer) as one dictionary: key to value.
- `UserValuesServer.get_values()` returns a copy as this resource, for example to show or compare all values.
- Changing it does not change the stored values. Use `UserValuesServer.set_value()` for that.

## Properties

| Version | Type | Name | Default | Description |
|---|---|---|---|---|
| 0.3.1 | `Dictionary[String, Variant]` | `values` | `{}` | The values by key. Every `Variant` type without objects. |

## Example

**GDScript**
```gdscript
var user_values: UserValues = UserValuesServer.get_values()
for key in user_values.values:
	print(key, " = ", user_values.values[key])
```

**C#**
```csharp
UserValues userValues = UserValuesServer.GetValues();
foreach (var (key, value) in userValues.Values)
{
	GD.Print(key, " = ", value);
}
```

**C++ (GDExtension)**
```cpp
Ref<UserValues> user_values = UserValuesServer::get_singleton()->get_values();
Dictionary values = user_values->get_values();
for (const Variant &key : values.keys()) {
	UtilityFunctions::print(key, " = ", values[key]);
}
```

## Guides
- [User values](User-Values)
