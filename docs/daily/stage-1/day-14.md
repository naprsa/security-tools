---
title: "День 14. OTUS Модуль 3: LPE Linux теория"
stage: 1
day: 14
topic: "OTUS Модуль 3: LPE Linux теория"
estimated_hours: 5-6
tags: [stage-1, day-14, lpe, linux, privilege-escalation, otus]
created: 2026-07-05
updated: 2026-07-05
---
# День 14. OTUS Модуль 3: LPE Linux теория

## Цель дня

Изучить методы локального повышения привилегий в Linux: SUID, sudo, cron, PATH, ядро, и отработать их на лабораторных образах.

## Темы для изучения

1. SUID/SGID и нестандартные бинарники
2. sudo misconfigurations
3. Cron и записываемые скрипты
4. PATH, LD_PRELOAD, kernel exploits

## Материалы

### Локальные

- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 3/6 Практическое занятие LPE в Linux. Часть 1/6 Практическое занятие LPE в Linux. Часть 1.mp4`
- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 3/6 Практическое занятие LPE в Linux. Часть 1/6 Практическое занятие LPE в Linux. Часть 1.pdf`
- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 3/7 Практическое занятие LPE в Linux. Часть 2/6 Практическое занятие LPE в Linux. Часть 2.mp4`
- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 3/7 Практическое занятие LPE в Linux. Часть 2/6 Практическое занятие LPE в Linux. Часть 2.pdf`

### Внешние

- [book.hacktricks.xyz](https://book.hacktricks.xyz/linux-hardening/linux-privilege-escalation)
- [gtfobins.github.io](https://gtfobins.github.io/)
- [wiki.debian.org](https://wiki.debian.org/PrivilegeEscalation)

## Практические задания

- [ ] Найти SUID-файлы и проверить на gtfobins
- [ ] Проверить `sudo -l` на избыточные права
- [ ] Найти записываемые cron-скрипты
- [ ] Пройти хотя бы одну LPE-лабораторию OTUS

## Write-up

- Какой вектор LPE сработал?
- Что проверял в первую очередь?
- Ключевые находки/команды:
- Следующие шаги:

## Ссылки

- Stage 1 detailed: [[roadmap/stage-1-detailed|Stage 1 — Основы]]
- Предыдущий день: [[daily/stage-1/day-13|День 13]]
- Следующий день: [[daily/stage-1/day-15|День 15]]
- Stage 1 index: [[daily/stage-1/index|Stage 1 — Daily Index]]

## Статус

- [ ] Начат
- [ ] В процессе
- [ ] Завершён
