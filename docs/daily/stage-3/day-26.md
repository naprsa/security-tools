---
title: "День 26. Фокус на IDOR"
stage: 3
day: 26
topic: "Фокус на IDOR"
estimated_hours: 5-6
tags: [stage-3, day-26, фокус-на-idor]
created: 2026-07-05
updated: 2026-07-05
---
# День 26. Фокус на IDOR

## Цель дня

Сфокусироваться на поиске IDOR в bug bounty: перебор ID, сравнение ACL, automation.

## Темы для изучения

1. Parameter ID/UUID analysis
2. Response comparison
3. Role-based access control
4. Automated IDOR detection

## Материалы

### Локальные

- `/Volumes/Develop/Study/hacking/Дэниел Г. Грэм Этичный хакинг. Практическое руководство по взлому 2022.pdf`
- `/Volumes/Develop/Study/hacking/Эбнер Ю. - Этичный хакинг (Мировой компьютерный бестселлер) - 2025.pdf`

### Внешние

- [portswigger.net](https://portswigger.net/web-security/access-control/idor)
- [github.com](https://github.com/edoverflow/can-i-take-over-xyz)
- [owasp.org](https://owasp.org/www-community/attacks/Insecure_Direct_Object_Reference)

## Практические задания

- [ ] Выбрать endpoints с ID-параметрами
- [ ] Перебрать ID между аккаунтами
- [ ] Найти IDOR с impact
- [ ] Собрать report

## Write-up

- Как обнаружил IDOR?
- Какой был impact?
- Ключевые находки/команды:
- Следующие шаги:

## Ссылки

- Stage 3 detailed: [[roadmap/stage-3-detailed|Stage 3 — Специализация]]
- Предыдущий день: [[daily/stage-3/day-25|День 25]]
- Следующий день: [[daily/stage-3/day-27|День 27]]
- Stage 3 index: [[daily/stage-3/index|Stage 3 — Daily Index]]

## Статус

- [ ] Начат
- [ ] В процессе
- [ ] Завершён
