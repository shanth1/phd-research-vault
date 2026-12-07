---
title: "Model and Methods of Traffic Routing in a Communication Network Using UAVs"
authors:
  - "Konstantin A. Kuznetsov"
  - "Alexander I. Paramonov"
  - "Ammar S. A. Muthanna"
  - "Andrey E. Koucheryavy"
year: 2024
url: "https://doi.org/10.31854/1813-324X-2024-10-4-62-72"
clusters:
  - "[[opportunistic-networks]]"
  - "[[heterogeneous-environments]]"
  - "[[distributed-computing]]"
tags:
  - node/source
  - type/paper
  - status/unread
  - tier/s
  - origin/ru
---

## Суть
Proceedings of Telecommunication Universities 10(4), стр. 62–72, 2024. DOI, авторы и выходные данные проверены 07.12.2026. Статья выбрана как конкретная современная работа российской группы по UAV вместо обобщённой небиблиографической подборки 2024–2026.

Работа посвящена модели и методам маршрутизации трафика в сети с использованием БПЛА. Для диссертации она представляет российский телекоммуникационный контекст FANET и может использоваться при описании мобильной инфраструктуры и выбора маршрутов передачи данных.

## Ключевые механизмы и идеи
* Модель communication network с UAV-узлами.
* Методы выбора маршрутов передачи трафика через мобильные беспилотные узлы.
* Оценка сетевых характеристик для сценариев с изменяющейся топологией.

## Критика и применимость к моей платформе
* Подтверждённая тема — маршрутизация, а не распределённая обработка на борту, D2D computation offloading или checkpoint-migration; эти более сильные утверждения исходной заметки статьёй не закрываются.
* Полезна для мотивации FANET и сравнения сетевых моделей, но compute-aware scheduler потребует отдельных источников и собственной модели ресурсов.
* Для обоснования практической значимости можно рассматривать БПЛА как мобильные relay/compute nodes, явно отделяя это расширение от результатов самой статьи.

## Связанные мысли
* [[distributed-inference-pipeline]]
* [[compute-aware-prophet-scheduling]]
