---
title: "Communication-Efficient Hybrid Language Model via Uncertainty-Aware Opportunistic and Compressed Transmission"
authors:
  - "Sung-Nam Oh"
  - "Jinhyuk Kim"
  - "Jihong Park"
  - "Seung-Woo Ko"
  - "Jinho D. Choi"
  - "Tony Q. S. Quek"
  - "Seong-Lyun Kim"
year: 2026
url: "https://doi.org/10.1109/TCOMM.2026.3700463"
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
IEEE Transactions on Communications 74, стр. 10658–10675, 2026. DOI и аннотация проверены 07.12.2026. В исходной заметке неверно указаны первый автор и сокращённый состав: фактически Sung-Nam Oh и ещё шесть соавторов.

CU-HLM объединяет локальную small language model, генерирующую draft tokens, и удалённую LLM, которая проверяет и исправляет их. Для снижения трафика SLM передаёт усечённое распределение словаря только при высокой неопределённости; авторы теоретически выводят пороги неопределённости и стратегии truncation. В симуляциях заявлено до 206× token throughput при сохранении 97,4% accuracy.

## Ключевые механизмы и идеи
* Hybrid speculative decoding: локальный draft и удалённая проверка.
* Uncertainty-aware opportunistic transmission вместо отправки распределения для каждого токена.
* Vocabulary truncation и теоретический выбор порогов передачи.
* Связь неопределённости SLM с вероятностью отклонения токена LLM.

## Критика и применимость к моей платформе
* Полезная математическая модель компромисса качество/трафик для LLM-over-OppNet, но требует адаптации к распределениям длительности контакта и потерям.
* Слово opportunistic здесь означает выборочную передачу по неопределённости, а не маршрутизацию в opportunistic networks — это важно не смешивать.
* Для платформы можно сравнить semantic compression с передачей полного результата, checkpoint и raw tensors.

## Связанные мысли
* [[distributed-inference-pipeline]]
* [[compute-aware-prophet-scheduling]]
