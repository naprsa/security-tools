---
title: "День 12. Python fuzzer для API"
stage: 2
day: 12
topic: "Python fuzzer для API"
estimated_hours: 5-6
tags: [stage-2, day-12, python-api-fuzzer]
created: 2026-07-05
updated: 2026-07-05
---
# День 12. Python fuzzer для API

## Цель дня

Создать Python-фаззер для API: генерация запросов, мутации параметров, обнаружение ошибок и логирование.

## Темы для изучения

1. REST API endpoints discovery
2. Fuzzing path/query/body parameters
3. Response analysis
4. Rate limiting и обработка ошибок

## Материалы

### Локальные

- `/Volumes/Develop/Study/hacking/Udemy - Learn Python & Ethical Hacking From Scratch (5.2024)/10 - Bypassing HTTPS/001 How to Bypass HTTPS.mp4`
- `/Volumes/Develop/Study/hacking/Udemy - Learn Python & Ethical Hacking From Scratch (5.2024)/07 - Writing a DNS Spoofer/001 Intercepting Packets - Creating a Proxy.mp4`
- `/Volumes/Develop/Study/hacking/Udemy - Learn Python & Ethical Hacking From Scratch (5.2024)/19 - Writing a Vulnerability Scanner/001 Introduction & Teaser.mp4`
- `/Volumes/Develop/Study/hacking/Udemy - Learn Python & Ethical Hacking From Scratch (5.2024)/08 - Writing a File Interceptor/001 Introduction & Teaser.mp4`

### Внешние

- [owasp.org](https://owasp.org/API-Security/)
- [github.com](https://github.com/Fuzzapi/fuzzapi)
- [github.com](https://github.com/1N3/BlackWidow)

## Практические задания

- [ ] Написать скрипт для перебора endpoint paths
- [ ] Реализовать fuzzing query-параметров
- [ ] Добавить анализ статусов/длин ответов
- [ ] Сохранить результаты в JSON

## Write-up

- Какие параметры стоит фаззить в первую очередь?
- Какие аномалии обнаружил?
- Ключевые находки/команды:
- Следующие шаги:

## Ссылки

- Stage 2 detailed: [[roadmap/stage-2-detailed|Stage 2 — Web AppSec]]
- Предыдущий день: [[daily/stage-2/day-11|День 11]]
- Следующий день: [[daily/stage-2/day-13|День 13]]
- Stage 2 index: [[daily/stage-2/index|Stage 2 — Daily Index]]

## Статус

- [ ] Начат
- [ ] В процессе
- [ ] Завершён
