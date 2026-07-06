---
title: "День 18. Credential attacks: AS-REP Roasting, Kerberoasting"
stage: 2
day: 18
topic: "Credential attacks: AS-REP Roasting, Kerberoasting"
estimated_hours: 5-6
tags: [stage-2, day-18, credential-attacks]
created: 2026-07-05
updated: 2026-07-05
---
# День 18. Credential attacks: AS-REP Roasting, Kerberoasting

## Цель дня

Изучить атаки на учётные данные AD: AS-REP Roasting, Kerberoasting, harvesting hashes, MITM.

## Темы для изучения

1. Kerberos pre-auth и AS-REP Roasting
2. Kerberoasting SPN
3. NTLM relay/hash capture
4. Credential dumping basics

## Материалы

### Локальные

- `/Volumes/Develop/Study/hacking/Udemy - Learn Python & Ethical Hacking From Scratch (5.2024)/10 - Bypassing HTTPS/002 Bypassing HTTPS & Sniffing Login Credentials.mp4`
- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 4/1 Введение в Active Directory. Основны инструменты при тестировании AD/1 Введение в Active Directory. Основны инструменты при тестировании AD.mp4`
- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 4/1 Введение в Active Directory. Основны инструменты при тестировании AD/1 Введение в Active Directory. Основны инструменты при тестировании AD.pdf`
- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 4/2 Способы получения учетных данных в AD/2 Способы получения учетных данных в AD.mp4`

### Внешние

- [book.hacktricks.xyz](https://book.hacktricks.xyz/windows-hardening/active-directory-methodology)
- [attack.mitre.org](https://attack.mitre.org/techniques/T1558/003/)
- [www.ired.team](https://www.ired.team/)

## Практические задания

- [ ] Выполнить AS-REP Roasting и взломать хеш
- [ ] Выполнить Kerberoasting
- [ ] Захватить NTLM-хеш через responder/mitm6
- [ ] Составить чек-лист защиты

## Write-up

- Какие хеши удалось получить?
- Какие атаки оказались успешны?
- Ключевые находки/команды:
- Следующие шаги:

## Ссылки

- Stage 2 detailed: [[roadmap/stage-2-detailed|Stage 2 — Web AppSec]]
- Предыдущий день: [[daily/stage-2/day-17|День 17]]
- Следующий день: [[daily/stage-2/day-19|День 19]]
- Stage 2 index: [[daily/stage-2/index|Stage 2 — Daily Index]]

## Статус

- [ ] Начат
- [ ] В процессе
- [ ] Завершён
