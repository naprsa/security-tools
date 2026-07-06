---
title: "Materials Map"
description: "Инвентарь обучающих материалов: что оставили, что вырезали, как разведены дубли"
tags: [materials, inventory, roadmap, planning]
created: 2026-07-05
updated: 2026-07-05
---

# Materials Map

## Оставленные материалы

| Источник                                                                          | Объём   | Уровень            | Роль в роадмапе                            | Локальный путь                                                                                                    |     |
| --------------------------------------------------------------------------------- | ------- | ------------------ | ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------- | --- |
| **OTUS «Пентест. Инструменты и методы проникновения в действии (2026)»**          | ~67 ч   | Средний            | Главный скелет                             | `/Volumes/Develop/Study/hacking/[OTUS] Пентест. Инструменты и методы проникновения в действии (2026)/`            |     |
| **Udemy — Learn Python & Ethical Hacking From Scratch (5.2024)**                  | ~22 ч   | Начинающий         | Быстрый старт + базовые Python-tools       | `/Volumes/Develop/Study/hacking/Udemy - Learn Python & Ethical Hacking From Scratch (5.2024)/`                    |     |
| **Udemy — Complete Ethical Hacking & Cybersecurity Course with Python (12.2024)** | ~12.5 ч | Начинающий         | Вспомогательный fallback + уникальные темы | `/Volumes/Develop/Study/hacking/Udemy - Complete Ethical Hacking & Cybersecurity Course with Python (12.2024)/`   |     |
| **StationX — Complete Python 3 Ethical Hacking Zero To Mastery (2020)**           | ~8 ч    | Начинающий-средний | Уникальные инструменты                     | `/Volumes/Develop/Study/hacking/[StationX] Complete Python 3 Ethical Hacking Course Zero To Mastery (2020) [En]/` |     |
| **Дэниел Г. Грэм — Этичный хакинг. Практическое руководство по взлому (2022)**    | PDF     | Теория+практика    | Справочник по методологии                  | `/Volumes/Develop/Study/hacking/Дэниел Г. Грэм Этичный хакинг. Практическое руководство по взлому 2022.pdf`       |     |
| **Эбнер Ю. — Этичный хакинг (2025)**                                              | PDF     | Теория+практика    | Современный справочник                     | `/Volumes/Develop/Study/hacking/Эбнер Ю. - Этичный хакинг (Мировой компьютерный бестселлер) - 2025.pdf`           |     |
| **Д. Януччи — Изучаем SQL за месяц (2020)**                                       | PDF     | SQL-база           | Подготовка к SQLi-модулю                   | `/Volumes/Develop/Study/hacking/Д.Януччи. Изучаем SQL за месяц, занимаясь один час в день.pdf`                    |     |


## Разведение дублей: Udemy Complete 2024 vs StationX vs Udemy Scratch

**Правило**: основной трек Python-tools — **Udemy Learn Scratch (2024)**. Остальные используются только для уникальных тем или fallback.

| Тема                                 | Основной источник   | Fallback            | Уникальное дополнение                          |
| ------------------------------------ | ------------------- | ------------------- | ---------------------------------------------- |
| Kali / lab setup                     | Udemy Learn Scratch | Udemy Complete 2024 | —                                              |
| MAC changer                          | Udemy Learn Scratch | Udemy Complete 2024 | —                                              |
| Network scanner                      | Udemy Learn Scratch | Udemy Complete 2024 | —                                              |
| ARP spoofer                          | Udemy Learn Scratch | Udemy Complete 2024 | **ARP Spoofer Detector** — Udemy Complete 2024 |
| Packet sniffer                       | Udemy Learn Scratch | Udemy Complete 2024 | —                                              |
| DNS spoofer                          | Udemy Learn Scratch | —                   | —                                              |
| File interceptor                     | Udemy Learn Scratch | —                   | —                                              |
| Code injector / BeEF                 | Udemy Learn Scratch | —                   | —                                              |
| Bypassing HTTPS                      | Udemy Learn Scratch | —                   | —                                              |
| Keylogger                            | Udemy Learn Scratch | Udemy Complete 2024 | —                                              |
| Backdoor / reverse shell             | Udemy Learn Scratch | Udemy Complete 2024 | —                                              |
| Packaging / deployment / persistence | Udemy Learn Scratch | Udemy Complete 2024 | —                                              |
| Website hacking / crawler            | Udemy Learn Scratch | Udemy Complete 2024 | —                                              |
| Login bypass                         | Udemy Learn Scratch | Udemy Complete 2024 | —                                              |
| Vulnerability scanner                | Udemy Learn Scratch | Udemy Complete 2024 | —                                              |
| Threaded SSH bruteforcer             | StationX            | —                   | StationX unique                                |
| Hash cracker (MD5/SHA1)              | StationX            | —                   | StationX unique                                |
| Botnet C2 simulation                 | StationX            | —                   | StationX unique                                |
| Email scraper                        | StationX            | —                   | StationX unique                                |

## Когда что смотреть

- **Ты забыл базовый Python или Kali** → Udemy Learn Scratch
- **Нужен конкретный инструмент, которого нет в Scratch** → StationX или Udemy Complete 2024
- **Нужна структура и методология** → OTUS + книги Грэма/Эбнера
- **Готовишься к SQLi** → Януччи (SQL refresh) + OTUS Модуль 5

## Внешние ресурсы

- [PortSwigger Web Security Academy](https://portswigger.net/web-security)
- [TryHackMe](https://tryhackme.com/)
- [Hack The Box](https://www.hackthebox.com/)
- [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/)
- [OWASP](https://owasp.org/)
- [Professor Messer Network+](https://www.professormesser.com/network-plus/n10-008/n10-008-training-course/)
