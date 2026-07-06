---
title: "День 24. SQL Injection: виды и эксплуатация"
stage: 1
day: 24
topic: "SQL Injection: виды и эксплуатация"
estimated_hours: 5-6
tags: [stage-1, day-24, sqli, sql-injection, web]
created: 2026-07-05
updated: 2026-07-05
---
# День 24. SQL Injection: виды и эксплуатация

## Цель дня

Изучить SQL-инъекции: типы, методы обнаружения, эксплуатация через UNION и error-based, blind SQLi.

## Темы для изучения

1. In-band, error-based, blind SQLi
2. UNION-based extraction
3. Time-based и boolean-based
4. Mitigations: prepared statements, WAF

## Материалы

### Локальные

- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 5/2 Серверные уязвимости - виды и эксплуатация SQL-инъекций, автоматизация эксплуатации SQLi/Вебинар .mp4`
- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 5/2 Серверные уязвимости - виды и эксплуатация SQL-инъекций, автоматизация эксплуатации SQLi/Презентация .pdf`
- `/Volumes/Develop/Study/hacking/[StationX] Complete Python 3 Ethical Hacking Course Zero To Mastery (2020) [En]/7. Cracking Password Hashes With Python - POSTEXPLOIT Attack/1. Getting Hashed Passwords With SQL Injection.mp4`
- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 5/2 Серверные уязвимости - виды и эксплуатация SQL-инъекций, автоматизация эксплуатации SQLi/DZ_1_SQLi .zip`

### Внешние

- [portswigger.net](https://portswigger.net/web-security/sql-injection)
- [book.hacktricks.xyz](https://book.hacktricks.xyz/pentesting-web/sql-injection)
- [cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)

## Практические задания

- [ ] Найти SQLi в учебном приложении (DVWA/WebGoat)
- [ ] Эксплуатировать UNION-based для извлечения данных
- [ ] Провести blind/time-based атаку
- [ ] Предложить исправление кода

## Write-up

- Какой тип SQLi встретился?
- Какие данные удалось извлечь?
- Ключевые находки/команды:
- Следующие шаги:

## Ссылки

- Stage 1 detailed: [[roadmap/stage-1-detailed|Stage 1 — Основы]]
- Предыдущий день: [[daily/stage-1/day-23|День 23]]
- Следующий день: [[daily/stage-1/day-25|День 25]]
- Stage 1 index: [[daily/stage-1/index|Stage 1 — Daily Index]]

## Статус

- [ ] Начат
- [ ] В процессе
- [ ] Завершён
