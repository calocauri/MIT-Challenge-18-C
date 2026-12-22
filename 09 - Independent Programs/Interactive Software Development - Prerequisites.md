# Interactive Software Development — prerequisite map

This note records the prerequisite constraints used to order the independent program. Always verify the current MIT catalog before treating a course as schedulable.

## Course prerequisite table

| Subject | Official catalog prerequisite | Planning consequence |
|---|---|---|
| 6.100A | None | Introductory programming option |
| 6.100B | 6.100A or instructor permission | Take after 6.100A |
| 6.1000 | None; intended for students with some programming exposure | Alternative introductory route |
| 6.1010 | 6.1000, or (6.100A and (6.100B or 16.C20[J])) | Required before 6.1020 |
| 6.1200[J] | Calculus I | Discrete math and proof foundation |
| 6.1210 | 6.100A and 6.1200[J], or catalog-stated alternative | Required before 6.1220[J] and relevant systems/security subjects |
| 6.1220[J] | 6.1200[J] and 6.1210 | Advanced algorithms |
| 6.1020 | 6.1010 | Required before 6.1040, 6.1060, and 6.5660 |
| 6.1040 | 6.1020 and 6.1200[J] | Software design/HCI |
| 6.1903 or 6.1904 | See current subject listings | One of these is part of the 6.1910 prerequisite |
| 6.1910 | Physics II, 6.100A, and (6.1903 or 6.1904), or instructor permission | Required before 6.1800 and 6.1810 |
| 6.1800 | 6.1910 | Systems/network foundation |
| 6.1810 | 6.1910 | Operating-systems foundation |
| 18.06 | Check current Mathematics catalog | Linear algebra required by 6.4400 |
| 6.4400 | 6.1010 and (18.06 or 18.C06[J]) | Graphics specialization |
| 6.1060 | 6.1020, 6.1210, and 6.1910 | Performance specialization |
| 6.5821 | 6.1800 or 6.1810, or instructor permission | Advanced computer networks |
| 6.4500 | No prerequisite; corequisite 6.1010 | Optional web/HCI route |
| 6.4510 | 6.1020, 6.2050, 6.2060, or 6.9010, or instructor permission | Optional; not offered regularly |
| 6.3900 | (6.1000 or 6.1210) and (18.03 or 18.06) | Optional machine-learning route |

## Dependency sketch

```mermaid
flowchart TD
  A["6.100A + 6.100B"] --> B["6.1010"]
  A --> C["6.1210"]
  D["Calculus I"] --> E["6.1200[J]"]
  E --> C
  B --> F["6.1020"]
  F --> G["6.1040"]
  E --> G
  C --> H["6.1220[J]"]
  I["Physics II + 6.1903/6.1904"] --> J["6.1910"]
  A --> J
  J --> K["6.1800"]
  J --> L["6.1810"]
  B --> M["6.4400"]
  N["18.06"] --> M
  F --> O["6.1060"]
  C --> O
  J --> O
  K --> P["6.5821"]
  L --> P
  F --> Q["6.4510 (or other listed prerequisite / permission)"]
```

## Catalog verification

Primary source: [MIT Course 6 catalog](https://catalog.mit.edu/subjects/6/). Subject descriptions and prerequisites can change by academic year. In particular, 6.4510 is listed as not offered regularly, so it should be treated as an enrichment option rather than a dependency in the core path.
