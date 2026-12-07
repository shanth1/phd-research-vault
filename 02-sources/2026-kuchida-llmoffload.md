---
title: "LLMOffload: Cooperative Offloading for Efficient On-Device LLM Reasoning"
authors:
  - "Reo Kuchida"
  - "Zhigang Yin"
  - "Abdul-Rasheed Olatunji Ottun"
  - "Kevin Post"
  - "Kostiantyn Voskovtsov"
  - "Huber Flores"
year: 2026
url: "https://doi.org/10.3217/sr77-mw63"
clusters:
  - "[[distributed-computing]]"
  - "[[opportunistic-networks]]"
  - "[[heterogeneous-environments]]"
tags:
  - node/source
  - type/paper
  - status/unread
  - tier/s
  - origin/intl
---

## Суть
Материал 23rd ACM EWSN 2026, DOI 10.3217/sr77-mw63. Название, год и полный список из шести авторов подтверждены через DataCite/OpenAlex 07.12.2026.

Работа посвящена кооперативному offloading для эффективного LLM reasoning на устройствах. Это современный workload для исследования распределения тяжёлого инференса между ресурсно-ограниченными узлами. Подтверждённые метаданные не содержат полной аннотации, поэтому детали алгоритма и экспериментальные показатели необходимо извлечь из полного текста перед содержательным цитированием.

## Ключевые механизмы и идеи
* Cooperative offloading вычислительной нагрузки LLM между устройствами.
* On-device reasoning как способ использовать локальные и соседние ресурсы.
* Совместное выполнение ресурсоёмкой задачи в гетерогенном окружении — следует из названия; конкретный partitioning/scheduler подлежит чтению.

## Критика и применимость к моей платформе
* Подходит как свежий baseline для четвёртой главы и как источник требований к workload, но не как уже разобранный алгоритм.
* Для сравнения нужно зафиксировать, поддерживает ли система эпизодические разрывы, миграцию состояния и возврат результата после разрыва — из одного названия это не следует.
* Статус оставлен `unread`: нельзя приписывать работе конкретные формулы, ускорения или архитектуру без полного текста.

## Связанные мысли
* [[distributed-inference-pipeline]]
* [[compute-aware-prophet-scheduling]]
* [[2026-kuchida-distributed-llms-poster]]
