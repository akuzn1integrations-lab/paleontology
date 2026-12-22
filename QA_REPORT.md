# QA 0.9
180 simulated runs, 20 seeds per strategy/horizon; 29,700 days. Headless engine, approximate cleaning (42 individual damage trials, four paid blocks), no browser. Strategies do not optimize equipment or reject orders. Mean cash / days below 60 / recovery grants:

|Strategy|30|100|365|
|---|---|---|---|
|Museum|107/2/0|34/57/0|32/285/0|
|Orders|75/9/9|72/44/44|84/176/176|
|Sales|48/10/10|53/45/45|98/178/178|

Initial regression 9/11; migration and indefinite board blockage identified. Fixed migration and added manual rejection; revised suite 11/11. Run node tests/regression.cjs. Balance not changed. Next: calibrate damage, income decay, expedition costs; compare optimized policies and browser pointer tests. Visual work deferred.

## 0.9.1 — provisional balance
2,000 runs total (5 configurations × 4 policies × 100 seeds × 100 days). Initial three configurations used flawed target sorting and unchecked upgrade payment; final configuration corrects both. Final mean cash / days below expedition reserve / grants: museum 22135/0/0, orders 15144/0/0, sales 636/1/1, mixed 124176/0/0. All 100 seeds per policy avoided recovery grants in first 30 days in simulator. Final parameters: start 600, Dubki 45, cleaning 4/3/2, interest decay 8%, floor 22%, find floor 35%, base risks 9/45, sale prices ×2.5, order multipliers 1.7/2.1. Regression 11/11. Simulator approximate, recovery threshold differs from actual UI, mixed policy excessive wealth; balance not final. Next: cap snowball, validate 365 days, actual browser pointer and save tests. Visuals deferred.

## 0.9.2 — насыщение спроса
Реализовано: веса повторов 100/50/25/10/5% (сортировка по сохранности), спрос по виду −10 п.п. за обычную продажу, +5 п.п. за день, минимум 30%, заказы без изменения цены. 400 симуляций по 100 дней: средний капитал музей 1022, заказы 15061, продажи 100, смешанная 14464; дней недостатка средств 0/0/22/0. Регрессия 12/12. Торговая стратегия ослаблена; параметры предварительные. Далее годовая симуляция и браузерная проверка, затем научное наполнение. Персонал и инфраструктура не планируются. Графика отложена.

## 0.9.3 — годовая проверка
1200 симуляций по 365 дней (3 конфигурации, 4 стратегии, 100 seeds). Оставлено насыщение −10/+5, минимум 30%; вариант −5, минимум 50% отклонён из-за ухудшения музейной стратегии (254 дня недостатка бюджета). Новые заказы: надбавки 35/65%, ранее созданные сохраняют цену. Восстановительный грант учитывает фактическую цену продажи. Итог средний капитал/дни недостатка/группы атласа: музей 1841/9/3, заказы 39378/0/8, продажи 99/94/3, смешанная 104744/0/8. Без грантов первые 30 дней 100/99/8/100 из 100; за год 100/99/0/100. Регрессия 12/12, отдельная проверка сохранения и повторной инициализации движка с имитацией localStorage: бюджет 545, этап surface, состояние участка 2, спрос 70, три заказа восстановлены. Симуляция приближённая, не браузер; торговля слабая, смешанная стратегия накапливает капитал. Экономику далее не усложнять; переход к 0.10 научному наполнению, браузерные и мобильные проверки остаются открытыми. Графика отложена.

## 0.10 — игровые таблицы генерации
13 горизонтов, 51 новый тип (59 с 8 историческими ID). [Таблицы](data/generation-tables.json). Только записи со статусом «найден» из текущего каталога; распределение по горизонтам предварительное при отсутствии послойных данных. Веса, цены, инструменты условны. Старые ID сохранены, новые заказы только на доступные типы, тематические коллекции используют группы. Новые находки сохраняют номер слоя. Проверены 39 сочетаний участок/слой/зона и 51 открытие реконструкции с источником. Не выполнены: полная регрессия, экономическая перебалансировка, браузер, уточнение первичных источников, миграция активных старых полей, специализированные описания и изображения, микрофоссилии. Предположения не генерируются.

## Atlas progression Monte Carlo
2,000 seeded runs, 1,000 per tool level, maximum rank and gear, unlimited funds, one horizon per one-day expedition, adaptive selection. Approximate damage (42/10 hits, no central penalty), not browser or exact pointer simulation. Level 1: first discovery P95 270, reconstruction P50 2147, P90 4910, 902/1000 completed by 5000; P95 censored. Level 3: first P95 214, full P50 221, P90 254, P95 264, P99 281. Script tests/science-progression.cjs. Exact full pointer simulation timed out. Legacy eight IDs excluded. No balance changes. Full regression and actual economy/browser remain pending.

## 0.10.1 — баланс научной прогрессии
Вероятность слоя ограничена 50–95%, истощение ×0.94 за посещение. Риск правильного инструмента 6, неправильного 45, улучшение −4/уровень, ранг −1.5, хрупкость +4, сложность породы ×0.4. Пороги 10/5/3 и экономика без изменений. tests/career-progression.cjs: 200 прохождений с 600 ₽, реальные функции генерации, бюджета, музея, заказов и покупки оборудования; приближённая очистка, адаптивный выбор горизонта с доступом к внутренним весам. P50 181, P95 212, P99 229; независимая выборка 500: P50 181, P95 211, P99 221, все завершены, P95 остановок 0. Медианы первой реконструкции 22, 10/25/50/75/90%: 42/59/92/126/147–149; все инструменты III уровня к 5-й экспедиции. Регрессия: 12. Цель P95 200–250 достигнута в модели, ранние открытия медленнее цели. Браузер, точная очистка всей карьеры и обычная стратегия игрока не проверены. Подсказки по горизонту ещё не реализованы.

## 0.11 — обучение
Необязательная контекстная школа на карте, раскопках и в атласе: Cardioceras, Дубки, нижний оксфорд, зона А, подсказки по этапу и инструменту, прогресс по доставленным образцам, скрытие/возврат с сохранением. Справочник недостающих реконструкций показывает доступные горизонты. Генерация, экономика, пороги не изменены. 7 целевых проверок и 12 регрессионных пройдены в имитации DOM. Реальное время первой реконструкции при обучении не измерено; браузер и графика не проверены.
