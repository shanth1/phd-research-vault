<!-- Скидывай сюда сырые ссылки, куски текста, статьи и свои мысли вперемешку. -->
<!-- Команда для агента: "Read .AGENTS.md and process 00-inbox/" -->

### БЛОК 1. ФУНДАМЕНТ ОППОРТУНИСТИЧЕСКИХ СЕТЕЙ И DTN (ЗАРУБЕЖНАЯ КЛАССИКА)

1. [PAPER] Kevin Fall (2003) - "A Delay-Tolerant Network Architecture for Challenged Internets" (SIGCOMM).
URL: https://doi.org/10.1145/863955.863960
Комментарий для агента: Это вообще отец DTN. Обязательно tier/s, type/paper. Кластер: opportunistic-networks. Ввел концепцию store-carry-forward и Bundle Protocol для сетей с постоянными разрывами связи.

2. [PAPER] Luciana Pelusi, Andrea Passarella, Marco Conti (2006) - "Opportunistic Networking: data forwarding in disconnected mobile ad hoc networks" (IEEE Communications Magazine).
URL: https://doi.org/10.1109/MCOM.2006.248176
Комментарий для агента: Базовый обзор, определивший сам термин Opportunistic Networks (OppNets) в отличие от классических MANET. tier/s, type/paper. Кластер: opportunistic-networks.

3. [PAPER] Amin Vahdat, David Becker (2000) - "Epidemic Routing for Partially-Connected Ad Hoc Networks" (Duke University Technical Report).
Комментарий для агента: Базовый алгоритм маршрутизации (эпидемическая рассылка). Используется во всех симуляциях как верхняя граница по доставке и худшая по оверхеду трафика. tier/s, type/paper. Кластер: opportunistic-networks.

4. [PAPER] Thrasyvoulos Spyropoulos, Konstantinos Psounis, Cauligi S. Raghavendra (2005) - "Spray and Wait: An Efficient Routing Scheme for Intermittently Connected Mobile Networks" (ACM SIGCOMM workshop on Delay-tolerant networking).
URL: https://doi.org/10.1145/1080139.1080143
Комментарий для агента: Классический алгоритм маршрутизации, ограничивающий число копий сообщения (L копий). Золотой стандарт для сравнения в диссертациях. tier/s, type/paper. Кластер: opportunistic-networks.

5. [PAPER] Anders Lindgren, Avri Doria, Olov Schelen (2003) - "Probabilistic Routing in Intermittently Connected Networks" (ACM SIGMOBILE Mobile Computing and Communications Review).
URL: https://doi.org/10.1145/961268.961272
Комментарий для агента: Протокол PRoPHET (использует историю встреч узлов и транзитивность для предсказания вероятности доставки). Для нашей платформы критичен, так как вероятности встреч можно использовать для планирования раздачи вычислительных задач! tier/s, type/paper. Кластер: opportunistic-networks, distributed-computing.

6. [SPEC] RFC 9171 - "Bundle Protocol Version 7" (IETF, 2022, S. Burleigh, K. Fall, E. Birrane).
URL: https://datatracker.ietf.org/doc/html/rfc9171
Комментарий для агента: Актуальный стандарт протокола Bundle Protocol для DTN-сетей. tier/a, type/spec. Кластер: opportunistic-networks, platform.

---
### БЛОК 2. ВЫЧИСЛЕНИЯ В ОППОРТУНИСТИЧЕСКИХ И ГЕТЕРОГЕННЫХ СРЕДАХ (ПРЯМЫЕ КОНКУРЕНТЫ И БАЗА)

7. [PAPER]Marco Conti, Mohan Kumar (2010) - "Opportunities in Opportunistic Computing" (IEEE Computer, Vol. 43, Issue 1).
URL: https://doi.org/10.1109/MC.2010.19
Комментарий для агента: Фундаментальная статья, которая переводит понятие из "оппортунистической связи" в "оппортунистические вычисления" (использование вычислительных ресурсов случайно встречающихся устройств). Мастхэв для введения и 1 главы! tier/s, type/paper. Кластеры: opportunistic-networks, distributed-computing, platform.

