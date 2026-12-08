---
title: AnchorList
date: 2026-05-31
summary: A list data structure implemented in C++, Java, and Python, with amortized O(1) operations at both ends and O(log n) indexed operations.
tags:
  - Data Structures
  - Algorithm Design
share: false
profile: false
reading_time: false
---

I designed and implemented AnchorList, a list data structure built on an order-statistic tree backed by parity-seeking 2–3 red–black trees. The project includes implementations in C++, Java, and Python.

AnchorList supports amortized `O(1)` push and pop at both ends and `O(log n)` indexed access, insertion, and deletion.

[Source code on GitHub](https://github.com/mmrahneshin/AnchorList) · [Research manuscript](/projects/#research-manuscripts)
