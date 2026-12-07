---
title: "exo: Run Frontier AI Locally"
authors:
  - "Exo Labs"
year: 2024
url: "https://github.com/exo-explore/exo"
clusters:
  - "[[platform]]"
  - "[[heterogeneous-environments]]"
  - "[[distributed-computing]]"
tags:
  - node/source
  - type/repo
  - status/unread
  - tier/s
  - origin/intl
---

## Суть
GitHub-репозиторий создан 24.06.2024; README и API проверены 07.12.2026. На проверку: 48 717 звёзд, Apache-2.0, основной язык Python, активная разработка.

`exo` объединяет устройства в локальный AI cluster и поддерживает automatic device discovery. Актуальный README заявляет topology-aware auto parallel с учётом ресурсов и latency/bandwidth связей, pipeline и tensor parallelism, MLX, несколько совместимых API и RDMA over Thunderbolt. Утверждение об учёте ресурсов подтверждается, но актуальные возможности и поддерживаемые устройства существенно изменились относительно исходной заметки.

## Ключевые механизмы и идеи
* Автоматическое обнаружение узлов в одной локальной сети.
* Topology-aware размещение и sharding модели по ресурсам и сетевой топологии.
* Pipeline и tensor parallelism для моделей, не помещающихся на одно устройство.
* MLX/MLX distributed, RDMA over Thunderbolt, dashboard и placement preview API.

## Критика и применимость к моей платформе
* Полезный индустриальный референс для partitioning и placement preview, но система рассчитана на локальную сеть и совместимые сборки, а не на DTN.
* Актуальный README не подтверждает универсальную поддержку iPhone, Android и Raspberry Pi: основной путь — macOS Apple Silicon и Linux; на Linux в текущем README заявлен CPU, GPU support в разработке.
* Узлы должны иметь совместимые namespace/wire version/build; Mac и Linux в описанной MLX-конфигурации не объединяются. Это ограничение важно для честного сравнения гетерогенности.
* Для моей платформы отличие — WASM sandbox, checkpoint-migration и работа через эпизодические контакты.

## Связанные мысли
* [[distributed-inference-pipeline]]
* [[compute-aware-prophet-scheduling]]
* [[2026-yao-opentela]]
