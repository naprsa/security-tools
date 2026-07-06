---
title: "День 38. Path traversal, command injection, dependency vulns"
stage: 1
day: 38
topic: "Path traversal, command injection, dependency vulns"
estimated_hours: 5-6
tags: [stage-1, day-38, path-traversal, command-injection, dependencies, web-security]
created: 2026-07-05
updated: 2026-07-05
---
# День 38. Path traversal, command injection, dependency vulns

## Цель дня

Разобрать path traversal, command injection, уязвимости зависимостей и способы их обнаружения в коде.

## Темы для изучения

1. Path traversal и обход фильтров
2. Command injection через shell=True
3. OS command injection chaining
4. Уязвимости зависимостей

## Материалы

### Локальные

- `/Volumes/Develop/Study/hacking/Дэниел Г. Грэм Этичный хакинг. Практическое руководство по взлому 2022.pdf`
- `/Volumes/Develop/Study/hacking/Эбнер Ю. - Этичный хакинг (Мировой компьютерный бестселлер) - 2025.pdf`

### Внешние

- [portswigger.net](https://portswigger.net/web-security/file-path-traversal)
- [portswigger.net](https://portswigger.net/web-security/os-command-injection)
- [owasp.org](https://owasp.org/www-community/attacks/Command_Injection)

## Практические задания

- [ ] Найти path traversal в учебном приложении
- [ ] Эксплуатировать command injection
- [ ] Проверить зависимости через safety/Trivy
- [ ] Запатчить уязвимости

## Write-up

- Какие injection-векторы сработали?
- Какие зависимости оказались уязвимы?
- Ключевые находки/команды:
- Следующие шаги:

## Ссылки

- Stage 1 detailed: [[roadmap/stage-1-detailed|Stage 1 — Основы]]
- Предыдущий день: [[daily/stage-1/day-37|День 37]]
- Следующий день: [[daily/stage-1/day-39|День 39]]
- Stage 1 index: [[daily/stage-1/index|Stage 1 — Daily Index]]

## Статус

- [ ] Начат
- [ ] В процессе
- [ ] Завершён
