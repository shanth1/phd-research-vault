---
title: "Satellite Intelligence: Distributed Training, Collaborative Inference, and LLM Adaptation in LEO Constellation"
authors:
  - "Zheng Lin"
  - "Zhanwei Wang"
  - "Yuxin Zhang"
  - "Yafei Wang"
  - "Ons Aouedi"
  - "Zihan Fang"
  - "Jinfeng Xu"
  - "Jing Yang"
  - "Vu Nguyen Ha"
  - "Yuanwei Liu"
  - "Mohamed-Slim Alouini"
  - "Symeon Chatzinotas"
year: 2026
url: "https://arxiv.org/abs/2610.35282"
clusters:
  - "[[opportunistic-networks]]"
  - "[[distributed-computing]]"
tags:
  - node/source
  - type/paper
  - status/unread
  - tier/a
  - origin/intl
---

## Суть
arXiv:2610.35282, отправлено 26.10.2026, 38 страниц. Официальная страница arXiv, полный список авторов и аннотация проверены 07.12.2026. В точном названии используется единственное число `Constellation`.

Обзор объединяет distributed training, collaborative inference и on-orbit LLM adaptation/serving для LEO. Отправная точка — конфликт потребностей AI в вычислениях, памяти и стабильной связи с динамической топологией, эпизодическими линками и SWaP-ограничениями спутников. Рассматриваются federated/split learning, single-/multi-satellite и satellite-ground inference, а также resource-aware serving.

## Ключевые механизмы и идеи
* Federated и split learning для satellite-ground co-training.
* Collaborative inference на одном спутнике, в группе спутников и между спутником и Землёй.
* On-orbit adaptation и serving LLM при вычислительных и энергетических ограничениях.
* Constraint-aware design для динамической топологии, intermittent links и onboard processing.

## Критика и применимость к моей платформе
* Сильный источник для практической значимости и систематизации LEO workload, но это survey/roadmap, а не новый DTN-алгоритм.
* Для платформы полезны модели contact windows, размещение stage на борту и возврат результатов через последующие контакты.
* Не вся LEO-связь оппортунистична: часть окон предсказуема по орбитам, поэтому нужно сочетать scheduled contacts с opportunistic forwarding.

## Связанные мысли
* [[distributed-inference-pipeline]]
* [[compute-aware-prophet-scheduling]]
