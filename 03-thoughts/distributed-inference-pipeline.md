---
clusters:
  - "[[platform]]"
  - "[[distributed-computing]]"
  - "[[heterogeneous-environments]]"
  - "[[opportunistic-networks]]"
tags:
  - node/thought
---

## Описание идеи / концепта
Использовать распределённый инференс нейросетей и pipeline-обработку видео как современный экспериментальный сценарий платформы наряду с классическими DAG/MapReduce-задачами.

Предлагаемый сценарий: модель или видеопайплайн разбивается на stage'ы, каждый stage упаковывается как переносимая WASM-задача с явными входами/выходами и размещается на доступных смартфонах, ноутбуках, одноплатниках или БПЛА. При изменении топологии scheduler переносит stage через checkpoint/restore или безопасно перезапускает его. DTN-маршрутизация используется не только для доставки входного кадра/тензора, но и для возврата результата после исчезновения прямого контакта.

Эксперимент должен сравнивать:

* локальное исполнение и статическое pipeline partitioning;
* динамическое разбиение с учётом памяти, CPU/GPU/NPU и сетевых окон;
* перезапуск против migration с сохранением состояния;
* tensor/pipeline partitioning против offloading целых независимых запросов;
* LLM reasoning и более лёгкий video analytics как два разных профиля нагрузки.

Метрики: end-to-end latency, time-to-first-token, throughput, доля завершённых запросов до TTL, энергия на результат, трафик, объём checkpoint, деградация качества и число миграций. Не стоит обещать динамическую нарезку произвольных слоёв заранее: гранулярность ограничена поддержкой runtime, форматом тензоров и совместимостью ускорителей.

## Контекст и связи с источниками
* [[2024-exo-labs-exo]] — industrial reference для discovery и topology-aware model partitioning, но не для DTN.
* [[2026-kuchida-llmoffload]] — современный cooperative on-device LLM workload.
* [[2026-yao-opentela]] — heterogeneity-aware orchestration фрагментированных HPC-ресурсов.
* [[2026-lin-satellite-intelligence]] — LEO-сценарий с ограниченными окнами связи и onboard processing.
* [[2018-moritz-ray]] — сравнение с dynamic tasks/actors в стабильном кластере.
* [[wasm-runtime-checkpointing]] — механизм переноса состояния stage.
* [[compute-aware-prophet-scheduling]] — выбор размещения и миграции по полному циклу запроса.
