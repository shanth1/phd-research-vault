---
title: "Self-Hosted WebAssembly Runtime for Runtime-Neutral Checkpoint/Restore in Edge-Cloud Continuum"
authors:
  - "Yuki Nakata"
  - "Katsuya Matsubara"
year: 2025
url: "https://doi.org/10.1145/3774898.3778040"
clusters:
  - "[[platform]]"
  - "[[heterogeneous-environments]]"
  - "[[distributed-computing]]"
tags:
  - node/source
  - type/paper
  - status/unread
  - tier/s
  - origin/intl
---

## Суть
Proceedings of the 3rd International Workshop on Middleware for the Computing Continuum, стр. 19–24, 2025. DOI, аннотация и выходные данные проверены 07.12.2026.

Работа решает несовместимость внутренних представлений состояния у разных WASM-runtime и режимов JIT/AOT. Предлагается self-hosted runtime, сам скомпилированный в WASM: checkpoint/restore прикладного состояния происходит внутри этого унифицированного слоя, что позволяет выполнять live migration между окружениями. Также исследуются оптимизации, снижающие overhead двойного исполнения runtime.

## Ключевые механизмы и идеи
* Self-hosted WASM runtime как общий слой представления execution state.
* Runtime-neutral checkpoint/restore для миграции в edge-cloud continuum.
* Устранение различий между runtime-specific JIT/AOT state.
* Минимизация переносимого состояния и оптимизация вложенного исполнения.

## Критика и применимость к моей платформе
* Прямое попадание в архитектуру миграции: можно сравнить self-hosted подход с адаптерами форматов разных runtime и с периодическим перезапуском.
* Перенос между edge/cloud ещё не доказывает эффективность в коротких OppNet-контактах: отдельно нужно измерить размер снапшота, время C/R и сетевую стоимость.
* Даже унифицированное внутреннее состояние не решает перенос внешних дескрипторов, сенсоров, сетевых соединений и проприетарных host APIs — manifest должен ограничивать допустимые capabilities.

## Связанные мысли
* [[wasm-runtime-checkpointing]]
* [[compute-aware-prophet-scheduling]]
* [[2024-fujii-stateful-wasm-migration]]
