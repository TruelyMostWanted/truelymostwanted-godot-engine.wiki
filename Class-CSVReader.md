# CSVReader

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Reads a large CSV file row by row.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [close](#close)<br>
&emsp;3.2\. [count_rows](#count_rows)<br>
&emsp;3.3\. [get_error](#get_error)<br>
&emsp;3.4\. [get_error_line](#get_error_line)<br>
&emsp;3.5\. [get_error_message](#get_error_message)<br>
&emsp;3.6\. [get_header](#get_header)<br>
&emsp;3.7\. [get_line](#get_line)<br>
&emsp;3.8\. [get_path](#get_path)<br>
&emsp;3.9\. [get_row_index](#get_row_index)<br>
&emsp;3.10\. [is_eof](#is_eof)<br>
&emsp;3.11\. [is_open](#is_open)<br>
&emsp;3.12\. [open](#open)<br>
&emsp;3.13\. [read_record](#read_record)<br>
&emsp;3.14\. [read_row](#read_row)<br>
&emsp;3.15\. [read_rows](#read_rows)<br>
&emsp;3.16\. [seek_row](#seek_row)<br>
&emsp;3.17\. [skip_rows](#skip_rows)
<!-- /toc -->

## Description

`CSVReader` reads a CSV file ([RFC 4180](https://www.rfc-editor.org/rfc/rfc4180), UTF-8) from a file buffer, one row at a time. Memory use is one row and a 64 KiB buffer, not the size of the file, so it suits files that are too large for [CSV](Class-CSV), which holds every cell in memory. The syntax is the same as in `CSV`: quoted cells may contain the delimiter, double quotes (`""`) and line breaks, blank lines are skipped and a byte order mark is ignored. The delimiter and the header row come from [SerializerOptions](Class-SerializerOptions) (`csv_delimiter`, `csv_headers`); the delimiter must be an ASCII character. Rows are `PackedStringArray`s of text, there is no type guessing.

Rows are read in order with `read_row()` or `read_rows()`. `seek_row()` jumps to a row number, for example to show one page of a table: the reader remembers the file position of every 1024th row it has passed, so a jump reads at most 1024 rows after the nearest known position. `count_rows()` reads the whole file once to count the rows.

The file is read through `FileAccess`, so `res://`, `user://` and packed files work on every platform, including the Web export. Nothing is read in a thread.

If a row is invalid (a quoted cell that is not closed, or more cells than the header has columns), the reader stops: `get_error()` returns the error, the read methods return empty results, and `seek_row()` clears the error. Rows before the error are read normally.

See the guide [CSV](CSV#large-files) for examples.

**Note:** A `CSVReader` should be used by one thread at a time.

## Methods

| Return | Method |
|---|---|
| `void` | [close](#close)() |
| `int` | [count_rows](#count_rows)() |
| `Error` | [get_error](#get_error)() const |
| `int` | [get_error_line](#get_error_line)() const |
| `String` | [get_error_message](#get_error_message)() const |
| `PackedStringArray` | [get_header](#get_header)() const |
| `int` | [get_line](#get_line)() const |
| `String` | [get_path](#get_path)() const |
| `int` | [get_row_index](#get_row_index)() const |
| `bool` | [is_eof](#is_eof)() const |
| `bool` | [is_open](#is_open)() const |
| `CSVReader` | [open](#open)(path: `String`, options: `SerializerOptions` = null) static |
| `Dictionary` | [read_record](#read_record)() |
| `PackedStringArray` | [read_row](#read_row)() |
| `Array` | [read_rows](#read_rows)(count: `int`) |
| `Error` | [seek_row](#seek_row)(row: `int`) |
| `Error` | [skip_rows](#skip_rows)(count: `int`) |

## Method Descriptions

### close
`void` **close**()

Closes the file. The reader is at its end afterwards and `seek_row()` fails. The file is also closed when the last reference to the reader goes away.

### count_rows
`int` **count_rows**()

Returns the number of data rows (without the header row). The first call reads on to the end of the file and returns to the current row; later calls return the stored number. Returns `-1` if the file has an invalid row (see `get_error()`) or the reader is closed.

### get_error
`Error` **get_error**() const

Returns `OK`, or the error of the invalid row that stopped the reader (`ERR_PARSE_ERROR`).

### get_error_line
`int` **get_error_line**() const

Returns the 1-based line of the error, or `0` if there is none.

### get_error_message
`String` **get_error_message**() const

Returns the message of the error, for example `Line 7: the quoted cell is not closed.`, or an empty string if there is none.

### get_header
`PackedStringArray` **get_header**() const

Returns the column names of the header row, or an empty array if `csv_headers` is off or the file is empty.

### get_line
`int` **get_line**() const

Returns the 1-based line of the next row. A quoted cell with line breaks makes it larger than the row number.

### get_path
`String` **get_path**() const

Returns the path the reader was opened with.

### get_row_index
`int` **get_row_index**() const

Returns the index (from `0`, without the header row) of the row that the next `read_row()` returns.

### is_eof
`bool` **is_eof**() const

Returns `true` once a read has found no more rows (or the reader is closed). It stays `false` after the last row has been read, until the next read; test the result of `read_row()` for an empty array.

### is_open
`bool` **is_open**() const

Returns `true` until `close()` is called.

### open
`CSVReader` **open**(path: `String`, options: `SerializerOptions` = null) static

Opens the file at `path` and reads the header row (with `csv_headers`). `options` `null` uses the project settings. Returns `null` and prints an error if the file cannot be opened , the header row is invalid or the delimiter is not an ASCII character.

### read_record
`Dictionary` **read_record**()

Reads the next row as a `Dictionary` keyed by the column names of `get_header()`; cells missing at the end of a short row are empty strings. Returns an empty `Dictionary` at the end of the file or on an error, and prints an error if there is no header.

### read_row
`PackedStringArray` **read_row**()

Reads the next row. Returns an empty array at the end of the file or on an error (a row always has at least one cell).

### read_rows
`Array` **read_rows**(count: `int`)

Reads up to `count` rows as an `Array` of `PackedStringArray`; all are in memory at once, so read large files in pages with a bounded `count`. Fewer are returned at the end of the file or on an error.

### seek_row
`Error` **seek_row**(row: `int`)

Moves to the data row `row` (from `0`; `read_row()` then returns it; a `row` equal to the number of rows is the end of the file and returns `OK`) and clears the error. Returns `ERR_FILE_EOF` if the file has fewer rows (the reader is at the end), `ERR_PARSE_ERROR` if a row before it is invalid, and `ERR_UNCONFIGURED` if the reader is closed. Moving back, or forward within 1024 rows, is cheap once the reader has passed the row; a first jump far ahead reads every row on the way (without building them).

### skip_rows
`Error` **skip_rows**(count: `int`)

Skips `count` rows without building their cells. Returns `OK`, `ERR_FILE_EOF` if the file ends first, or `ERR_PARSE_ERROR`.
