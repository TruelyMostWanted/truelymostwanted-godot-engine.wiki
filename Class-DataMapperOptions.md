# DataMapperOptions

> [!IMPORTANT]
> **CREATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)

**Inherits:** Resource < RefCounted < Object

How objects become plain values in every data format.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Enumerations](#enumerations)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [color_form](#color_form)<br>
&emsp;5.2\. [enum_form](#enum_form)<br>
&emsp;5.3\. [name_case](#name_case)<br>
&emsp;5.4\. [selection](#selection)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [create_from_project_settings](#create_from_project_settings)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

Every format options object holds one [[Class-DataMapperOptions]] as `mapping`. `DataMapperOptions.new()` has the defaults of the engine, the same in every project. `create_from_project_settings` gives the values of the Project Settings `data_files/mapping/...`; a call without options uses these. Reading accepts every enum, color and name form whatever the settings say.

Guide: [[Data-Mapper]]

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.3 | int | color_form | `0` |
| 0.3.3 | int | enum_form | `0` |
| 0.3.3 | int | name_case | `0` |
| 0.3.3 | PropertySelection | selection | `` |

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.3 | DataMapperOptions | create_from_project_settings() |

## Enumerations

- `EnumStyle.ENUM_FORM_NAME` = 0: The name of the constant: `"RARE"`.
- `EnumStyle.ENUM_FORM_NUMBER` = 1: The number of the constant.
- `ColorStyle.COLOR_FORM_HEX` = 0: A hex code: `"#ff8000"`, with the alpha digits only if the alpha is not 1.
- `ColorStyle.COLOR_FORM_PARTS` = 1: A dictionary with `r`, `g`, `b` and `a`.
- `NameStyle.NAME_CASE_SNAKE` = 0: `unit_price`.
- `NameStyle.NAME_CASE_AS_DECLARED` = 1: The name as the variable is declared.
- `NameStyle.NAME_CASE_CAMEL` = 2: `unitPrice`.
- `NameStyle.NAME_CASE_PASCAL` = 3: `UnitPrice`.

## Property Descriptions

### color_form

How a `Color` is written. See `ColorStyle`.

### enum_form

How an enum variable is written. See `EnumStyle`.

### name_case

The case of variable names. See `NameStyle`.

### selection

The variables that are taken. `null` takes all stored variables.

## Method Descriptions

### create_from_project_settings

`create_from_project_settings()`

Returns options with the values of the Project Settings under `data_files/mapping/`.

## Guides

- No guide yet.
