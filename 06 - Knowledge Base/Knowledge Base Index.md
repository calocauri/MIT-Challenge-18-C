---
type: index
---

# Knowledge Base

Use one note per important concept, theorem, method, or recurring pattern. Link notes to the courses where they are used.

## Mathematics

- [[Limits and Continuity]]
- [[Derivatives]]
- [[Integration]]
- [[Sequences and Series]]
- [[Linear Transformations]]
- [[Eigenvalues and Eigenvectors]]
- [[Vector Spaces]]
- [[Differential Equations]]
- [[Probability Distributions]]
- [[Mathematical Proof Techniques]]
- [[Graph Theory]]
- [[Asymptotic Notation]]

## Computer science

- [[Algorithm Correctness]]
- [[Data Structures]]
- [[Computational Complexity]]
- [[Automata and Formal Languages]]
- [[Turing Machines]]
- [[Software Abstraction]]
- [[Testing and Verification]]
- [[Computer Architecture]]
- [[Machine Learning Fundamentals]]

## Dataview: recently edited knowledge notes

```dataview
TABLE file.mtime AS "Last updated", file.folder AS "Folder"
FROM "06 - Knowledge Base"
WHERE file.name != "Knowledge Base Index"
SORT file.mtime DESC
LIMIT 20
```
