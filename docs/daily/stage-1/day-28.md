---
title: "День 28. CSRF и обход защит"
stage: 1
day: 28
topic: "CSRF и обход защит"
estimated_hours: 5-6
tags: [stage-1, day-28, csrf, web-security]
created: 2026-07-05
updated: 2026-07-05
---
# День 28. CSRF и обход защит

## Цель дня

Разобрать CSRF: как формируются атаки, защита токенами, SameSite cookies, обходы.

## Темы для изучения

1. Механизм CSRF
2. CSRF-токены и их валидация
3. SameSite cookies
4. Обход защит и mitigations

## Материалы

### Локальные

- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 5/8 Уязвимости на стороне клиента - эксплуатация недостатков класса CSRF, обход SOP, правила настройки CORS/Вебинар .mp4`
- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 5/8 Уязвимости на стороне клиента - эксплуатация недостатков класса CSRF, обход SOP, правила настройки CORS/Презентация .pdf`
- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 5/8 Уязвимости на стороне клиента - эксплуатация недостатков класса CSRF, обход SOP, правила настройки CORS/DZ_4 .zip`
- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 5/8 Уязвимости на стороне клиента - эксплуатация недостатков класса CSRF, обход SOP, правила настройки CORS/Readme_DZ_4 .txt`

### Внешние

- [portswigger.net](https://portswigger.net/web-security/csrf)
- [owasp.org](https://owasp.org/www-community/attacks/csrf)
- [cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)

## Практические задания

- [ ] Создать CSRF-страницу для учебного действия
- [ ] Обойти простую CSRF-защиту
- [ ] Проверить политику SameSite
- [ ] Запатчить уязвимость

## Write-up

- Какие защиты CSRF обходил?
- Как SameSite влияет на атаку?
- Ключевые находки/команды:
- Следующие шаги:

## Ссылки

- Stage 1 detailed: [[roadmap/stage-1-detailed|Stage 1 — Основы]]
- Предыдущий день: [[daily/stage-1/day-27|День 27]]
- Следующий день: [[daily/stage-1/day-29|День 29]]
- Stage 1 index: [[daily/stage-1/index|Stage 1 — Daily Index]]

## Статус

- [ ] Начат
- [ ] В процессе
- [ ] Завершён
