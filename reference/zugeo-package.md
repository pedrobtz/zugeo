# zugeo: GeoArrow Geometry Columns, Exact or an Error

Makes GeoArrow geometry columns first-class 'R' vectors. Points, lines
and polygons stay in 'Apache Arrow' memory with their coordinate
reference system and edge type, move between the native, well-known
binary and well-known text encodings exactly or raise an error, and get
bounding boxes, spatial sorting and packed spatial indexes computed over
the coordinate buffers. With the 'qio' package it reads, writes and
validates GeoParquet. The bundled 'geoarrow-c' library
<https://github.com/geoarrow/geoarrow-c> needs no system library. It
follows GeoArrow Contributors (2025) "GeoArrow 0.2.0"
<https://geoarrow.org/>.

## See also

Useful links:

- <https://github.com/pedrobtz/zugeo>

- <https://pedrobtz.github.io/zugeo/>

- Report bugs at <https://github.com/pedrobtz/zugeo/issues>

## Author

**Maintainer**: Pedro Baltazar <pedrobtz@gmail.com> \[copyright holder\]

Authors:

- Pedro Baltazar <pedrobtz@gmail.com> \[copyright holder\]

Other contributors:

- Dewey Dunnington (geoarrow-c, bundled in src/vendor/geoarrow)
  \[copyright holder\]

- The Apache Software Foundation (nanoarrow, bundled in
  src/vendor/nanoarrow) \[copyright holder\]

- Vladimir Agafonkin (flatbush and kdbush, whose index formats and
  Hilbert function are ported in src/) \[copyright holder\]
