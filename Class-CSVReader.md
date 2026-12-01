# CSVReader

**Inherits:** [RecordReader](Class-RecordReader) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Reads a large CSV file row by row.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method descriptions](#method-descriptions)<br>
&emsp;3.1\. [get_header](#get_header)<br>
&emsp;3.2\. [open](#open)<br>
&emsp;3.3\. [open_buffer](#open_buffer)<br>
&emsp;3.4\. [read_row](#read_row)<br>
&emsp;3.5\. [read_rows](#read_rows)
<!-- /toc -->

## Description

[CSVReader](Class-CSVReader) reads a CSV file ([RFC 4180](https://www.rfc-editor.org/rfc/rfc4180), UTF-8) from a file buffer, one row at a time. Memory use is one row and a 64 KiB buffer, not the size of the file, so it suits files that are too large for [CSV](Class-CSV), which holds every cell in memory. The syntax is the same as in [CSV](Class-CSV): quoted cells may contain the delimiter, double quotes (`""`) and line breaks, blank lines are skipped and a byte order mark is ignored. The delimiter and the header row come from [SerializerOptions](Class-SerializerOptions) ([`SerializerOptions.csv_delimiter`](Class-SerializerOptions#csv_delimiter), [`SerializerOptions.csv_headers`](Class-SerializerOptions#csv_headers)); the delimiter must be an ASCII character. A record is a row; there is no type guessing.

The reader follows the rules of the CSV codec of [`DataTable.load()`](Class-DataTable#load): an empty cell that is not quoted is **absent** (the key is missing from the record), `""` is an empty text. Empty header names become `column_N` and repeated ones `name_2`, `name_3` (the reader prints a warning). A row with more cells than the header adds columns to the record (`column_N`) instead of being an error. In a file of one column, a blank line is a record without a cell.

Rows are read in order with [`read_row()`](#read_row) (the cells as a [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html); empty cells are empty strings), [`read_rows()`](#read_rows) or, from [RecordReader](Class-RecordReader), [`RecordReader.read_record()`](Class-RecordReader#read_record) (a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) keyed by the header). [`RecordReader.seek_record()`](Class-RecordReader#seek_record) jumps to a row number, for example to show one page of a table; see [RecordReader](Class-RecordReader) for seeking, counting, errors and closing. A quoted cell that is not closed is an error and stops the reader. [`RecordReader.is_eof()`](Class-RecordReader#is_eof) is `true` right after the last row has been read.

**GDScript**
```gdscript
var reader = CSVReader.open("user://big.csv")
print(reader.get_header()) # ["name", "level"]
while not reader.is_eof():
	var record = reader.read_record()
	print(record["name"])

# One page of 50 rows, starting at row 100000.
reader.seek_record(100000)
var page = reader.read_rows(50)
```

**C#**
```csharp
var reader = CsvReader.Open("user://big.csv");
GD.Print(reader.GetHeader()); // ["name", "level"]
while (!reader.IsEof())
{
    var record = reader.ReadRecord();
    GD.Print(record["name"]);
}

// One page of 50 rows, starting at row 100000.
reader.SeekRecord(100000);
var page = reader.ReadRows(50);
```

**Note:** A [CSVReader](Class-CSVReader) should be used by one thread at a time.

**Note:** The row methods are named after records since the reader is a [RecordReader](Class-RecordReader): [`RecordReader.seek_record()`](Class-RecordReader#seek_record), [`RecordReader.count_records()`](Class-RecordReader#count_records), [`RecordReader.skip_records()`](Class-RecordReader#skip_records) and [`RecordReader.get_record_index()`](Class-RecordReader#get_record_index) replace `seek_row()`, `count_rows()`, `skip_rows()` and `get_row_index()`.

See the guide [Record readers and writers](Record-Readers-And-Writers).

## Methods

| Return | Method |
|---|---|
| PackedStringArray | [get_header](#get_header)() const |
| static CSVReader | [open](#open)(String path, SerializerOptions options = null) |
| static CSVReader | [open_buffer](#open_buffer)(PackedByteArray bytes, SerializerOptions options = null) |
| PackedStringArray | [read_row](#read_row)() |
| Array | [read_rows](#read_rows)(int count) |

## Method descriptions

### get_header

`PackedStringArray get_header() const`

Returns the column names of the header row (empty and repeated names already made unique), or an empty array if [`SerializerOptions.csv_headers`](Class-SerializerOptions#csv_headers) is off or the file is empty.

### open

`static CSVReader open(String path, SerializerOptions options = null)`

Opens the file at `path` and reads the header row (with [`SerializerOptions.csv_headers`](Class-SerializerOptions#csv_headers)). `options` `null` uses the defaults. Returns `null` and prints an error if the file cannot be opened, the header row is invalid (a quoted cell that is not closed) or the delimiter is not an ASCII character.

### open_buffer

`static CSVReader open_buffer(PackedByteArray bytes, SerializerOptions options = null)`

Like [`open()`](#open), for a document that is already in memory. The bytes are kept until the reader is closed.

### read_row

`PackedStringArray read_row()`

Reads the next row as the text of its cells. Returns an empty array at the end of the file or on an error.

### read_rows

`Array read_rows(int count)`

Reads up to `count` rows as an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html). The rows are all in memory at once: read large files in pages with a bounded `count`. Fewer are returned at the end of the file or on an error.
