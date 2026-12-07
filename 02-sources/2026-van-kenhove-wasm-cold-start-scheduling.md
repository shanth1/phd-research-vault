---
title: "Reducing Cold-Start Latency on the WebAssembly Edge via Locality and Network-Aware Scheduling"
authors:
  - "Michiel Van Kenhove"
  - "Emiel Sucaet"
  - "José Santos"
  - "Filip De Turck"
  - "Bruno Volckaert"
  - "Merlijn Sebrechts"
year: 2026
url: "https://doi.org/10.1145/3861044.3862582"
clusters:
  - "[[platform]]"
  - "[[distributed-computing]]"
  - "[[heterogeneous-environments]]"
tags:
  - node/source
  - type/paper
  - status/unread
  - tier/a
  - origin/intl
---

## Суть
Proceedings of the 2026 ACM Workshop on WebAssembly, Cloud and Edge: Shaping the Future of Computing, стр. 19–24. DOI, авторы и аннотация проверены 07.12.2026. Это публикация ACM workshop, а не подтверждённый arXiv preprint.

Работа исследует cold start, когда на worker отсутствует нужный WASM artifact, а сетевое расстояние до него дополнительно влияет на E2E latency. Гибридный scheduler учитывает cache-state и network proximity. На Raspberry Pi testbed с эмулированной региональной задержкой он снизил среднюю E2E latency до 40,8% относительно round-robin.

## Ключевые механизмы и идеи
* Artifact locality-aware placement для исключения загрузки модуля перед исполнением.
* Network-aware placement с учётом маршрутной задержки до worker.
* Гибридное планирование по двум сигналам вместо round-robin.
* Различие режимов: locality выгоднее для крупных/повторно используемых artifacts, proximity — для маленьких artifacts и доминирующей сетевой задержки.

## Критика и применимость к моей платформе
* Прямое обоснование учёта кэша модулей в Compute-Aware scheduler: передавать код не всегда нужно.
* Эксперимент в edge-сети с эмулированной задержкой не доказывает эффективность при разрывах; в OppNet нужно добавить вероятность доставки и окна контакта.
* Для миграции снапшотов artifact locality может конфликтовать с CPU/энергией и близостью к получателю результата, поэтому требуется многокритериальная целевая функция.

## Связанные мысли
* [[compute-aware-prophet-scheduling]]
* [[wasm-runtime-checkpointing]]
