# ParquetFileReader class

This class enables you to interact with Parquet files.

## Factory

The `ParquetFileReader$create()` factory method instantiates the object
and takes the following arguments:

- `file` A character file name, raw vector, or Arrow file connection
  object (e.g. `RandomAccessFile`).

- `props` Optional
  [ParquetArrowReaderProperties](https://arrow.apache.org/docs/r/reference/ParquetArrowReaderProperties.md)

- `mmap` Logical: whether to memory-map the file (default `TRUE`)

- `reader_props` Optional
  [ParquetReaderProperties](https://arrow.apache.org/docs/r/reference/ParquetReaderProperties.md)

- `...` Additional arguments, currently ignored

## Methods

- `$ReadTable(column_indices)`: get an
  [`arrow::Table`](https://arrow.apache.org/docs/r/reference/Table-class.md)
  from the file. The optional `column_indices=` argument is a 0-based
  integer vector indicating which columns to retain.

- `$ReadRowGroup(i, column_indices)`: get an
  [`arrow::Table`](https://arrow.apache.org/docs/r/reference/Table-class.md)
  by reading the `i`th row group (0-based). The optional
  `column_indices=` argument is a 0-based integer vector indicating
  which columns to retain.

- `$ReadRowGroups(row_groups, column_indices)`: get an
  [`arrow::Table`](https://arrow.apache.org/docs/r/reference/Table-class.md)
  by reading several row groups (0-based integers). The optional
  `column_indices=` argument is a 0-based integer vector indicating
  which columns to retain.

- `$GetSchema()`: get the
  [`arrow::Schema`](https://arrow.apache.org/docs/r/reference/Schema-class.md)
  of the data in the file

- `$ReadColumn(i)`: read the `i`th field (1-based) of the schema
  returned by `$GetSchema()` as a
  [ChunkedArray](https://arrow.apache.org/docs/r/reference/ChunkedArray-class.md).

## Active bindings

- `$num_rows`: number of rows.

- `$num_columns`: number of columns. See "Nested columns" below if the
  file has any.

- `$num_row_groups`: number of row groups.

## Nested columns

If the file has no nested columns (structs, lists or maps),
`column_indices` are simply the positions of the columns in
`$GetSchema()`.

When the file contains nested fields, Parquet stores them as one column
per innermost child, called a leaf column, and `column_indices` and
`$num_columns` count leaf columns. For example, in a file with fields
`a`, `s` (a struct with children `x` and `y`) and `b`, the leaf columns
are `a` (0), `s.x` (1), `s.y` (2) and `b` (3). Selecting only some of a
nested field's leaves returns that field with only those children.

## Examples

``` r
f <- system.file("v0.7.1.parquet", package = "arrow")
pq <- ParquetFileReader$create(f)
pq$GetSchema()
#> Schema
#> carat: double
#> cut: string
#> color: string
#> clarity: string
#> depth: double
#> table: double
#> price: int64
#> x: double
#> y: double
#> z: double
#> __index_level_0__: int64
#> 
#> See $metadata for additional Schema metadata
if (codec_is_available("snappy")) {
  # This file has compressed data columns
  tab <- pq$ReadTable()
  tab$schema
}
#> Schema
#> carat: double
#> cut: string
#> color: string
#> clarity: string
#> depth: double
#> table: double
#> price: int64
#> x: double
#> y: double
#> z: double
#> __index_level_0__: int64
#> 
#> See $metadata for additional Schema metadata
```
