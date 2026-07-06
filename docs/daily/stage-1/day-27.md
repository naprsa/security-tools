---
title: "День 27. CSP bypass и advanced XSS"
stage: 1
day: 27
topic: "CSP bypass и advanced XSS"
estimated_hours: 5-6
tags: [stage-1, day-27, xss, csp, bypass]
created: 2026-07-05
updated: 2026-07-05
---
# День 27. CSP bypass и advanced XSS

## Цель дня

Изучить Content Security Policy, методы обхода CSP и техники усиления политики.

## Темы для изучения

1. Директивы CSP
2. CSP bypass через inline, eval, JSONP
3. Nonce и hash
4. Reporting и мониторинг

## Материалы

### Локальные

- `/Volumes/Develop/Study/hacking/Дэниел Г. Грэм Этичный хакинг. Практическое руководство по взлому 2022.pdf`
- `/Volumes/Develop/Study/hacking/Эбнер Ю. - Этичный хакинг (Мировой компьютерный бестселлер) - 2025.pdf`

### Внешние

- [developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP)
- [portswigger.net](https://portswigger.net/web-security/cross-site-scripting/content-security-policy)
- [csp-evaluator.withgoogle.com](https://csp-evaluator.withgoogle.com/)

## Практические задания

- [ ] Проанализировать CSP заголовок 3 сайтов
- [ ] Найти CSP bypass для учебного приложения
- [ ] Составить CSP без unsafe-inline
- [ ] Настроить CSP report-uri

## Write-up

- Какие CSP bypass сработали?
- Какие директивы были слабыми?
- Ключевые находки/команды:
- Следующие шаги:

## Ссылки

- Stage 1 detailed: [[roadmap/stage-1-detailed|Stage 1 — Основы]]
- Предыдущий день: [[daily/stage-1/day-26|День 26]]
- Следующий день: [[daily/stage-1/day-28|День 28]]
- Stage 1 index: [[daily/stage-1/index|Stage 1 — Daily Index]]

## Статус

- [ ] Начат
- [ ] В процессе
- [ ] Завершён
