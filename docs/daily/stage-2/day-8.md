---
title: "День 8. JWT advanced attacks"
stage: 2
day: 8
topic: "JWT advanced attacks"
estimated_hours: 5-6
tags: [stage-2, day-8, jwt-advanced]
created: 2026-07-05
updated: 2026-07-05
---
# День 8. JWT advanced attacks

## Цель дня

Углубиться в JWT-атаки: algorithm confusion, JWKS injection, weak keys, key extraction, kid manipulation.

## Темы для изучения

1. Algorithm confusion (RS256->HS256)
2. JWKS injection / jku
3. Weak HMAC secret
4. KID path traversal

## Материалы

### Локальные

- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 5/5 Недостатки аутентификации и авторизации - OAuth, OpenID, SAML, JWT/Вебинар .mp4`
- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 5/5 Недостатки аутентификации и авторизации - OAuth, OpenID, SAML, JWT/Презентация .pdf`
- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 5/5 Недостатки аутентификации и авторизации - OAuth, OpenID, SAML, JWT/saml_lab .zip`

### Внешние

- [portswigger.net](https://portswigger.net/web-security/jwt)
- [book.hacktricks.xyz](https://book.hacktricks.xyz/pentesting-web/hacking-jwt-json-web-tokens)
- [github.com](https://github.com/ticarpi/jwt_tool)

## Практические задания

- [ ] Провести algorithm confusion attack
- [ ] Реализовать JWKS injection
- [ ] Подобрать weak secret
- [ ] Попробовать KID path traversal

## Write-up

- Какие JWT-атаки сработали?
- Какие ключи/алгоритмы были слабы?
- Ключевые находки/команды:
- Следующие шаги:

## Ссылки

- Stage 2 detailed: [[roadmap/stage-2-detailed|Stage 2 — Web AppSec]]
- Предыдущий день: [[daily/stage-2/day-7|День 7]]
- Следующий день: [[daily/stage-2/day-9|День 9]]
- Stage 2 index: [[daily/stage-2/index|Stage 2 — Daily Index]]

## Статус

- [ ] Начат
- [ ] В процессе
- [ ] Завершён
