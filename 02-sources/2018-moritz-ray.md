---
title: "Ray: A Distributed Framework for Emerging AI Applications"
authors:
  - "Philipp Moritz"
  - "Robert Nishihara"
  - "Stephanie Wang"
  - "Alexey Tumanov"
  - "Richard Liaw"
  - "Eric Liang"
  - "Melih Elibol"
  - "Zongheng Yang"
  - "William Paul"
  - "Michael I. Jordan"
  - "Ion Stoica"
year: 2018
url: "https://www.usenix.org/conference/osdi18/presentation/moritz"
clusters:
  - "[[platform]]"
  - "[[distributed-computing]]"
tags:
  - node/source
  - type/paper
  - status/unread
  - tier/a
  - origin/intl
---

## Суть
OSDI ’18, стр. 561–577. Официальная страница USENIX, авторы, аннотация и BibTeX проверены 07.12.2026.

Ray объединяет task-parallel и actor-based вычисления в одном динамическом execution engine. Архитектура использует distributed scheduler и распределённое отказоустойчивое хранилище управляющего состояния; эксперименты показывают масштабирование свыше 1,8 млн задач в секунду и высокую производительность для reinforcement learning.

## Ключевые механизмы и идеи
* Единый API для удалённых задач и stateful actors.
* Динамическое построение и исполнение графа вычислений.
* Распределённое планирование с учётом локальности и ресурсов.
* Глобальное управляющее состояние и object store с механизмами отказоустойчивости.

## Критика и применимость к моей платформе
* Полезный современный baseline для сравнения моделей задач, акторов, ownership и восстановления после отказов.
* Формулировка «Ray падает при churn» не подтверждена аннотацией и слишком категорична: корректнее исследовать границы fault tolerance при длительных разрывах, потере владельцев объектов и отсутствии стабильной IP-связности.
* Архитектура ориентирована на кластеры с интерактивной координацией, поэтому для OppNets потребуется другой control plane с отложенной синхронизацией и DTN-транспортом.

## Связанные мысли
* [[distributed-inference-pipeline]]
* [[compute-aware-prophet-scheduling]]
