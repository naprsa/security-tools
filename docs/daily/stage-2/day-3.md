---
title: "День 3. Advanced SSRF"
stage: 2
day: 3
topic: "Advanced SSRF"
estimated_hours: 5-6
tags: [stage-2, day-3, advanced-ssrf]
created: 2026-07-05
updated: 2026-07-05
---
# День 3. Advanced SSRF

## Цель дня

Углубиться в SSRF: обход фильтров, DNS rebinding, атаки на облачные metadata, blind SSRF.

## Темы для изучения

1. Bypass SSRF filters
2. DNS rebinding
3. Cloud metadata (169.254.169.254)
4. Blind SSRF detection

## Материалы

### Локальные

- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 5/3 Серверные уязвимости - недостатки в бизнес-логике веб-приложений, небезопасная загрузка файлов, XXE, SSRF/Вебинар .mp4`
- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 5/3 Серверные уязвимости - недостатки в бизнес-логике веб-приложений, небезопасная загрузка файлов, XXE, SSRF/Презентация .pdf`

### Внешние

- [portswigger.net](https://portswigger.net/web-security/ssrf)
- [book.hacktricks.xyz](https://book.hacktricks.xyz/pentesting-web/ssrf-server-side-request-forgery)
- [portswigger.net](https://portswigger.net/web-security/ssrf/blind)

## Практические задания

- [ ] Найти SSRF и обойти фильтры
- [ ] Попробовать обращение к cloud metadata
- [ ] Реализовать DNS rebinding тест
- [ ] Предложить защитные меры

## Write-up

- Какие bypass сработали?
- Удалось ли достучаться до metadata?
- Ключевые находки/команды:
- Следующие шаги:

## Ссылки

- Stage 2 detailed: [[roadmap/stage-2-detailed|Stage 2 — Web AppSec]]
- Предыдущий день: [[daily/stage-2/day-2|День 2]]
- Следующий день: [[daily/stage-2/day-4|День 4]]
- Stage 2 index: [[daily/stage-2/index|Stage 2 — Daily Index]]

## Статус

- [ ] Начат
- [ ] В процессе
- [ ] Завершён
