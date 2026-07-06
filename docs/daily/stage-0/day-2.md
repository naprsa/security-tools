---
title: "День 2. Установка VirtualBox и Kali Linux"
stage: 0
day: 2
topic: "VirtualBox, Kali Linux, сетевые режимы VM, базовая настройка"
estimated_hours: 5
tags: [stage-0, day-2, kali, virtualbox, lab]
created: 2026-07-05
updated: 2026-07-05
---
# День 2. Установка VirtualBox и Kali Linux

## Цель дня

Развернуть изолированную виртуальную лабораторию на VirtualBox/VMware с Kali Linux, снапшотами и сетевыми режимами для безопасных тестов.

## Темы для изучения

1. VirtualBox: NAT, bridged, host-only, internal
2. Установка и обновление Kali Linux
3. Снапшоты и rollback-стратегия
4. Базовый инструментарий Kali

## Материалы

### Локальные

- `/Volumes/Develop/Study/hacking/Udemy - Complete Ethical Hacking & Cybersecurity Course with Python (12.2024)/2 - Creating a Virtual Lab/2 -2_Installing Windows and kali linux on Virtual Box.mp4`
- `/Volumes/Develop/Study/hacking/Udemy - Complete Ethical Hacking & Cybersecurity Course with Python (12.2024)/2 - Creating a Virtual Lab/4 -4_Some Basic Command of Kali linux.mp4`
- `/Volumes/Develop/Study/hacking/Udemy - Learn Python & Ethical Hacking From Scratch (5.2024)/01 - Introduction/010 The Terminal & Linux Commands.mp4`
- `/Volumes/Develop/Study/hacking/Udemy - Learn Python & Ethical Hacking From Scratch (5.2024)/01 - Introduction/009 Basic Overview of Kali Linux.mp4`
### Внешние

- [www.virtualbox.org](https://www.virtualbox.org/wiki/Downloads)
- [www.kali.org](https://www.kali.org/get-kali/)
- [www.kali.org](https://www.kali.org/docs/)
- [docs.vmware.com](https://docs.vmware.com/)

## Практические задания

- [ ] Установить VirtualBox или VMware
- [ ] Импортировать/установить Kali и обновить: `sudo apt update && sudo apt full-upgrade -y`
- [ ] Создать снапшот `base-clean`
- [ ] Настроить host-only/internal network для изолированных лаб
- [ ] Проверить `nmap`, `wireshark`, `burpsuite`, `firefox`

## Write-up

- Что нового узнал о сетевых режимах ВМ?
- С какими сложностями столкнулся при установке?
- Ключевые находки/команды:
- Следующие шаги по настройке лаборатории:

## Ссылки

- Stage 0 detailed: [[roadmap/stage-0-detailed|Stage 0 — Подготовка]]
- Предыдущий день: [[daily/stage-0/day-1|День 1]]
- Следующий день: [[daily/stage-0/day-3|День 3]]
- Stage 0 index: [[daily/stage-0/index|Stage 0 — Daily Index]]

## Статус

- [ ] Начат
- [ ] В процессе
- [ ] Завершён
