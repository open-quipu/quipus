# Open Quipu Research Database

Open Quipu defines a two-table research standard for citing, comparing, and reconstructing quipu records. This edition contains **600 curated inventory entries and 52,706 documented cords** from Open Khipu Repository (OKR) 2.1.0. It includes the recorded cord levels, including subsidiaries and upper cords. Inventory entries with no assignable cords are retained.

## Download

| File | Contents |
| --- | --- |
| [`quipus.sqlite`](https://github.com/open-quipu/quipus/raw/refs/heads/main/quipus.sqlite) | Canonical SQLite database, with the `quipu` and `cord` tables. |
| [`cords.csv`](https://github.com/open-quipu/quipus/raw/refs/heads/main/cords.csv) | All `cord` rows, in UTF-8 with a BOM. Empty cells represent SQL `NULL`. |
| [`SHA256SUMS`](./SHA256SUMS) | Checksums for the published files. |

## First query

Open the database with `sqlite3 quipus.sqlite` or a SQLite viewer. This query lists level-one cords for the OKR record `KH0002`:

```sql
SELECT c.recorded_order, c.total_value, c.color_pattern
FROM quipu AS q
JOIN json_each(q.okr_ids) AS kh
JOIN cord AS c
  ON c.quipu_id = q.quipu_id
 AND c.record_index = CAST(kh.key AS INTEGER) + 1
WHERE kh.value = 'KH0002' AND c.okr_level = 1
ORDER BY c.recorded_order, c.cord_id;
```

## Research schema

The [SQL schema](https://github.com/open-quipu/quipus-processing/blob/main/schema.sql) defines field types, keys, and constraints.

### `quipu` · one row per inventory entry

| Field | Meaning |
| --- | --- |
| `quipu_id` | Open Quipu inventory identifier; primary key. |
| `alias`, `museum`, `provenance` | Recorded alternate name, holding institution, and provenance. |
| `okr_ids` | Ordered JSON array of public OKR record identifiers. One QU entry can refer to more than one KH record. |
| `image_url` | Reference image URL, when available. |

### `cord` · one row per documented cord

| Field | Meaning |
| --- | --- |
| `cord_id` | Primary key; namespaced cord identifier from the source files. |
| `quipu_id`, `record_index` | Inventory entry and one-based index into its `okr_ids` array. |
| `recorded_order` | Source ordinal. For subsidiaries, compare ordinals among cords with the same parent. |
| `okr_level`, `parent_cord_id` | Source cord level and the ID of the related parent cord when resolved. |
| `total_value`, `value_status` | Derived sum of accepted knot contributions. Status: `available`, `no_knots`, `omitted_knots`, or `invalid_contribution`. An absent sum is not zero. |
| `color_pattern`, `color_status` | Recorded color expressions. Status: `complete`, `partial`, or `absent`. `\|` separates distinct expressions. |
| `okr_classification` | Cord classification recorded in the OKR, when available. |
| `okr_group_id`, `group_spacing_cm` | Source `CLUSTER_ID` and the referenced group's `SPACING`, in centimeters. Spacing is a group attribute repeated on its cords; read it once per group. A recorded zero remains zero. |

## Provenance and citation

The measurements come from [Open Khipu Repository 2.1.0](https://doi.org/10.5281/zenodo.18025748) and its contributors. This edition uses the curatorial selection developed by Alejo Rojas for Ecosistema del Quipu. Image links point to [Khipu Field Guide](https://www.khipufieldguide.com/); the images are not distributed here.

When citing this database, include the [Open Quipu repository](https://github.com/open-quipu/quipus), the Git commit used, and the upstream OKR DOI. The code and inputs needed to regenerate this edition are in [`open-quipu/quipus-processing`](https://github.com/open-quipu/quipus-processing).

Licensed under [MIT](./LICENSE). The [original OKR license notice](./LICENSE-OKR.txt) is retained.
