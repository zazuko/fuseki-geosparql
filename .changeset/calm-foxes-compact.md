---
"fuseki-geosparql": minor
---

Upgrade Apache Jena to 6.4.0

Notable changes for this image:

- TDB2 compaction could get stuck until Fuseki was restarted, this is now fixed.
- Holes (`gml:interior`) of a `gml:PolygonPatch` are no longer ignored when
  reading GML geometries. GeoSPARQL results can change for such geometries, as
  points in a hole are no longer considered as being inside the geometry.
- `REPLACE` now handles the replacement string as defined by `fn:replace`. For
  example, a reference to a group that does not exist (`$2` in
  `REPLACE("abc", "b", "$2")`) is replaced by an empty string, instead of
  leading to an error.
- An overall timeout no longer immediately cancels the second operation of a
  SPARQL Update request.
