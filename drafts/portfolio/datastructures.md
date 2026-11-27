---
title: "DataStructures: Tested Collections and Algorithms"
date: 2018-06-30
extra:
  date_display: "2018"
  tags: ["C#", "Algorithms", "Libraries"]
  repo_url: "https://github.com/DarkKilauea/DataStructures"
---

DataStructures collects the collections and sort algorithms I rebuilt from scratch, each with its own test suite. Every component ships with tests rather than living as a throwaway exercise.

- Provides a binary search tree, a heap, and a linked list.
- Implements merge sort, quick sort, and LSD radix sort behind one `ISortAlgorithm` interface, so a caller can swap strategies per data set.
- Covers each collection and sort with a dedicated test class.
