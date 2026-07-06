---
title: "День 4. Nmap и базовое сканирование"
stage: 1
day: 4
topic: "Nmap и базовое сканирование"
estimated_hours: 5-6
tags: [stage-1, day-4, nmap, port-scanning, recon]
created: 2026-07-05
updated: 2026-07-05
---
# День 4. Nmap и базовое сканирование

## Цель дня

Научиться выполнять целевое сканирование сети с Nmap: обнаружение хостов, портов, сервисов, ОС и базовую интерпретацию результатов.

## Темы для изучения

1. Синтаксис и типы сканирования (-sS, -sT, -sU)
2. Обнаружение сервисов и версий (-sV)
3. Скрипты NSE (-sC)
4. Обход файрволов и IDS

## Материалы

### Локальные

- `/Volumes/Develop/Study/hacking/Udemy - Learn Python & Ethical Hacking From Scratch (5.2024)/04 - Programming a Network Scanner/005 Designing an Algorithm To Discover Clients on The Same Network.mp4`
- `/Volumes/Develop/Study/hacking/Udemy - Learn Python & Ethical Hacking From Scratch (5.2024)/04 - Programming a Network Scanner/001 network-scanner.pdf`
- `/Volumes/Develop/Study/hacking/Udemy - Learn Python & Ethical Hacking From Scratch (5.2024)/04 - Programming a Network Scanner/015 Testing The Network Scanner With Python 3.mp4`
- `/Volumes/Develop/Study/hacking/Udemy - Complete Ethical Hacking & Cybersecurity Course with Python (12.2024)/15 - Developing a Vulnerability Scanner/11 -11. implementing code to discover xss in forms.mp4`
### Внешние

- [nmap.org](https://nmap.org/book/)
- [nmap.org](https://nmap.org/nsedoc/)
- [nmap.org](https://nmap.org/book/man-bypass-firewalls-ids.html)

## Практические задания

- [ ] Выполнить `nmap -sV -sC <target>` против Metasploitable
- [ ] Сравнить `-sS` и `-sT` по скорости и видимости
- [ ] Запустить 3 NSE-скрипта на найденных сервисах
- [ ] Сохранить результаты в XML/Grepable формате

## Write-up

- Какие порты/сервисы удалось найти?
- Какие флаги Nmap оказались полезны?
- Ключевые находки/команды:
- Следующие шаги:

## Ссылки

- Stage 1 detailed: [[roadmap/stage-1-detailed|Stage 1 — Основы]]
- Предыдущий день: [[daily/stage-1/day-3|День 3]]
- Следующий день: [[daily/stage-1/day-5|День 5]]
- Stage 1 index: [[daily/stage-1/index|Stage 1 — Daily Index]]

## Статус

- [ ] Начат
- [ ] В процессе
- [ ] Завершён
