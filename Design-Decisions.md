# Design decisions

Concept issues end with a decision. This page lists them with the follow-up work. The full reasoning is in the last comment of each issue.

| Concept | Decision | Follow-ups |
|---|---|---|
| [#4](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/4) Libraries for XML, YAML and TOML | JSON, INI (Variant syntax plus a plain mode) and CSV in core without new libraries; an own small `XMLWriter` next to `XMLParser`; TOML later as module `modules/toml` (tomlc17 for reading, own writer); no YAML for now. The JSON resource loader only takes files with a type marker and leaves all other `.json` files to the existing `JSON` loader. | [#5](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/5), [#36](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/36) |
| [#6](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/6) Faster loader lookups, simpler format registration | Copy-on-write snapshot of the loader list (done in [#2](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2)); an index by extension inside that snapshot, same order and "first match wins"; script loaders are always asked; no type or saver index for now; later a one-call registration API as a thin wrapper over real format classes. | [#34](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/34), [#35](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/35) |
