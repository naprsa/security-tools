---
title: "День 35. Python security scanner для CI/CD"
stage: 3
day: 35
topic: "Python security scanner для CI/CD"
estimated_hours: 5-6
tags: [stage-3, day-35, python-security-scanner-для-ci-cd]
created: 2026-07-05
updated: 2026-07-05
---
# День 35. Python security scanner для CI/CD

## Цель дня

Разработать Python-сканер для CI/CD: проверка workflow, secrets, зависимостей, вывод отчёта.

## Темы для изучения

1. Парсинг YAML workflow
2. Поиск secrets по паттернам
3. Проверка зависимостей
4. Формирование SARIF/JSON отчёта

## Материалы

### Локальные

- `/Volumes/Develop/Study/hacking/Udemy - Learn Python & Ethical Hacking From Scratch (5.2024)/19 - Writing a Vulnerability Scanner/001 Introduction & Teaser.mp4`
- `/Volumes/Develop/Study/hacking/Udemy - Learn Python & Ethical Hacking From Scratch (5.2024)/04 - Programming a Network Scanner/005 Designing an Algorithm To Discover Clients on The Same Network.mp4`
- `/Volumes/Develop/Study/hacking/Udemy - Learn Python & Ethical Hacking From Scratch (5.2024)/04 - Programming a Network Scanner/001 network-scanner.pdf`
- `/Volumes/Develop/Study/hacking/Udemy - Learn Python & Ethical Hacking From Scratch (5.2024)/19 - Writing a Vulnerability Scanner/002 HTTP Requests - POST VS GET.mp4`
### Внешние

- [docs.github.com](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions)
- [docs.pytest.org](https://docs.pytest.org/)
- [www.oasis-open.org](https://www.oasis-open.org/committees/tc_home.php?wg_abbrev=sarif)

## Практические задания

- [ ] Написать парсер .yml workflow
- [ ] Добавить поиск hardcoded secrets
- [ ] Интегрировать проверку safety/Trivy
- [ ] Сгенерировать JSON/SARIF отчёт

## Write-up

- Какие проблемы сканер находит?
- Какие ложные срабатывания?
- Ключевые находки/команды:
- Следующие шаги:

## Ссылки

- Stage 3 detailed: [[roadmap/stage-3-detailed|Stage 3 — Специализация]]
- Предыдущий день: [[daily/stage-3/day-34|День 34]]
- Следующий день: [[daily/stage-4/day-1|День 1]]
- Stage 3 index: [[daily/stage-3/index|Stage 3 — Daily Index]]

## Статус

- [ ] Начат
- [ ] В процессе
- [ ] Завершён
