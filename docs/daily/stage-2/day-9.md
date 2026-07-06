---
title: "День 9. WebSocket security"
stage: 2
day: 9
topic: "WebSocket security"
estimated_hours: 5-6
tags: [stage-2, day-9, websocket-security]
created: 2026-07-05
updated: 2026-07-05
---
# День 9. WebSocket security

## Цель дня

Изучить безопасность WebSocket: handshake, фреймы, атаки и тестирование через Burp/ZAP.

## Темы для изучения

1. WebSocket handshake и фреймы
2. Перехват и повторение сообщений
3. Атаки через WebSocket (XSS, SQLi, auth)
4. Защита: origin, TLS, rate limit

## Материалы

### Локальные

- `/Volumes/Develop/Study/hacking/Дэниел Г. Грэм Этичный хакинг. Практическое руководство по взлому 2022.pdf`
- `/Volumes/Develop/Study/hacking/Эбнер Ю. - Этичный хакинг (Мировой компьютерный бестселлер) - 2025.pdf`

### Внешние

- [portswigger.net](https://portswigger.net/web-security/websockets)
- [portswigger.net](https://portswigger.net/web-security/websockets/what-are-websockets)
- [www.zaproxy.org](https://www.zaproxy.org/docs/desktop/addons/websockets/)

## Практические задания

- [ ] Перехватить WebSocket-трафик в Burp
- [ ] Повторить и изменить сообщение
- [ ] Найти уязвимость в обработке сообщений
- [ ] Проверить политику origin

## Write-up

- Какие WebSocket-атаки возможны в приложении?
- Как перехватывал сообщения?
- Ключевые находки/команды:
- Следующие шаги:

## Ссылки

- Stage 2 detailed: [[roadmap/stage-2-detailed|Stage 2 — Web AppSec]]
- Предыдущий день: [[daily/stage-2/day-8|День 8]]
- Следующий день: [[daily/stage-2/day-10|День 10]]
- Stage 2 index: [[daily/stage-2/index|Stage 2 — Daily Index]]

## Статус

- [ ] Начат
- [ ] В процессе
- [ ] Завершён
