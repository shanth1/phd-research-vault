---
title: "Stateful VM Migration Among Heterogeneous WebAssembly Runtimes for Efficient Edge-cloud Collaborations"
authors:
  - "Daigo Fujii"
  - "Katsuya Matsubara"
  - "Yuki Nakata"
year: 2024
url: "https://doi.org/10.1145/3642968.3654816"
clusters:
  - "[[heterogeneous-environments]]"
  - "[[distributed-computing]]"
  - "[[platform]]"
tags:
  - node/source
  - type/paper
  - status/unread
  - tier/s
  - origin/intl
---

## Суть
Proceedings of the 7th International Workshop on Edge Systems, Analytics and Networking (EdgeSys), стр. 19–24, 2024. DOI, аннотация и состав авторов проверены 07.12.2026.

Авторы исследуют stateful VM migration между разными WASM-runtime, внутреннее устройство которых не стандартизировано. Прототип реализует миграцию между WasmEdge и WAMR, демонстрируя возможность выбирать подходящий runtime для edge и cloud и переносить workload между ними без потери состояния.

## Ключевые механизмы и идеи
* Stateful migration выполняемой WASM VM, а не просто перенос статического модуля.
* Прототип меж-runtime migration WasmEdge ↔ WAMR.
* Выявление технических препятствий runtime-neutral представления состояния.
* Использование гетерогенности runtime для edge-cloud collaboration.

## Критика и применимость к моей платформе
* Это ближайший baseline для моей checkpoint-модели; важно сравнить совместимость, downtime и объём переносимого состояния.
* Прототип охватывает две конкретные реализации, поэтому нельзя утверждать универсальную миграцию между Wasmtime, WasmEdge, WAMR и всеми JIT/AOT-вариантами.
* Мобильный сценарий требует дополнительных решений для обрыва во время передачи, повторной встречи и отказа принимающего узла.

## Связанные мысли
* [[wasm-runtime-checkpointing]]
* [[2025-nakata-self-hosted-wasm-checkpoint-restore]]
* [[compute-aware-prophet-scheduling]]
