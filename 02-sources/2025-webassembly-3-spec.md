---
title: "WebAssembly 3.0 Core Specification"
authors:
  - "WebAssembly Community Group"
  - "WebAssembly Working Group"
year: 2025
url: "https://webassembly.org/news/2025-09-17-wasm-3.0/"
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
WebAssembly 3.0 завершён и опубликован как новый live standard 17.09.2025. Официальный анонс Andreas Rossberg и спецификация проверены 07.12.2026. Это самостоятельная спецификация ядра, а не единый документ «WASM 3.0 & WASI Preview 3».

Версия добавляет memory64, multiple memories, GC, typed references, tail calls, native exception handling, relaxed SIMD, deterministic profile и custom annotation syntax. Поддержка возможностей зависит от конкретного runtime; анонс отмечает поддержку в основных браузерах и продолжающуюся работу в stand-alone engines.

## Ключевые механизмы и идеи
* `memory64`: адресация `i64` вместо только `i32`; теоретический address space до 16 EB при физических и platform limits.
* Multiple memories и низкоуровневый GC с struct/array types и tagged integers.
* Typed/function references, `call_ref`, tail calls и native exceptions.
* Relaxed SIMD вместе с deterministic profile для воспроизводимого поведения.
* JS string builtins и custom annotations в text format.

## Критика и применимость к моей платформе
* Для checkpointing полезны deterministic profile и расширенная модель памяти, но снапшот GC heap, references и runtime state остаётся отдельной сложной задачей.
* Memory64 может увеличить адресуемое состояние, однако на слабых узлах ограничения RAM и размера передачи важнее теоретического максимума.
* Нельзя предполагать наличие всех функций 3.0 в выбранных WasmEdge/WAMR/Wasmtime: manifest должен требовать конкретный feature set.

## Связанные мысли
* [[wasm-runtime-checkpointing]]
* [[nd-wasi-preview-3-spec]]
