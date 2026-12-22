# Cybersecurity — prerequisite map

This note records the prerequisite constraints used to order the independent program. Always verify the current MIT catalog before treating a course as schedulable.

## Course prerequisite table

| Subject | Official catalog prerequisite | Planning consequence |
|---|---|---|
| 6.100A | None | Introductory programming option |
| 6.100B | 6.100A or instructor permission | Take after 6.100A |
| 6.1000 | None; intended for students with some programming exposure | Alternative introductory route |
| 6.1010 | 6.1000, or (6.100A and (6.100B or 16.C20[J])) | Required before 6.1020 |
| 6.1200[J] | Calculus I | Discrete math and proof foundation |
| 6.1210 | 6.100A and 6.1200[J], or catalog-stated alternative | Required for 6.1600 |
| 6.1220[J] | 6.1200[J] and 6.1210 | Advanced algorithms; one route into 6.5620[J] |
| 6.1020 | 6.1010 | Required for 6.5660 |
| 6.1903 or 6.1904 | See current subject listings | One of these is part of the 6.1910 prerequisite |
| 6.1910 | Physics II, 6.100A, and (6.1903 or 6.1904), or instructor permission | Required before systems subjects |
| 6.1800 | 6.1910 | Required before security subjects |
| 6.1810 | 6.1910 | Alternative systems prerequisite for security subjects |
| 6.5821 | 6.1800 or 6.1810, or instructor permission | Network specialization |
| 6.1600 | 6.1210 and (6.1800 or 6.1810), or instructor permission | Foundations of computer security |
| 6.5660 | 6.1020 and (6.1800 or 6.1810) | Advanced systems security |
| 6.5610 | 6.1200[J] and (6.1800 or 6.1810) | Applied cryptography |
| 6.5620[J] | 6.1220[J], 6.1400[J], or 18.4041[J] | Advanced foundations of cryptography |
| 6.5831 | Check current catalog; graduate/undergraduate subject pair and prerequisites apply | Optional database systems component |

## Dependency sketch

```mermaid
flowchart TD
  A["6.100A + 6.100B"] --> B["6.1010"]
  A --> C["6.1210"]
  D["Calculus I"] --> E["6.1200[J]"]
  E --> C
  E --> F["6.1220[J]"]
  C --> F
  B --> G["6.1020"]
  I["Physics II + 6.1903/6.1904"] --> J["6.1910"]
  A --> J
  J --> K["6.1800"]
  J --> L["6.1810"]
  C --> M["6.1600"]
  K --> M
  L --> M
  G --> N["6.5660"]
  K --> N
  L --> N
  E --> O["6.5610"]
  K --> O
  L --> O
  F --> P["6.5620[J]"]
```

## Catalog verification

Primary source: [MIT Course 6 catalog](https://catalog.mit.edu/subjects/6/). Course prerequisites and offerings can change by academic year. The graduate-level security and cryptography subjects may have limited availability and may not have complete open course materials.
