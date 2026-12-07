---
title: "The ONE Simulator for DTN Protocol Evaluation"
authors:
  - "Ari Keränen"
  - "Jörg Ott"
  - "Teemu Kärkkäinen"
year: 2009
url: "https://doi.org/10.4108/ICST.SIMUTOOLS2009.5674"
clusters:
  - "[[opportunistic-networks]]"
  - "[[platform]]"
tags:
  - node/source
  - type/paper
  - status/unread
  - tier/s
  - origin/intl
---

## Суть
SIMUTools ’09. Метаданные и аннотация проверены по DOI/OpenAlex 07.12.2026.

Статья представляет Opportunistic Network Environment (ONE) — симулятор для оценки DTN-протоколов в сценариях, где результат сильно зависит от мобильности и характеристик узлов. Поддерживаются синтетические модели движения, реальные traces, реализация протоколов маршрутизации и приложений, визуализация и post-processing. Эмуляционный режим позволяет подключать симулятор к реальному DTN testbed.

## Ключевые механизмы и идеи
* Событийная модель контактов, передачи сообщений и мобильности узлов.
* Сценарии на основе synthetic movement models и реальных траекторий.
* Расширяемые routing/application modules и набор известных DTN-протоколов.
* Интерактивная визуализация, отчёты и режим взаимодействия с внешним testbed.

## Критика и применимость к моей платформе
* Симулятор моделирует сообщения и маршрутизацию, но не предоставляет готовую модель CPU, исполнения WASM и checkpoint/restore — их потребуется добавить.
* Для вычислительных экспериментов нужно связать контактные события с состоянием задачи, объёмом ввода/снапшота, скоростью CPU и энергией.
* Это основной кандидат для воспроизводимых сравнений с Epidemic, Spray and Wait и PRoPHET; код доступен в [[2015-keranen-one-simulator-repo]].

## Связанные мысли
* [[compute-aware-prophet-scheduling]]
* [[wasm-runtime-checkpointing]]
