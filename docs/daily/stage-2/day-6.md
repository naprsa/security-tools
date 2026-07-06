---
title: "День 6. OAuth 2.0 / OIDC атаки"
stage: 2
day: 6
topic: "OAuth 2.0 / OIDC атаки"
estimated_hours: 5-6
tags: [stage-2, day-6, oauth-oidc-attacks]
created: 2026-07-05
updated: 2026-07-05
---
# День 6. OAuth 2.0 / OIDC атаки

## Цель дня

Изучить атаки на OAuth 2.0 / OIDC: redirect_uri manipulation, token leakage, PKCE bypass, consent phishing.

## Темы для изучения

1. Redirect_uri validation bypass
2. Authorization code interception
3. Token leakage in logs/JS
4. PKCE and state issues

## Материалы

### Локальные

- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 5/5 Недостатки аутентификации и авторизации - OAuth, OpenID, SAML, JWT/Вебинар .mp4`
- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 5/5 Недостатки аутентификации и авторизации - OAuth, OpenID, SAML, JWT/Презентация .pdf`
- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 5/5 Недостатки аутентификации и авторизации - OAuth, OpenID, SAML, JWT/saml_lab .zip`

### Внешние

- [portswigger.net](https://portswigger.net/web-security/oauth)
- [oauth.net](https://oauth.net/2/)
- [openid.net](https://openid.net/specs/openid-connect-core-1_0.html)

## Практические задания

- [ ] Пройти лабы OAuth на PortSwigger
- [ ] Найти redirect_uri bypass
- [ ] Проанализировать state и PKCE
- [ ] Составить чек-лист безопасности OAuth

## Write-up

- Какие атаки OAuth сработали?
- Как PKCE/state защищают flow?
- Ключевые находки/команды:
- Следующие шаги:

## Ссылки

- Stage 2 detailed: [[roadmap/stage-2-detailed|Stage 2 — Web AppSec]]
- Предыдущий день: [[daily/stage-2/day-5|День 5]]
- Следующий день: [[daily/stage-2/day-7|День 7]]
- Stage 2 index: [[daily/stage-2/index|Stage 2 — Daily Index]]

## Статус

- [ ] Начат
- [ ] В процессе
- [ ] Завершён
