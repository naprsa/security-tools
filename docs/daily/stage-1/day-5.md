---
title: "День 5. Wireshark: анализ трафика"
stage: 1
day: 5
topic: "Wireshark: анализ трафика"
estimated_hours: 5-6
tags: [stage-1, day-5, wireshark, pcap, traffic-analysis]
created: 2026-07-05
updated: 2026-07-05
---
# День 5. Wireshark: анализ трафика

## Цель дня

Научиться захватывать и фильтровать трафик в Wireshark, выделять полезные поля и диагностировать сетевые проблемы.

## Темы для изучения

1. Интерфейс захвата и capture filters
2. Display filters (ip, tcp, http, dns)
3. Следование TCP-стримам
4. Извлечение файлов и учётных данных

## Материалы

### Локальные

- `/Volumes/Develop/Study/hacking/Дэниел Г. Грэм Этичный хакинг. Практическое руководство по взлому 2022.pdf`
- `/Volumes/Develop/Study/hacking/Мессье Рик - Изучение Kali Linux - 2018.pdf` — главы по Kali и инструментам

### Внешние

- [www.wireshark.org](https://www.wireshark.org/docs/wsug_html/)
- [www.wireshark.org](https://www.wireshark.org/docs/man-pages/wireshark-filter.html)

## Практические задания

- [ ] Захватить 100 пакетов при открытии сайта
- [ ] Применить фильтры `ip.addr`, `tcp.port`, `http`
- [ ] Следовать TCP-stream и найти HTTP-запрос
- [ ] Проанализировать DNS-запросы и ответы

## Write-up

- Какие фильтры использовал чаще всего?
- Что удалось увидеть в трафике?
- Ключевые находки/команды:
- Следующие шаги:

## Ссылки

- Stage 1 detailed: [[roadmap/stage-1-detailed|Stage 1 — Основы]]
- Предыдущий день: [[daily/stage-1/day-4|День 4]]
- Следующий день: [[daily/stage-1/day-6|День 6]]
- Stage 1 index: [[daily/stage-1/index|Stage 1 — Daily Index]]

## Статус

- [ ] Начат
- [ ] В процессе
- [ ] Завершён
