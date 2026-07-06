---
title: "День 20. LLMNR/NBT-NS poisoning"
stage: 2
day: 20
topic: "LLMNR/NBT-NS poisoning"
estimated_hours: 5-6
tags: [stage-2, day-20, llmnr-nbtns-poisoning]
created: 2026-07-05
updated: 2026-07-05
---
# День 20. LLMNR/NBT-NS poisoning

## Цель дня

Изучить LLMNR/NBT-NS poisoning, захват хешей и relay в локальной сети Windows.

## Темы для изучения

1. LLMNR и NBT-NS протоколы
2. Responder poisoning
3. Hash capture
4. Отключение LLMNR/NBT-NS

## Материалы

### Локальные

- `/Volumes/Develop/Study/hacking/Дэниел Г. Грэм Этичный хакинг. Практическое руководство по взлому 2022.pdf`
- `/Volumes/Develop/Study/hacking/Эбнер Ю. - Этичный хакинг (Мировой компьютерный бестселлер) - 2025.pdf`

### Внешние

- [github.com](https://github.com/lgandx/Responder)
- [www.ired.team](https://www.ired.team/offensive-security/initial-access/t1187-forced-authentication)
- [docs.microsoft.com](https://docs.microsoft.com/en-us/windows-server/networking/technologies/llmnr)

## Практические задания

- [ ] Запустить Responder в локальной сети
- [ ] Захватить NTLMv2 хеш
- [ ] Попробовать relay или offline crack
- [ ] Подготовить митигации для сети

## Write-up

- Какие хеши захватил?
- Какие протоколы poisoning наиболее эффективны?
- Ключевые находки/команды:
- Следующие шаги:

## Ссылки

- Stage 2 detailed: [[roadmap/stage-2-detailed|Stage 2 — Web AppSec]]
- Предыдущий день: [[daily/stage-2/day-19|День 19]]
- Следующий день: [[daily/stage-2/day-21|День 21]]
- Stage 2 index: [[daily/stage-2/index|Stage 2 — Daily Index]]

## Статус

- [ ] Начат
- [ ] В процессе
- [ ] Завершён
