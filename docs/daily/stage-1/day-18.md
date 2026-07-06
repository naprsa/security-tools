---
title: "День 18. ARP spoofer на Python"
stage: 1
day: 18
topic: "ARP spoofer на Python"
estimated_hours: 5-6
tags: [stage-1, day-18, python, scapy, arp-spoof, mitm]
created: 2026-07-05
updated: 2026-07-05
---
# День 18. ARP spoofer на Python

## Цель дня

Реализовать ARP-spoofing утилиту на Python, понять механизм MitM на канальном уровне и научиться восстанавливать ARP-таблицы.

## Темы для изучения

1. Протокол ARP и таблица соседей
2. Отправка поддельных ARP-ответов через scapy
3. Перехват трафика
4. Восстановление таблиц после атаки

## Материалы

### Локальные

- `/Volumes/Develop/Study/hacking/Udemy - Learn Python & Ethical Hacking From Scratch (5.2024)/05 - Writing an ARP Spoofer/001 What is ARP Spoofing.mp4`
- `/Volumes/Develop/Study/hacking/Udemy - Learn Python & Ethical Hacking From Scratch (5.2024)/05 - Writing an ARP Spoofer/002 Intercepting Data in a Network Using arpspoof.mp4`
- `/Volumes/Develop/Study/hacking/Udemy - Learn Python & Ethical Hacking From Scratch (5.2024)/05 - Writing an ARP Spoofer/003 Creating an ARP Response.mp4`
- `/Volumes/Develop/Study/hacking/Udemy - Learn Python & Ethical Hacking From Scratch (5.2024)/05 - Writing an ARP Spoofer/004 Sending ARP Responses.mp4`

### Внешние

- [scapy.readthedocs.io](https://scapy.readthedocs.io/)
- [www.practicalnetworking.net](https://www.practicalnetworking.net/series/arp/arp-spoofing/)
- [linux.die.net](https://linux.die.net/man/8/arpspoof)

## Практические задания

- [ ] Написать ARP-spoofer на scapy
- [ ] Провести MitM в изолированной сети
- [ ] Перехватить HTTP-запрос с помощью wireshark/скрипта
- [ ] Реализовать восстановление ARP-таблиц

## Write-up

- Как работает ARP-spoofing в коде?
- Какие следы оставляет атака?
- Ключевые находки/команды:
- Следующие шаги:

## Ссылки

- Stage 1 detailed: [[roadmap/stage-1-detailed|Stage 1 — Основы]]
- Предыдущий день: [[daily/stage-1/day-17|День 17]]
- Следующий день: [[daily/stage-1/day-19|День 19]]
- Stage 1 index: [[daily/stage-1/index|Stage 1 — Daily Index]]

## Статус

- [ ] Начат
- [ ] В процессе
- [ ] Завершён
