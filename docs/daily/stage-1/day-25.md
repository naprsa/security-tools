---
title: "День 25. SQLi: автоматизация и NoSQL/ORM"
stage: 1
day: 25
topic: "SQLi: автоматизация и NoSQL/ORM"
estimated_hours: 5-6
tags: [stage-1, day-25, sqli, sqlmap, nosql, orm]
created: 2026-07-05
updated: 2026-07-05
---
# День 25. SQLi: автоматизация и NoSQL/ORM

## Цель дня

Автоматизировать SQL-инъекции и разобрать особенности NoSQL и ORM-инъекций.

## Темы для изучения

1. sqlmap: основные режимы
2. Тампер-скрипты и обход WAF
3. NoSQL injection
4. ORM/ActiveRecord injection

## Материалы

### Локальные

- `/Volumes/Develop/Study/hacking/[StationX] Complete Python 3 Ethical Hacking Course Zero To Mastery (2020) [En]/7. Cracking Password Hashes With Python - POSTEXPLOIT Attack/1. Getting Hashed Passwords With SQL Injection.mp4`
- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 5/2 Серверные уязвимости - виды и эксплуатация SQL-инъекций, автоматизация эксплуатации SQLi/Вебинар .mp4`
- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 5/2 Серверные уязвимости - виды и эксплуатация SQL-инъекций, автоматизация эксплуатации SQLi/Презентация .pdf`
- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 5/2 Серверные уязвимости - виды и эксплуатация SQL-инъекций, автоматизация эксплуатации SQLi/DZ_1_SQLi .zip`

### Внешние

- [sqlmap.org](https://sqlmap.org/)
- [github.com](https://github.com/sqlmapproject/sqlmap/wiki)
- [book.hacktricks.xyz](https://book.hacktricks.xyz/pentesting-web/nosql-injection)

## Практические задания

- [ ] Запустить sqlmap против уязвимого параметра
- [ ] Использовать 2 tamper-скрипта
- [ ] Провести NoSQLi в учебной лабе
- [ ] Проанализировать уязвимый ORM-запрос

## Write-up

- Когда sqlmap сработал, а когда нет?
- Какие WAF bypass пробовал?
- Ключевые находки/команды:
- Следующие шаги:

## Ссылки

- Stage 1 detailed: [[roadmap/stage-1-detailed|Stage 1 — Основы]]
- Предыдущий день: [[daily/stage-1/day-24|День 24]]
- Следующий день: [[daily/stage-1/day-26|День 26]]
- Stage 1 index: [[daily/stage-1/index|Stage 1 — Daily Index]]

## Статус

- [ ] Начат
- [ ] В процессе
- [ ] Завершён
