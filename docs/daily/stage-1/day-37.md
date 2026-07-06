---
title: "День 37. Python-уязвимости: SSTI, pickle, deserialization"
stage: 1
day: 37
topic: "Python-уязвимости: SSTI, pickle, deserialization"
estimated_hours: 5-6
tags: [stage-1, day-37, python, ssti, pickle, deserialization]
created: 2026-07-05
updated: 2026-07-05
---
# День 37. Python-уязвимости: SSTI, pickle, deserialization

## Цель дня

Изучить уязвимости Python-приложений: SSTI, pickle, deserialization, eval/exec и безопасные альтернативы.

## Темы для изучения

1. SSTI в Jinja2/Tornado
2. pickle deserialization RCE
3. YAML/json deserialization
4. eval/exec и taint

## Материалы

### Локальные

- `/Volumes/Develop/Study/hacking/Udemy - Learn Python & Ethical Hacking From Scratch (5.2024)/10 - Bypassing HTTPS/001 How to Bypass HTTPS.mp4`
- `/Volumes/Develop/Study/hacking/Udemy - Learn Python & Ethical Hacking From Scratch (5.2024)/07 - Writing a DNS Spoofer/001 Intercepting Packets - Creating a Proxy.mp4`
- `/Volumes/Develop/Study/hacking/Udemy - Learn Python & Ethical Hacking From Scratch (5.2024)/19 - Writing a Vulnerability Scanner/001 Introduction & Teaser.mp4`
- `/Volumes/Develop/Study/hacking/Udemy - Learn Python & Ethical Hacking From Scratch (5.2024)/08 - Writing a File Interceptor/001 Introduction & Teaser.mp4`

### Внешние

- [portswigger.net](https://portswigger.net/web-security/server-side-template-injection)
- [docs.python.org](https://docs.python.org/3/library/pickle.html)
- [book.hacktricks.xyz](https://book.hacktricks.xyz/pentesting-web/deserialization)

## Практические задания

- [ ] Найти SSTI в шаблонизаторе
- [ ] Эксплуатировать pickle RCE
- [ ] Проанализировать уязвимый yaml.load
- [ ] Переписать код без eval/exec

## Write-up

- Какая Python-уязвимость оказалась самой опасной?
- Какие митигации применил?
- Ключевые находки/команды:
- Следующие шаги:

## Ссылки

- Stage 1 detailed: [[roadmap/stage-1-detailed|Stage 1 — Основы]]
- Предыдущий день: [[daily/stage-1/day-36|День 36]]
- Следующий день: [[daily/stage-1/day-38|День 38]]
- Stage 1 index: [[daily/stage-1/index|Stage 1 — Daily Index]]

## Статус

- [ ] Начат
- [ ] В процессе
- [ ] Завершён
