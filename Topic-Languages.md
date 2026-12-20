# Languages

![Languages: Show your game in the language of the player](images/Home/header-languages.png)

Show your game in the language of the player. Choose a guide below.

<!-- toc -->
**Contents**

1\. [Languages](#languages)<br>
<!-- /toc -->

## Languages

<table>
<tr>
<td width="38%"><a href="Localization"><img src="images/Text-Localization/insp-catalog-manifest.png" alt="Localization" width="100%"></a></td>
<td><b><a href="Localization">Localization</a></b><br>Localization in this engine is split into data and servers: catalogs hold the texts and files per locale, <code>TextLocalizationServer</code> picks the text for the player's language, and <code>TextInsertionServer</code> fills in values like the player's name.</td>
</tr>
<tr>
<td width="38%"><a href="Localization-Catalogs"><img src="images/Localization-Catalogs/text-ui-csv.png" alt="Localization Catalogs" width="100%"></a></td>
<td><b><a href="Localization-Catalogs">Localization Catalogs</a></b><br>A catalog is the table behind your translations: one row per key, one column per locale.</td>
</tr>
<tr>
<td width="38%"><a href="Localization-Editor"><img src="images/Localization-Editor/csv-table-catalog.png" alt="Editing Catalogs" width="100%"></a></td>
<td><b><a href="Localization-Editor">Editing Catalogs</a></b><br>A localization catalog is a table, and you edit it like one. Open a <code>TextLocalizationCatalog</code> or <code>ResourceLocalizationCatalog</code> and the Tables dock shows one row per key and one column per locale; the Inspector tells you what is still missing.</td>
</tr>
<tr>
<td width="38%"><a href="Text-Localization"><img src="images/Text-Localization/insp-catalog-manifest.png" alt="Text Localization" width="100%"></a></td>
<td><b><a href="Text-Localization">Text Localization</a></b><br>Text localization: texts of the current locale with fallback, contexts, plurals and placeholders; mod and DLC catalogs by priority; <code>tr()</code> keeps working.</td>
</tr>
<tr>
<td width="38%"><a href="Locale-Channels"><img src="images/Locale-Channels/ps-locale.png" alt="Locale Channels" width="100%"></a></td>
<td><b><a href="Locale-Channels">Locale Channels</a></b><br>A game can speak more than one language at a time: German menus, Japanese voices and French subtitles.</td>
</tr>
<tr>
<td width="38%"><a href="Localized-Text"><img src="images/Localized-Text/ps-localization.png" alt="Localized Text" width="100%"></a></td>
<td><b><a href="Localized-Text">Localized Text</a></b><br>A label that says "Hello Ada!" in English and "Hallo Ada!" in German, or "3 enemies left" with the right plural, needs a translation, a value and a refresh whenever either changes.</td>
</tr>
<tr>
<td width="38%"><a href="Text-Insertion"><img src="images/Text-Insertion/ps-text-insertion.png" alt="Text Insertion" width="100%"></a></td>
<td><b><a href="Text-Insertion">Text Insertion</a></b><br>Texts in a game contain values that change: the player's name, the gold in the inventory, a translated item name.</td>
</tr>
</table>

[Home](Home) · Previous topic: [Settings and Input](Topic-Settings-And-Input) · Next topic: [2D and Physics](Topic-2D-And-Physics)
