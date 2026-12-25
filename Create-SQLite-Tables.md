# Create SQLite tables

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#1616](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1616)

The New Table window makes a table for an SQLite database: from one of your classes, by hand in a list, or from a `CREATE TABLE` statement you paste. Related: [SQLite](SQLite), [Class-SQLiteDatabase](Class-SQLiteDatabase).

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [The class of this guide](#the-class-of-this-guide)<br>
3\. [Make a table from a class](#make-a-table-from-a-class)<br>
&emsp;3.1\. [Leave out inherited properties](#leave-out-inherited-properties)<br>
4\. [The six columns](#the-six-columns)<br>
&emsp;4.1\. [Key](#key)<br>
&emsp;4.2\. [References](#references)<br>
5\. [Write or paste SQL](#write-or-paste-sql)<br>
&emsp;5.1\. [When the SQL has an error](#when-the-sql-has-an-error)<br>
&emsp;5.2\. [Rules the list cannot show](#rules-the-list-cannot-show)<br>
6\. [Example: save swords into the table](#example-save-swords-into-the-table)<br>
7\. [Measurements](#measurements)<br>
8\. [Further](#further)
<!-- /toc -->

## Where you see it

- **SQLite Database** dock: pick a database, then press **+** next to **Tables**.
- Inspector menu of a list: **Save In SQLite Database > Create New Table**. It also inserts the entries.
- Both windows have the same list and the same tabs.

![The list in Save In SQLite Database > Create New Table](images/Create-SQLite-Tables/save-in-window.png)

## The class of this guide

Every sword is a row. `Sword` gets `id` and `name` from `BaseItem`.

**GDScript**
```gdscript
# base_item.gd
class_name BaseItem extends Resource
@export var id: int
@export var name: String

# sword.gd
class_name Sword extends BaseItem
enum Kind { BLADE, AXE }
@export var shop_id: int
@export var kind: Kind
@export var sharp: bool
@export var pos: Vector2
```

**C#**
```csharp
// BaseItem.cs
[GlobalClass]
public partial class BaseItem : Resource
{
    [Export] public int Id { get; set; }
    [Export] public string Name { get; set; }
}

// Sword.cs
[GlobalClass]
public partial class Sword : BaseItem
{
    public enum KindType { Blade, Axe }
    [Export] public int ShopId { get; set; }
    [Export] public KindType Kind { get; set; }
    [Export] public bool Sharp { get; set; }
    [Export] public Vector2 Pos { get; set; }
}
```

## Make a table from a class

1. Set **Table name** to `swords`.
2. Set **Columns from** to **Class** and pick `sword.gd` or `Sword.cs`.
3. Remove what you do not need with the trash button left of its name. It refuses a column that a rule of the table or of another column still names, and says which rule.
4. Press **Create Table**.

![The list with the columns of the class Sword](images/Create-SQLite-Tables/list-from-class.png)

- The columns are the ones saving needs. An enum is `TEXT enum`, a `Vector2` named `pos` becomes `pos.x` and `pos.y`.
- If **Data Files > Mapping > Enum Form** is **Number** in the Project Settings, an enum is `INTEGER enum`.
- A property with a list of objects gets its own table. Saving makes that one.

### Leave out inherited properties

Turn off **Include Inherited Properties** to take only the properties of `Sword`. The window names what is left out. Saving a `Sword` adds these columns again, so use this for tables you fill yourself.

![The list without id and name, with a hint below](images/Create-SQLite-Tables/list-own-properties.png)

## The six columns

| Column | Meaning |
|---|---|
| Column Name | The name, for example `price` |
| Data Type | `TEXT`, `INTEGER`, `REAL`, `BLOB` or `NUMERIC`. A type from a class or a pasted statement is kept as written |
| Default Value | Used when a new row gives no value |
| Not Null | The value must not be empty |
| Key | None, Primary Key, Foreign Key, or both |
| References | The table and column a foreign key points to |

### Key

- **Primary Key** names the row. No two rows share it. A column called `id` gets it by itself. With more than one Primary Key, the columns together are the key.
- **Foreign Key** points to a row of another table. Example: `shop_id` of a sword points to `shops.id`.

![The four choices of Key](images/Create-SQLite-Tables/key-choice.png)

### References

Set **Key** to **Foreign Key**, then pick the target. The menu shows only columns a foreign key can point to: primary keys and `UNIQUE` columns, also those of the new table.

![The References menu with shops.id](images/Create-SQLite-Tables/foreign-key-references.png)

If the target table does not exist yet, you get a warning. Create it before you add rows.

## Write or paste SQL

1. Open the tab **Advanced**. It shows the list as SQL.
2. Change the text, or paste a statement, for example from an AI chat.
3. Go back to **Column List** to see the same table there, or press **Create Table** right away.

![A pasted statement in Advanced](images/Create-SQLite-Tables/advanced-valid.png)

- The open tab is the one you edit. In **Advanced**, **Table name** and **Columns from** are locked; the table name comes from the statement.
- Exactly one `CREATE TABLE` is allowed. `CREATE INDEX` and other statements run in the query editor of the dock.
- `CREATE TEMP TABLE` and `CREATE TABLE ... AS SELECT` are refused.
- Checking the text changes no database.

### When the SQL has an error

**Advanced** stays open with your text and the message of SQLite. Fix the marked line, then switch.

![An ENUM column with the message of SQLite](images/Create-SQLite-Tables/advanced-error.png)

SQLite has no enum type. Use `TEXT`. To allow only some names, add a rule. Saving writes enum names in lower case:

```sql
kind TEXT CHECK (kind IN ('blade', 'axe'))
```

### Rules the list cannot show

`UNIQUE`, `CHECK`, `AUTOINCREMENT`, `COLLATE` and `ON DELETE` exist only in **Advanced**. The list marks such a column, and the tooltip names the rule. The rules stay when you change the list, also with a new column name. Comments in the text are lost then.

![A column with a CHECK rule](images/Create-SQLite-Tables/list-extra-rules.png)

Some statements are too special for the list. It is read-only then, and you go on in **Advanced**.

## Example: save swords into the table

The table `swords` was made from the class above. Saving replaces its rows.

**GDScript**
```gdscript
var sword := Sword.new()
sword.id = 1
sword.name = "Dawn"
sword.kind = Sword.Kind.AXE
var swords: Array[Sword] = [sword]

var db := SQLiteDatabase.new()
db.open("user://game.db")
var result := SQLiteSerializer.try_serialize_to_table(db, "swords", swords)
if not result.is_ok():
	push_error(result.get_error_message())
db.close()
```

**C#**
```csharp
var sword = new Sword { Id = 1, Name = "Dawn", Kind = Sword.KindType.Axe };
var swords = new Godot.Collections.Array<Sword> { sword };

var db = new SQLiteDatabase();
db.Open(path: "user://game.db");
var result = SQLiteSerializer.TrySerializeToTable(db: db, table: "swords", value: swords);
if (!result.IsOk())
{
    GD.PushError(result.GetErrorMessage());
}
db.Close();
```

## Measurements

New Table window at editor scale 100 %, Windows.

| What | Expected | Measured |
|---|---|---|
| Size | 740 x 437 to 473 | 740 x 464 |

## Further

- **Limits:** the window makes new tables. Changing a table that exists is [#1617](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1617).
- **Platforms:** the editor on Windows, Linux and macOS. Tables made with it work everywhere SQLite works, see [SQLite](SQLite#further).
- **Files:** a game cannot write to `res://`. Copy the database to `user://` before you save into it.
- Class reference: [SQLiteDatabase](Class-SQLiteDatabase), [SQLiteSerializer](Class-SQLiteSerializer), [SQLiteOptions](Class-SQLiteOptions).

Issue: #1616