8. [PAPER] Cong Shi, Vasileios Lakafosis, Mostafa H. Ammar, Ellen W. Zegura (2012) - "Serendipity: enabling remote computing among intermittently connected mobile devices" (ACM MobiHoc '12).
URL: https://doi.org/10.1145/2248371.2248394
Комментарий для агента: ПРЯМОЙ АНАЛОГ/КОНКРУЕНТ для разбора в 1-й главе! Система Serendipity распределяет DAG-задачи (направленный ациклический граф) между мобильными узлами в оппортунистической сети. Критика для моей платформы: они слабо учитывают жесткую гетерогенность архитектур (например, микроконтроллер + смартфон + ноутбук) и не используют легковесную изоляцию уровня WebAssembly. tier/s, type/paper. Кластеры: platform, distributed-computing, opportunistic-networks.

9. [PAPER] Niroshinie Fernando, Seng W. Loke, Wenny Rahayu (2013) - "Mobile cloud computing: A survey" (Future Generation Computer Systems, Elsevier).
URL: https://doi.org/10.1016/j.future.2012.05.023
Комментарий для агента: Огромный классический обзор (тысячи цитирований). Там детально разбирается гетерогенность мобильных устройств, offload вычислений, проблемы батареи и нестабильности соединения. tier/a, type/paper. Кластеры: heterogeneous-environments, distributed-computing.

10. [PAPER] Yuyi Mao, Changsheng You, Jun Zhang, Kaibin Huang, Khaled B. Letaief (2017) - "A Survey on Mobile Edge Computing: The Communication Perspective" (IEEE Communications Surveys & Tutorials).
URL: https://doi.org/10.1109/COMST.2017.2745201
Комментарий для агента: Главный математический обзор по Task Offloading (бинарный оффлоадинг vs частичный оффлоадинг, модели энергопотребления CPU при вычислениях и передаче по радиоканалу). Отсюда брать формулы для 2-й главы! tier/s, type/paper. Кластеры: distributed-computing, heterogeneous-environments.

11. [PAPER] David P. Anderson (2004) - "BOINC: A System for Public-Resource Computing and Storage" (IEEE/ACM International Workshop on Grid Computing).
URL: https://doi.org/10.1109/GRID.2004.14
Комментарий для агента: Классика грид-вычислений и добровольных распределенных вычислений в гетерогенных средах. В диссертации нужно обязательно упомянуть BOINC и объяснить, почему он НЕ работает в чистых оппортунистических сетях (требует центрального сервера-координатора и относительно стабильного интернета, нет peer-to-peer миграции задач при коротких контактах). tier/s, type/paper. Кластеры: platform, distributed-computing, heterogeneous-environments.

12. [PAPER] Philipp Moritz et al. (2018) - "Ray: A Distributed Framework for Emerging AI Applications" (USENIX OSDI '18).
URL: https://www.usenix.org/conference/osdi18/presentation/moritz
Комментарий для агента: Современный стандарт распределенных вычислений (акторы, динамический граф задач, GCS). Нужно разобрать их архитектуру шедулера, но показать, что Ray рассчитан на дата-центры со сверхбыстрой сетью и падает при постоянном churn (отвалах узлов) в оппортунистических сетях. tier/a, type/paper. Кластеры: platform, distributed-computing.

13. [PAPER] Andreas Haas et al. (2017) - "Bringing the Web up to Speed with WebAssembly" (ACM SIGPLAN PLDI '17).
URL: https://doi.org/10.1145/3062341.3062363
Комментарий для агента: Базовая статья по WebAssembly (WASM). Для нашей платформы в гетерогенной среде (разные ОС, архитектуры ARM/x86/RISC-V, мало оперативки, отсутствие Docker на мобилках и IoT) WASM — идеальный кандидат на роль песочницы для выполнения чужого кода в оппортунистической сети. tier/a, type/paper. Кластеры: heterogeneous-environments, platform.

---
### БЛОК 3. СИМУЛЯТОРЫ И РЕПОЗИТОРИИ (ДЛЯ ЭКСПЕРИМЕНТАЛЬНОЙ ЧАСТИ)

14. [PAPER] Ari Keränen, Jörg Ott, Teemu Kärkkäinen (2009) - "The ONE Simulator for DTN Protocol Evaluation" (SIMUTools '09).
URL: https://doi.org/10.4108/ICST.SIMUTOOLS2009.5674
Комментарий для агента: Статья про главный в мире симулятор для оппортунистических сетей и DTN — The ONE (Opportunistic Network Environment). tier/s, type/paper. Кластеры: opportunistic-networks, platform.

15. [REPO] Ari Keränen - "The ONE Simulator" (GitHub Repository).
URL: https://github.com/akeranen/the-one
Комментарий для агента: Сам репозиторий симулятора The ONE на Java. В нем из коробки есть карты Хельсинки, модели мобильности пешеходов/автобусов и реализации Epidemic, Spray-and-Wait, PRoPHET. Его можно расширить своим модулем вычислений для 4-й главы! tier/s, type/repo. Кластеры: opportunistic-networks, platform.

---
### БЛОК 4. РУССКОЯЗЫЧНАЯ ЛИТЕРАТУРА И ОТЕЧЕСТВЕННЫЕ НАУЧНЫЕ ШКОЛЫ (ДЛЯ ГОСТОВ, ОБЗОРА И ВАК)

16. [BOOK] Таненбаум Э., ван Стеен М. (2021) - "Распределенные системы. Принципы и парадигмы" (3-е или 4-е издание).
Комментарий для агента: Фундаментальный учебник, переведенный на русский. Обязательная ссылка в списке литературы по базовым понятиям (консенсус, синхронизация, отказоустойчивость, гетерогенность). tier/a, type/book. Кластеры: distributed-computing, heterogeneous-environments.

17. [BOOK] Кушельман В. И., Назаров А. Н. и др. / либо работы школы ИППИ РАН (Хоров Е. М., Ляхов А. И.) по самоорганизующимся беспроводным сетям (MANET / Mesh / DTN).
Заметка по источнику: Ляхов А. И., Хоров Е. М. - цикл работ ИППИ РАН по моделированию беспроводных эпизодических и самоорганизующихся сетей (публикации в журнале "Информационные процессы" и "Проблемы передачи информации").
Комментарий для агента: Сильнейшая российская школа по математическому моделированию беспроводных сетей (ИППИ РАН). Обязательно изучить их математический аппарат (цепи Маркова, оценка времени доставки и пропускной способности случайных контактов) для 2-й главы. tier/a, type/paper. Кластеры: opportunistic-networks.

18. [PAPER] Косяков М. С. (2014) - "Введение в распределенные вычисления" (СПб: НИУ ИТМО).
Комментарий для агента: Хорошее русскоязычное учебное пособие от ИТМО для правильной русскоязычной терминологии в тексте диссертации (балансировка нагрузки, графы задач, отчуждаемые ресурсы). tier/b, type/book. Кластеры: distributed-computing.

19. [PAPER] Воеводин В. В., Воеводин Вл. В. (2002) - "Параллельные вычисления" (СПб: БХВ-Петербург).
Комментарий для агента: Классика от школы МГУ по графам алгоритмов, информационной структуре программ и параллелизму. Полезно для формального описания модели DAG-задачи на русском языке по требованиям ВАК. tier/a, type/book. Кластеры: distributed-computing.

20. [PAPER] Баскаков С. С., Осадчий А. И. (МГТУ им. Баумана / МФТИ) - работы по маршрутизации в сетях, устойчивых к задержкам и разрывам (DTN - Delay Tolerant Networks), в российских журналах ("Вестник МГТУ им. Н.Э. Баумана", "Труды МФТИ").
Комментарий для агента: Отечественные обзорные и прикладные статьи по DTN и оппортунистической маршрутизации. Нужно для корректного перевода терминов ("сети, устойчивые к задержкам", "эпизодические сети", "оппортунистическая маршрутизация") и цитирования российских авторов для диссовета. tier/b, type/paper. Кластеры: opportunistic-networks.

21. [PAPER] Посыпкин М. А., Синявский Ю. И., Храпов Н. П. (ФИЦ ИУ РАН / ИППИ РАН) - работы по системам добровольных распределенных вычислений (Volunteer Computing) и desktop grid на базе BOINC в России.
Комментарий для агента: Ведущая российская группа по распределенным вычислениям в гетерогенных средах с ненадежными узлами (Desktop Grid). Их работы нужно обязательно процитировать в разделе про гетерогенные вычислительные среды и надежность вычислений. tier/a, type/paper. Кластеры: distributed-computing, heterogeneous-environments, platform.

22. [PAPER] Кучерявый Е. А., Маколкина М. А., Парамонов А. И. (СПбГУТ им. Бонч-Бруевича / РУДН) - исследования по интернету вещей (IoT), летающим сетям (FANET), D2D-коммуникациям и разгрузке трафика/вычислений (offloading) в гетерогенных мобильных сетях (журнал "Электросвязь", "Труды учебных заведений связи").
Комментарий для агента: Важная российская школа по телекоммуникациям и гетерогенным сетям (IoT + мобильные узлы + БПЛА). Много работ в списке ВАК, близких к тематике мобильных оппортунистических сетей. tier/a, type/paper. Кластеры: opportunistic-networks, heterogeneous-environments.

---
### БЛОК 5. МОИ СТАРТОВЫЕ МЫСЛИ И ГИПОТЕЗЫ (ДЛЯ ПАПКИ 03-THOUGHTS)

23. [THOUGHT] Идея: Использование WebAssembly (WASM) как единого рантайма с чекпоинтингом в оппортунистической сети.
Это моя собственная архитектурная мысль (`node/thought`).
Суть: Главная проблема гетерогенных оппортунистических сетей — мы не знаем заранее, какое устройство встретится рядом (смартфон на ARM, ноутбук на x86 или одноплатник на RISC-V), и связь может оборваться в любой момент. Если упаковывать вычислительные задачи в WASM-модули, мы получаем:
1) Полную кроссплатформенность и песочницу безопасности без тяжелого Docker.
2) Возможность сделать легкий дамп линейной памяти WASM (Memory Snapshot / Checkpointing) и переслать недосчитанную задачу другому узлу при разрыве соединения или разряде батареи.
Привязать к кластерам: platform, heterogeneous-environments, distributed-computing.

24. [THOUGHT] Идея: Совмещенная метрика маршрутизации и планирования (Compute-Aware PRoPHET).
Это моя собственная научная гипотеза для 2-й главы (`node/thought`).
Суть: Классические алгоритмы типа PRoPHET оценивают только вероятность доставки пакета от узла А к узлу Б. А классические шедулеры смотрят только на свободные ресурсы CPU/RAM. В моей платформе брокер задач должен принимать решение об оффлоадинге задачи узлу-соседу на основе произведения трех факторов:
1) Ожидаемая длительность текущего контакта (успеем ли передать входные данные).
2) Вычислительная мощность и заряд батареи соседа (успеет ли он посчитать задачу).
3) Вероятность повторной встречи с этим соседом (или через цепочку посредников) по графу PRoPHET, чтобы забрать готовый результат вычислений до истечения дедлайна задачи (TTL).
Привязать к кластерам: opportunistic-networks, distributed-computing, platform.
