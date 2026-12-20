# ClockSet

> [!IMPORTANT]
> **CREATED IN:** [0.3.2](Whats-New-0.3.2)<br>
> **LAST UPDATED IN:** [0.3.2](Whats-New-0.3.2)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#790](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/790) [!803](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/803) [!799](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/799)

**Inherits:** Resource

The clocks of a game in one file, added at startup.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property descriptions](#property-descriptions)<br>
&emsp;3.1\. [`clocks`](#clocks)<br>
4\. [Method descriptions](#method-descriptions)
<!-- /toc -->

## Description

A `ClockSet` resource lists the `Clock`s of a game. Set it in `time/clocks`: `TimeServer` adds every clock with `add_clock` when the game starts, before the autoloads run, so the clocks exist in every scene without code. `add_clock` keeps working for clocks added from code.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.2 | Clock[] | `clocks` | `[]` |

## Property descriptions

### `clocks`

Clock[] = `[]`

The clocks to add.

## Method descriptions
