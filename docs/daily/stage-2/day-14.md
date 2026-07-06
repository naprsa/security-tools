---
title: "День 14. Скрипт для поиска IDOR"
stage: 2
day: 14
topic: "Скрипт для поиска IDOR"
estimated_hours: 5-6
tags: [stage-2, day-14, idor-script]
created: 2026-07-05
updated: 2026-07-05
---
# День 14. Скрипт для поиска IDOR

## Цель дня

Написать скрипт для автоматического поиска IDOR: перебор ID, сравнение ответов, поиск слабых ACL.

## Темы для изучения

1. Enumeration IDs/UUIDs
2. Response diffing
3. Session handling
4. Batch requests

## Материалы

### Локальные

- `/Volumes/Develop/Study/hacking/Udemy - Learn Python & Ethical Hacking From Scratch (5.2024)/10 - Bypassing HTTPS/001 How to Bypass HTTPS.mp4`
- `/Volumes/Develop/Study/hacking/Udemy - Learn Python & Ethical Hacking From Scratch (5.2024)/07 - Writing a DNS Spoofer/001 Intercepting Packets - Creating a Proxy.mp4`
- `/Volumes/Develop/Study/hacking/Udemy - Learn Python & Ethical Hacking From Scratch (5.2024)/19 - Writing a Vulnerability Scanner/001 Introduction & Teaser.mp4`
- `/Volumes/Develop/Study/hacking/Udemy - Learn Python & Ethical Hacking From Scratch (5.2024)/08 - Writing a File Interceptor/001 Introduction & Teaser.mp4`

### Внешние

- [portswigger.net](https://portswigger.net/web-security/access-control/idor)
- [github.com](https://github.com/edoverflow/can-i-take-over-xyz)
- [owasp.org](https://owasp.org/www-community/attacks/Insecure_Direct_Object_Reference)

## Практические задания

- [ ] Написать скрипт перебора ID с cookies
- [ ] Реализовать сравнение ответов
- [ ] Найти IDOR в тестовом API
- [ ] Задокументировать PoC

## Write-up

- Как выявлял IDOR автоматически?
- Какие отличия в ответах искал?
- Ключевые находки/команды:
- Следующие шаги:

## Ссылки

- Stage 2 detailed: [[roadmap/stage-2-detailed|Stage 2 — Web AppSec]]
- Предыдущий день: [[daily/stage-2/day-13|День 13]]
- Следующий день: [[daily/stage-2/day-15|День 15]]
- Stage 2 index: [[daily/stage-2/index|Stage 2 — Daily Index]]

## Статус

- [ ] Начат
- [ ] В процессе
- [ ] Завершён
