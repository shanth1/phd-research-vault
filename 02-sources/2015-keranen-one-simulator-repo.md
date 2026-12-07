---
title: "The ONE Simulator"
authors:
  - "Ari Keränen"
year: 2015
url: "https://github.com/akeranen/the-one"
clusters:
  - "[[opportunistic-networks]]"
  - "[[platform]]"
tags:
  - node/source
  - type/repo
  - status/unread
  - tier/s
  - origin/intl
---

## Суть
Java-репозиторий The Opportunistic Network Environment simulator на GitHub, создан 14.08.2015. README, исходники routing, данные, лицензия и GitHub API проверены 07.12.2026; последний `pushed_at` на момент проверки — 09.12.2024.

В базовой поставке есть симуляция DTN-сообщений, batch/GUI-режимы, отчёты, модели движения и карты Хельсинки, включая дороги, пешеходные пути, POI и маршруты общественного транспорта. Реализованы First Contact, Epidemic, Spray and Wait, Direct Delivery, PRoPHET и MaxProp, а также варианты PRoPHET и другие модули.

## Ключевые механизмы и идеи
* Конфигурация сценариев через key-value файлы и индексирование серий запусков.
* Random Waypoint, map-based, shortest-path, route-based и external movement.
* Сообщения с размером, TTL и буферами; разные группы узлов и сетевые интерфейсы.
* Расширяемые классы `routing`, `movement` и `report` для собственных модулей.
* GPLv3 для кода; у карт Хельсинки отдельное ограничение — использовать только с The ONE.

## Критика и применимость к моей платформе
* Для четвёртой главы можно добавить compute-aware router и модели CPU/энергии, но нужно отделить сетевые события от вычислительного состояния.
* Java 6+ и старая кодовая база требуют проверки сборки в современном JDK и воспроизводимого закрепления версии репозитория.
* Карты нельзя автоматически распространять под GPLv3 вместе с кодом без учёта их отдельной лицензии.

## Связанные мысли
* [[compute-aware-prophet-scheduling]]
* [[distributed-inference-pipeline]]
