---
title: "День 17. AD enumeration: BloodHound, ldapdomaindump"
stage: 2
day: 17
topic: "AD enumeration: BloodHound, ldapdomaindump"
estimated_hours: 5-6
tags: [stage-2, day-17, ad-enumeration]
created: 2026-07-05
updated: 2026-07-05
---
# День 17. AD enumeration: BloodHound, ldapdomaindump

## Цель дня

Научиться перечислять Active Directory: пользователи, группы, ACL, trusts, с помощью BloodHound, ldapdomaindump и SharpHound.

## Темы для изучения

1. LDAP enumeration
2. BloodHound ingestors
3. SharpHound/ldapdomaindump
4. ACL и privileges

## Материалы

### Локальные

- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 4/1 Введение в Active Directory. Основны инструменты при тестировании AD/1 Введение в Active Directory. Основны инструменты при тестировании AD.mp4`
- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 4/1 Введение в Active Directory. Основны инструменты при тестировании AD/1 Введение в Active Directory. Основны инструменты при тестировании AD.pdf`
- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 4/2 Способы получения учетных данных в AD/2 Способы получения учетных данных в AD.mp4`
- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 4/2 Способы получения учетных данных в AD/2 Способы получения учетных данных в AD.pdf`

### Внешние

- [bloodhound.readthedocs.io](https://bloodhound.readthedocs.io/)
- [github.com](https://github.com/dirkjanm/ldapdomaindump)
- [github.com](https://github.com/BloodHoundAD/BloodHound)

## Практические задания

- [ ] Запустить ldapdomaindump
- [ ] Собрать данные SharpHound
- [ ] Импортировать в BloodHound и найти путь
- [ ] Проанализировать ACL на интересные права

## Write-up

- Какие объекты удалось перечислить?
- Какие пути атаки показал BloodHound?
- Ключевые находки/команды:
- Следующие шаги:

## Ссылки

- Stage 2 detailed: [[roadmap/stage-2-detailed|Stage 2 — Web AppSec]]
- Предыдущий день: [[daily/stage-2/day-16|День 16]]
- Следующий день: [[daily/stage-2/day-18|День 18]]
- Stage 2 index: [[daily/stage-2/index|Stage 2 — Daily Index]]

## Статус

- [ ] Начат
- [ ] В процессе
- [ ] Завершён
