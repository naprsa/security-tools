---
title: "День 3. DNS, DHCP, ARP"
stage: 1
day: 3
topic: "DNS, DHCP, ARP"
estimated_hours: 5-6
tags: [stage-1, day-3, dns, dhcp, arp, network-protocols]
created: 2026-07-05
updated: 2026-07-05
---
# День 3. DNS, DHCP, ARP

## Цель дня

Понять принципы работы DNS, DHCP, ARP, типичные уязвимости и способы их эксплуатации/защиты.

## Темы для изучения

1. DNS: записи, зоны, dig/nslookup
2. DHCP: lease, spoofing
3. ARP: таблица, spoofing, poisoning
4. MitM на канальном уровне

## Материалы

### Локальные

- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 2/5 Атаки на сетевые протоколы (STP, CDP, DHCP)/Вебинар.mp4`
- `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/Модуль 2/5 Атаки на сетевые протоколы (STP, CDP, DHCP)/Презентация.pdf`
- `/Volumes/Develop/Study/hacking/Udemy - Learn Python & Ethical Hacking From Scratch (5.2024)/07 - Writing a DNS Spoofer/001 Intercepting Packets - Creating a Proxy.mp4`
- `/Volumes/Develop/Study/hacking/Udemy - Learn Python & Ethical Hacking From Scratch (5.2024)/11 - Writing an ARP Spoof Detector/001 Running Python Programs on Windows.mp4`

### Внешние

- [portswigger.net](https://portswigger.net/web-security/ssrf)
- [www.cloudflare.com](https://www.cloudflare.com/learning/dns/what-is-dns/)
- [www.practicalnetworking.net](https://www.practicalnetworking.net/series/arp/arp-basics/)

## Практические задания

- [ ] Выполнить `dig`/`nslookup` для разных типов записей
- [ ] Посмотреть ARP-таблицу и понять её структуру
- [ ] Проанализировать DHCP-захват в Wireshark
- [ ] Составить схему атаки ARP-spoofing

## Write-up

- Какой протокол оказался сложнее всего?
- Какие атаки возможны на каждом протоколе?
- Ключевые находки/команды:
- Следующие шаги:

## Ссылки

- Stage 1 detailed: [[roadmap/stage-1-detailed|Stage 1 — Основы]]
- Предыдущий день: [[daily/stage-1/day-2|День 2]]
- Следующий день: [[daily/stage-1/day-4|День 4]]
- Stage 1 index: [[daily/stage-1/index|Stage 1 — Daily Index]]

## Статус

- [ ] Начат
- [ ] В процессе
- [ ] Завершён
