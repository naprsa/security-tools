---
title: "Stage 1 — Фундамент"
stage: 1
duration_days: 40
goal: "Заложить сетевые основы, Linux, базовые Python security tools и веб-безопасность"
tags: [stage-1, roadmap, networking, linux, web-security, python-tools]
created: 2026-07-05
updated: 2026-07-05
---

# Stage 1 — Фундамент

## Цель

Перестроить мышление с «как написать» на «как сломать и защитить». Заложить сетевые основы, Linux, базовые Python security tools и фундаментальную веб-безопасность.

## Блоки

| Блок | Дни | Темы |
|------|-----|------|
| Сети и протоколы | 1-8 | OSI/TCP-IP, HTTP/HTTPS, DNS/DHCP/ARP, Nmap, Wireshark, Python-сканеры |
| Linux fundamentals | 9-15 | Shell, bash scripting, логи, OverTheWire Bandit, LPE Linux basics |
| Python security tools | 16-22 | MAC changer, network scanner, ARP spoofer, packet sniffer, DNS spoofer |
| Веб-безопасность — основы | 23-34 | OWASP Top 10, SQLi, XSS, CSRF, XXE, SSRF, IDOR, Auth, API/GraphQL |
| Secure development & code review | 35-40 | ASVS, Testing Guide, SAST/DAST, Python-уязвимости |

## Тудулист по дням

### Сети и протоколы

- [ ] [[daily/stage-1/day-1|День 1. OSI и TCP/IP стек]]
- [ ] [[daily/stage-1/day-2|День 2. HTTP/HTTPS в деталях]]
- [ ] [[daily/stage-1/day-3|День 3. DNS, DHCP, ARP]]
- [ ] [[daily/stage-1/day-4|День 4. Nmap и базовое сканирование]]
- [ ] [[daily/stage-1/day-5|День 5. Wireshark: анализ трафика]]
- [ ] [[daily/stage-1/day-6|День 6. Python port scanner на asyncio/sockets]]
- [ ] [[daily/stage-1/day-7|День 7. Python + scapy: ARP, DNS, HTTP-запросы]]
- [ ] [[daily/stage-1/day-8|День 8. TryHackMe Pre-Security + Network Fundamentals]]

### Linux fundamentals

- [ ] [[daily/stage-1/day-9|День 9. Shell, пайпы, grep/awk/sed]]
- [ ] [[daily/stage-1/day-10|День 10. Процессы, права, сервисы]]
- [ ] [[daily/stage-1/day-11|День 11. Анализ логов Linux]]
- [ ] [[daily/stage-1/day-12|День 12. Bash scripting]]
- [ ] [[daily/stage-1/day-13|День 13. OverTheWire Bandit 1-15]]
- [ ] [[daily/stage-1/day-14|День 14. OTUS Модуль 3: LPE Linux теория]]
- [ ] [[daily/stage-1/day-15|День 15. Практика LPE Linux на .ova-образах OTUS]]

### Python security tools

- [ ] [[daily/stage-1/day-16|День 16. MAC changer на Python]]
- [ ] [[daily/stage-1/day-17|День 17. Network scanner на Python + scapy]]
- [ ] [[daily/stage-1/day-18|День 18. ARP spoofer на Python]]
- [ ] [[daily/stage-1/day-19|День 19. ARP spoof detector]]
- [ ] [[daily/stage-1/day-20|День 20. Packet sniffer на Python]]
- [ ] [[daily/stage-1/day-21|День 21. DNS spoofer на Python]]
- [ ] [[daily/stage-1/day-22|День 22. Обзор и рефакторинг Python-tools]]

### Веб-безопасность — основы

- [ ] [[daily/stage-1/day-23|День 23. OWASP Top 10 2021: обзор]]
- [ ] [[daily/stage-1/day-24|День 24. SQL Injection: виды и эксплуатация]]
- [ ] [[daily/stage-1/day-25|День 25. SQLi: автоматизация и NoSQL/ORM]]
- [ ] [[daily/stage-1/day-26|День 26. XSS: Reflected, Stored, DOM-based]]
- [ ] [[daily/stage-1/day-27|День 27. CSP bypass и advanced XSS]]
- [ ] [[daily/stage-1/day-28|День 28. CSRF и обход защит]]
- [ ] [[daily/stage-1/day-29|День 29. SSRF и XXE]]
- [ ] [[daily/stage-1/day-30|День 30. IDOR и небезопасная загрузка файлов]]
- [ ] [[daily/stage-1/day-31|День 31. Аутентификация: JWT]]
- [ ] [[daily/stage-1/day-32|День 32. Аутентификация: OAuth 2.0 / OpenID Connect]]
- [ ] [[daily/stage-1/day-33|День 33. API security и GraphQL]]
- [ ] [[daily/stage-1/day-34|День 34. Практика на PortSwigger Academy]]

### Secure development & code review

- [ ] [[daily/stage-1/day-35|День 35. OWASP ASVS и Testing Guide]]
- [ ] [[daily/stage-1/day-36|День 36. Secure SDLC]]
- [ ] [[daily/stage-1/day-37|День 37. Python-уязвимости: SSTI, pickle, deserialization]]
- [ ] [[daily/stage-1/day-38|День 38. Path traversal, command injection, dependency vulns]]
- [ ] [[daily/stage-1/day-39|День 39. SAST/DAST: semgrep, bandit, safety, Trivy]]
- [ ] [[daily/stage-1/day-40|День 40. Code review на реальных примерах]]

## Контрольные точки

- [ ] 50+ заданий PortSwigger Academy
- [ ] 10+ уровней OverTheWire Bandit
- [ ] OTUS Модули 1, 2, часть 3, начало 5
- [ ] 2-3 Python security tools на GitHub
- [ ] 3 write-ups

## Связи

- Предыдущий stage: [[roadmap/stage-0-detailed|Stage 0 — Подготовка]]
- Следующий stage: [[roadmap/stage-2-detailed|Stage 2 — Core Pentesting + AD]]
- Вернуться: [[Start here]]
