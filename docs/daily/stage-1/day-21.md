---
title: "День 21. DNS spoofer на Python"
stage: 1
day: 21
topic: "DNS spoofer на Python"
estimated_hours: 5-6
tags: [stage-1, day-21, python, scapy, dns-spoof, mitm]
created: 2026-07-05
updated: 2026-07-05
---
# День 21. DNS spoofer на Python

## Цель дня

Реализовать DNS-spoofing утилиту на Python, понять принципы ответов DNS и защиту от подмены.

## Темы для изучения

1. DNS-запросы и ответы
2. NetfilterQueue/Scapy для подмены
3. Перенаправление доменов
4. DNSSEC и митигации

## Материалы

### Локальные

- `/Volumes/Develop/Study/hacking/Udemy - Learn Python & Ethical Hacking From Scratch (5.2024)/07 - Writing a DNS Spoofer/003 Introduction to DNS Spoofing.mp4`
- `/Volumes/Develop/Study/hacking/Udemy - Learn Python & Ethical Hacking From Scratch (5.2024)/07 - Writing a DNS Spoofer/001 Intercepting Packets - Creating a Proxy.mp4`
- `/Volumes/Develop/Study/hacking/Udemy - Learn Python & Ethical Hacking From Scratch (5.2024)/07 - Writing a DNS Spoofer/002 Converting Packets to Scapy Packets.mp4`
- `/Volumes/Develop/Study/hacking/Udemy - Learn Python & Ethical Hacking From Scratch (5.2024)/07 - Writing a DNS Spoofer/004 Filtering DNS Responses.mp4`

### Внешние

- [scapy.readthedocs.io](https://scapy.readthedocs.io/)
- [wiki.debian.org](https://wiki.debian.org/Bind9)
- [www.cloudflare.com](https://www.cloudflare.com/learning/dns/dns-security/)

## Практические задания

- [ ] Написать DNS-spoofer на Python
- [ ] Перенаправить запрос к учебному домену в лаборатории
- [ ] Проверить работу на жертве
- [ ] Описать защитные меры

## Write-up

- Как работает подмена DNS?
- Какие ограничения у атаки?
- Ключевые находки/команды:
- Следующие шаги:

## Ссылки

- Stage 1 detailed: [[roadmap/stage-1-detailed|Stage 1 — Основы]]
- Предыдущий день: [[daily/stage-1/day-20|День 20]]
- Следующий день: [[daily/stage-1/day-22|День 22]]
- Stage 1 index: [[daily/stage-1/index|Stage 1 — Daily Index]]

## Статус

- [ ] Начат
- [ ] В процессе
- [ ] Завершён
