---
title: "День 29. SSRF и XXE"
stage: 1
day: 29
topic: "SSRF и XXE"
estimated_hours: 5-6
tags: [stage-1, day-29, ssrf, xxe, web-security]
created: 2026-07-05
updated: 2026-07-05
---
# День 29. SSRF и XXE

## Цель дня

Изучить SSRF и XXE: обнаружение, эксплуатация, обход фильтров и меры защиты.

## Темы для изучения

1. SSRF: in-band, blind, обход фильтров
2. XXE: внутренние сущности, OOB, error-based
3. Механизмы защиты
4. Эскалация до RCE/чтения файлов

## Материалы

### Локальные

- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 5/3 Серверные уязвимости - недостатки в бизнес-логике веб-приложений, небезопасная загрузка файлов, XXE, SSRF/Вебинар .mp4`
- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 5/3 Серверные уязвимости - недостатки в бизнес-логике веб-приложений, небезопасная загрузка файлов, XXE, SSRF/Презентация .pdf`

### Внешние

- [portswigger.net](https://portswigger.net/web-security/ssrf)
- [portswigger.net](https://portswigger.net/web-security/xxe)
- [book.hacktricks.xyz](https://book.hacktricks.xyz/pentesting-web/ssrf-server-side-request-forgery)

## Практические задания

- [ ] Найти SSRF и прочитать внутренний ресурс
- [ ] Эксплуатировать XXE для чтения /etc/passwd
- [ ] Реализовать OOB XXE
- [ ] Предложить патчи

## Write-up

- Как нашёл SSRF/XXE?
- Какие фильтры обходил?
- Ключевые находки/команды:
- Следующие шаги:

## Ссылки

- Stage 1 detailed: [[roadmap/stage-1-detailed|Stage 1 — Основы]]
- Предыдущий день: [[daily/stage-1/day-28|День 28]]
- Следующий день: [[daily/stage-1/day-30|День 30]]
- Stage 1 index: [[daily/stage-1/index|Stage 1 — Daily Index]]

## Статус

- [ ] Начат
- [ ] В процессе
- [ ] Завершён
