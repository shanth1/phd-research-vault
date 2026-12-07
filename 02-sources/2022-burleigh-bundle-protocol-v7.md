---
title: "RFC 9171: Bundle Protocol Version 7"
authors:
  - "Scott Burleigh"
  - "Kevin Fall"
  - "Edward J. Birrane III"
year: 2022
url: "https://datatracker.ietf.org/doc/html/rfc9171"
clusters:
  - "[[opportunistic-networks]]"
  - "[[platform]]"
tags:
  - node/source
  - type/spec
  - status/unread
  - tier/a
  - origin/intl
---

## Суть
IETF RFC 9171, Standards Track, Proposed Standard, январь 2022. Текст, авторы и статус проверены по официальному Datatracker 07.12.2026.

Документ стандартизирует BPv7, развитие экспериментального RFC 5050. Bundle Protocol образует store-carry-forward overlay для сетей с разрывами, большими задержками и ошибками, поддерживая запланированные, прогнозируемые и оппортунистические контакты. BPv7 не обратно совместим с реализациями RFC 5050.

## Ключевые механизмы и идеи
* Bundles из primary block и canonical blocks, включая обязательный payload block, с CBOR-кодированием.
* Bundle Protocol Agent, convergence-layer adapters и endpoint IDs (`dtn`, `ipn`).
* Фрагментация и сборка application data units, expiration, status reports и forwarding.
* Перенос данных через физическую мобильность и поздняя привязка endpoint IDs к адресам нижележащих сетей.
* Безопасность вынесена в отдельную спецификацию Bundle Protocol Security (RFC 9172).

## Критика и применимость к моей платформе
* RFC прямо не задаёт алгоритм маршрутизации, заполнение forwarding information base, защиту и управление узлами — их нужно проектировать отдельно.
* Для вычислительной платформы потребуется application layer поверх BP: описание задачи, runtime, чекпоинт, результат и подтверждение исполнения.
* BP сам не гарантирует сквозную доставку; надёжность нужно обеспечивать расширениями и механизмами приложения.

## Связанные мысли
* [[wasm-runtime-checkpointing]]
* [[compute-aware-prophet-scheduling]]
