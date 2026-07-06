---
title: "День 21. Kerberos delegation abuse"
stage: 2
day: 21
topic: "Kerberos delegation abuse"
estimated_hours: 5-6
tags: [stage-2, day-21, kerberos-delegation]
created: 2026-07-05
updated: 2026-07-05
---
# День 21. Kerberos delegation abuse

## Цель дня

Разобрать abuse Kerberos delegation: unconstrained, constrained, resource-based constrained delegation.

## Темы для изучения

1. Unconstrained delegation
2. Constrained delegation (S4U2Self/S4U2Proxy)
3. Resource-based constrained delegation
4. Detection

## Материалы

### Локальные

- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 4/5 Введение в Kerberos, основные атаки на него/5 Введение в Kerberos, основные атаки на него.mp4`
- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 4/5 Введение в Kerberos, основные атаки на него/5 Введение в Kerberos, основные атаки на него.pdf`
- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 4/6 Делегирование Kerberos/6 Делегирование Kerberos.mp4`
- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 4/6 Делегирование Kerberos/6 Делегирование Kerberos.pdf`

### Внешние

- [book.hacktricks.xyz](https://book.hacktricks.xyz/windows-hardening/active-directory-methodology/kerberos-delegation)
- [shenaniganslabs.io](https://shenaniganslabs.io/2019/01/28/Wagging-the-Dog.html)
- [dirkjanm.io](https://dirkjanm.io/delegate-to-the-top/)

## Практические задания

- [ ] Найти машины/accounts с delegation
- [ ] Выполнить unconstrained delegation abuse
- [ ] Попробовать constrained delegation (S4U)
- [ ] Составить чек-лиск защиты

## Write-up

- Какие виды delegation встретились?
- Какие атаки удалось провести?
- Ключевые находки/команды:
- Следующие шаги:

## Ссылки

- Stage 2 detailed: [[roadmap/stage-2-detailed|Stage 2 — Web AppSec]]
- Предыдущий день: [[daily/stage-2/day-20|День 20]]
- Следующий день: [[daily/stage-2/day-22|День 22]]
- Stage 2 index: [[daily/stage-2/index|Stage 2 — Daily Index]]

## Статус

- [ ] Начат
- [ ] В процессе
- [ ] Завершён
