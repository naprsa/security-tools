---
title: "День 19. NTLM relay"
stage: 2
day: 19
topic: "NTLM relay"
estimated_hours: 5-6
tags: [stage-2, day-19, ntlm-relay]
created: 2026-07-05
updated: 2026-07-05
---
# День 19. NTLM relay

## Цель дня

Разобрать NTLM relay атаки: responder, ntlmrelayx, SMB signing, LDAP relay, митигации.

## Темы для изучения

1. NTLM authentication flow
2. Responder и LLMNR/NBT-NS
3. ntlmrelayx к SMB/LDAP
4. SMB signing и EPA

## Материалы

### Локальные

- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 4/1 Введение в Active Directory. Основны инструменты при тестировании AD/1 Введение в Active Directory. Основны инструменты при тестировании AD.mp4`
- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 4/1 Введение в Active Directory. Основны инструменты при тестировании AD/1 Введение в Active Directory. Основны инструменты при тестировании AD.pdf`
- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 4/2 Способы получения учетных данных в AD/2 Способы получения учетных данных в AD.mp4`
- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 4/2 Способы получения учетных данных в AD/2 Способы получения учетных данных в AD.pdf`

### Внешние

- [github.com](https://github.com/lgandx/Responder)
- [github.com](https://github.com/fortra/impacket/blob/master/examples/ntlmrelayx.py)
- [dirkjanm.io](https://dirkjanm.io/worst-of-both-worlds-ntlm-relaying-and-kerberos-delegation/)

## Практические задания

- [ ] Запустить Responder и захватить хеш
- [ ] Выполнить NTLM relay через ntlmrelayx
- [ ] Проверить SMB signing на целях
- [ ] Предложить митигации

## Write-up

- Как захватил хеш?
- Какой relay сработал?
- Ключевые находки/команды:
- Следующие шаги:

## Ссылки

- Stage 2 detailed: [[roadmap/stage-2-detailed|Stage 2 — Web AppSec]]
- Предыдущий день: [[daily/stage-2/day-18|День 18]]
- Следующий день: [[daily/stage-2/day-20|День 20]]
- Stage 2 index: [[daily/stage-2/index|Stage 2 — Daily Index]]

## Статус

- [ ] Начат
- [ ] В процессе
- [ ] Завершён
