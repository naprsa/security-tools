---
title: "День 31. Аутентификация: JWT"
stage: 1
day: 31
topic: "Аутентификация: JWT"
estimated_hours: 5-6
tags: [stage-1, day-31, jwt, authentication, web-security]
created: 2026-07-05
updated: 2026-07-05
---
# День 31. Аутентификация: JWT

## Цель дня

Изучить JWT: структуру, подпись, типичные атаки (none, weak secret, kid, jwk) и способы защиты.

## Темы для изучения

1. Header, payload, signature
2. Атака `alg: none`
3. Brute-force weak secret
4. KID/JWK header injection

## Материалы

### Локальные

- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 5/5 Недостатки аутентификации и авторизации - OAuth, OpenID, SAML, JWT/Вебинар .mp4`
- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 5/5 Недостатки аутентификации и авторизации - OAuth, OpenID, SAML, JWT/Презентация .pdf`
- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 5/5 Недостатки аутентификации и авторизации - OAuth, OpenID, SAML, JWT/saml_lab .zip`

### Внешние

- [portswigger.net](https://portswigger.net/web-security/jwt)
- [jwt.io](https://jwt.io/)
- [book.hacktricks.xyz](https://book.hacktricks.xyz/pentesting-web/hacking-jwt-json-web-tokens)

## Практические задания

- [ ] Декодировать и проанализировать JWT
- [ ] Провести атаку alg:none
- [ ] Подобрать weak secret с jwt_tool
- [ ] Попробовать KID/JWK injection

## Write-up

- Какие JWT-атаки сработали?
- Как проверял подпись?
- Ключевые находки/команды:
- Следующие шаги:

## Ссылки

- Stage 1 detailed: [[roadmap/stage-1-detailed|Stage 1 — Основы]]
- Предыдущий день: [[daily/stage-1/day-30|День 30]]
- Следующий день: [[daily/stage-1/day-32|День 32]]
- Stage 1 index: [[daily/stage-1/index|Stage 1 — Daily Index]]

## Статус

- [ ] Начат
- [ ] В процессе
- [ ] Завершён
