---
title: "День 32. Аутентификация: OAuth 2.0 / OpenID Connect"
stage: 1
day: 32
topic: "Аутентификация: OAuth 2.0 / OpenID Connect"
estimated_hours: 5-6
tags: [stage-1, day-32, oauth, openid-connect, authentication]
created: 2026-07-05
updated: 2026-07-05
---
# День 32. Аутентификация: OAuth 2.0 / OpenID Connect

## Цель дня

Разобрать OAuth 2.0 и OpenID Connect: потоки, токены, уязвимости и атаки на реализацию.

## Темы для изучения

1. Authorization code flow, PKCE
2. Access/ID/Refresh tokens
3. OpenID Connect
4. Уязвимости: redirect_uri, leakage, state

## Материалы

### Локальные

- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 5/5 Недостатки аутентификации и авторизации - OAuth, OpenID, SAML, JWT/Вебинар .mp4`
- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 5/5 Недостатки аутентификации и авторизации - OAuth, OpenID, SAML, JWT/Презентация .pdf`
- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 5/5 Недостатки аутентификации и авторизации - OAuth, OpenID, SAML, JWT/saml_lab .zip`

### Внешние

- [oauth.net](https://oauth.net/2/)
- [openid.net](https://openid.net/connect/)
- [portswigger.net](https://portswigger.net/web-security/oauth)

## Практические задания

- [ ] Нарисовать Authorization Code flow с PKCE
- [ ] Найти уязвимость redirect_uri
- [ ] Проанализировать state/nonce
- [ ] Составить чек-лист безопасности OAuth

## Write-up

- Какие уязвимости OAuth нашёл?
- Как PKCE усиливает защиту?
- Ключевые находки/команды:
- Следующие шаги:

## Ссылки

- Stage 1 detailed: [[roadmap/stage-1-detailed|Stage 1 — Основы]]
- Предыдущий день: [[daily/stage-1/day-31|День 31]]
- Следующий день: [[daily/stage-1/day-33|День 33]]
- Stage 1 index: [[daily/stage-1/index|Stage 1 — Daily Index]]

## Статус

- [ ] Начат
- [ ] В процессе
- [ ] Завершён
