---
title: "A Survey on Mobile Edge Computing: The Communication Perspective"
authors:
  - "Yuyi Mao"
  - "Changsheng You"
  - "Jun Zhang"
  - "Kaibin Huang"
  - "Khaled B. Letaief"
year: 2017
url: "https://doi.org/10.1109/COMST.2017.2745201"
clusters:
  - "[[distributed-computing]]"
  - "[[heterogeneous-environments]]"
tags:
  - node/source
  - type/paper
  - status/unread
  - tier/s
  - origin/intl
---

## Суть
IEEE Communications Surveys & Tutorials 19(4), стр. 2322–2358. Метаданные и аннотация проверены по DOI/OpenAlex 07.12.2026.

Обзор посвящён mobile edge computing и совместному управлению радио- и вычислительными ресурсами. Центральная тема — снижение задержки и энергопотребления за счёт переноса вычислений на границу сети. Рассматриваются computation offloading, архитектуры MEC, кэширование, мобильность, зелёные вычисления и приватность.

## Ключевые механизмы и идеи
* Binary offloading (задача целиком) и partial offloading (разделение вычислительной нагрузки).
* Совместная оптимизация радиоканала, передачи данных и распределения вычислительных ресурсов.
* Модели задержки и энергопотребления локального и удалённого исполнения.
* Cache-enabled MEC, mobility management и resource allocation.

## Критика и применимость к моей платформе
* Математические модели полезны для второй главы, но базовые постановки обычно предполагают управляемую edge-инфраструктуру и доступный канал, а не случайные короткие контакты.
* В OppNet-модель нужно добавить распределение длительности контакта, вероятность повторной встречи и доставку результата после исполнения.
* Нельзя механически переносить формулы: единицы CPU cycles, битов, мощности и времени контакта должны быть согласованы с выбранной DAG/WASM-моделью.

## Связанные мысли
* [[compute-aware-prophet-scheduling]]
* [[distributed-inference-pipeline]]
