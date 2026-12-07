---
title: "OpenTela: Unifying Decentralized Computing Resources for Heterogeneous LLM Serving (Operational Systems)"
authors:
  - "Xiaozhe Yao"
  - "Youhe Jiang"
  - "Ilia Badanin"
  - "Qinghao Hu"
  - "Robert Matthew Smith"
  - "Binhang Yuan"
  - "Imanol Schlag"
  - "Eiko Yoneki"
  - "Ana Klimovic"
year: 2026
url: "https://www.usenix.org/conference/osdi26/presentation/yao"
clusters:
  - "[[platform]]"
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
OSDI ’26, Operational Systems Paper, стр. 1821–1838. Официальная страница USENIX, аннотация и BibTeX проверены 07.12.2026. Исходный список авторов был неполным.

OpenTela — user-space orchestration overlay, объединяющий фрагментированные HPC-кластеры в межинституциональную LLM-serving платформу. Система предоставляет CRDT gossip service discovery, единый API поверх разных cluster managers/serving engines и heterogeneity-aware scheduler без root и перенастройки кластера. Заявлены более 22 месяцев эксплуатации, 13 млн запросов и 15 млрд токенов на 142 моделях для более чем 1000 исследователей.

## Ключевые механизмы и идеи
* Fault-tolerant service discovery через CRDT-based gossip network.
* Унификация Slurm-подобных менеджеров и различных serving engines в user space.
* Планирование с учётом гетерогенных GPU, кластеров и административных доменов.
* Работа с временными allocations и узлами, недоступными извне кластера.
* Открытая система и анонимизированный production trace для воспроизводимых исследований.

## Критика и применимость к моей платформе
* Сильнейший современный baseline для control plane и scheduler, но предметная область — федерация HPC для interactive serving, а не чистые OppNets.
* CRDT/gossip полезен для слабой координации, однако короткие контакты, DTN-перенос состояния и возврат результата требуют отдельной модели.
* Утверждение о «более стабильной IP-связности» является сравнительной гипотезой платформы, а не выводом аннотации; его следует подтвердить анализом протоколов и экспериментов полного текста.

## Связанные мысли
* [[distributed-inference-pipeline]]
* [[compute-aware-prophet-scheduling]]
* [[2018-moritz-ray]]
