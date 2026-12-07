---
title: "WASI 0.3 (Preview 3)"
authors:
  - "WASI Subgroup"
year:
url: "https://github.com/WebAssembly/WASI"
clusters:
  - "[[platform]]"
  - "[[heterogeneous-environments]]"
tags:
  - node/source
  - type/spec
  - status/unread
  - tier/a
  - origin/intl
---

## Суть
Официальный репозиторий WebAssembly System Interface и документ `docs/Proposals.md` проверены 07.12.2026. WASI 0.3 обозначен как **current preview**, а не полностью стандартизированный Phase 5 выпуск.

WASI 0.3 развивает WASI 0.2 и Component Model: прежние явные streams/polling заменяются нативной композируемой async-функциональностью Component Model через типы `future` и `stream`. Интерфейсы описываются с помощью WIT; отдельные API включаются в 0.3 после Phase 3, критериев portability и голосования WASI Subgroup.

## Ключевые механизмы и идеи
* Component Model и WIT packages для typed imports/exports, interfaces и worlds.
* Нативные `future` и `stream` для async I/O и композиции компонентов.
* Версии `0.3.x` в WIT packages и процесс включения отдельных proposals.
* Полиглот-компоненты через генерацию bindings, а не через единый универсальный ABI всех host API.

## Критика и применимость к моей платформе
* Preview 3 нельзя описывать как уже стабилизированный единый стандарт 2025–2026 годов: зрелость и поддержка каждого API и runtime нужно фиксировать отдельно.
* Async streams полезны для передачи тензоров и результатов по частям, но семантика отмены, resume и checkpoint внешних I/O должна быть спроектирована явно.
* Component Model не входит как раздел в Wasm 3.0 Core; это связанные, но самостоятельные линии спецификаций.

## Связанные мысли
* [[wasm-runtime-checkpointing]]
* [[distributed-inference-pipeline]]
* [[2025-webassembly-3-spec]]
