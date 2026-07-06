---
title: "День 11. Анализ логов Linux"
stage: 1
day: 11
topic: "Анализ логов Linux"
estimated_hours: 5-6
tags: [stage-1, day-11, linux, logs, forensics]
created: 2026-07-05
updated: 2026-07-05
---
# День 11. Анализ логов Linux

## Цель дня

Научиться находить следы активности в журналах Linux, анализировать auth.log, syslog и журналы веб-сервера.

## Темы для изучения

1. Структура /var/log
2. auth.log: SSH, sudo, su
3. syslog/journalctl
4. Анализ access.log Apache/Nginx

## Материалы

### Локальные

- `/Volumes/Develop/Study/hacking/Дэниел Г. Грэм Этичный хакинг. Практическое руководство по взлому 2022.pdf`
- `/Volumes/Develop/Study/hacking/Мессье Рик - Изучение Kali Linux - 2018.pdf` — главы по Kali и инструментам

### Внешние

- [www.loggly.com](https://www.loggly.com/ultimate-guide/linux-logging-basics/)
- [www.freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)
- [httpd.apache.org](https://httpd.apache.org/docs/current/logs.html)

## Практические задания

- [ ] Просмотреть auth.log и выделить попытки входа
- [ ] Найти sudo/su события
- [ ] Проанализировать access.log на подозрительные запросы
- [ ] Написать grep/awk запрос для поиска аномалий

## Write-up

- Какие события выглядят подозрительными?
- Какие инструменты использовал для анализа?
- Ключевые находки/команды:
- Следующие шаги:

## Ссылки

- Stage 1 detailed: [[roadmap/stage-1-detailed|Stage 1 — Основы]]
- Предыдущий день: [[daily/stage-1/day-10|День 10]]
- Следующий день: [[daily/stage-1/day-12|День 12]]
- Stage 1 index: [[daily/stage-1/index|Stage 1 — Daily Index]]

## Статус

- [ ] Начат
- [ ] В процессе
- [ ] Завершён
