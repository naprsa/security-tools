---
title: "День 30. IDOR и небезопасная загрузка файлов"
stage: 1
day: 30
topic: "IDOR и небезопасная загрузка файлов"
estimated_hours: 5-6
tags: [stage-1, day-30, idor, file-upload, web-security]
created: 2026-07-05
updated: 2026-07-05
---
# День 30. IDOR и небезопасная загрузка файлов

## Цель дня

Разобрать IDOR и небезопасную загрузку файлов: обнаружение, эксплуатация, обход extension check, митигации.

## Темы для изучения

1. IDOR в параметрах и UUID
2. Небезопасная загрузка: тип, размер, mime
3. Обход client-side и weak whitelist
4. RCE через upload

## Материалы

### Локальные

- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 5/3 Серверные уязвимости - недостатки в бизнес-логике веб-приложений, небезопасная загрузка файлов, XXE, SSRF/Вебинар .mp4`
### Внешние

- [portswigger.net](https://portswigger.net/web-security/access-control/idor)
- [portswigger.net](https://portswigger.net/web-security/file-upload)
- [owasp.org](https://owasp.org/www-community/vulnerabilities/Unrestricted_File_Upload)

## Практические задания

- [ ] Найти IDOR и получить чужие данные
- [ ] Загрузить веб-шелл через обход проверки
- [ ] Проверить content-type и расширение
- [ ] Запатчить уязвимости

## Write-up

- Как обнаружил IDOR?
- Какие приёмы upload bypass сработали?
- Ключевые находки/команды:
- Следующие шаги:

## Ссылки

- Stage 1 detailed: [[roadmap/stage-1-detailed|Stage 1 — Основы]]
- Предыдущий день: [[daily/stage-1/day-29|День 29]]
- Следующий день: [[daily/stage-1/day-31|День 31]]
- Stage 1 index: [[daily/stage-1/index|Stage 1 — Daily Index]]

## Статус

- [ ] Начат
- [ ] В процессе
- [ ] Завершён
