# Roadmap: Senior Python Backend Developer → Application Security / Ethical Hacking

> Версия 2.0 — реалистичный таймлайн с учётом бэкграунда разработчика.
> Формат общения: 2-4 часа в день, 5-6 дней в неделю.
> Главная цель: **Application Security Engineer / Web App Penetration Tester** через 18-24 месяца.

---

## Executive Summary

С твоим бэкграундом (6+ лет Python backend) самый быстрый и безопасный путь — не в «этичного хакера» с нуля, а в **Application Security** или **Web App Penetration Testing**. Эти роли ценят умение читать код, понимать архитектуру и писать автоматизацию.

**Реалистичные зарплатные ориентиры (USA / remote / EU):**

| Роль | Junior | Mid | Senior |
|------|--------|-----|--------|
| Application Security Engineer | $80-110k | $110-150k | $150-220k+ |
| Web App Penetration Tester | $65-90k | $90-130k | $130-180k |
| DevSecOps Engineer | $90-120k | $120-160k | $160-220k+ |

> **Note:** $130-200k сразу — возможно, но только при переходе внутри компании или с сильным портфолио. Для новичка реальнее рассчитывать на $80-120k в первой роли, с ростом через год.

---

## Phase 0: Интеграция имеющегося материала (Неделя 0)

У тебя уже есть курс **OTUS «Пентест. Инструменты и методы проникновения в действии (2026)»**. Это современный, практический курс с лабораториями. Используй его как основу, а не собирай знания по кусочкам.

### Структура курса OTUS (по модулям):

| Модуль | Тема | Когда проходить |
|--------|------|-----------------|
| 1 | Введение, threat modeling, OSINT, настройка лаборатории | Неделя 0-1 |
| 2 | Сетевая безопасность, IDS/IPS, атаки на протоколы | Месяц 1-2 |
| 3 | Безопасность Windows/Linux, LPE, привилегии | Месяц 2-3 |
| 4 | Active Directory, Kerberos, NTLM-Relay, ADCS, FreeIPA | Месяц 4-6 |
| 5 | Веб-безопасность: SQLi, XSS, CSRF, XXE, SSRF, OAuth/JWT/SAML, API/GraphQL | Месяц 1-7 (параллельно) |
| 6 | Социальная инженерия, Kubernetes, оценка результата пентеста | Месяц 8-10 |

### Порядок работы с курсом:

1. **Смотри видео на 1.5x скорости** — фиксируй главное.
2. **Проходи практику на предоставленных .ova-образах** — не просто смотри.
3. **Делай домашние задания** и пиши write-ups.
4. **Не пытайся пройти всё подряд** — используй курс как каркас, дополняя внешними ресурсами.

---

## Phase 1: Фундамент (Месяцы 1-4)

### Цель
Перестроить мышление с «как написать» на «как сломать» и «как защитить». Заложить сетевые основы, Linux, базовую веб-безопасность.

### 1.1 Сети и протоколы

**Что учить:**
- OSI / TCP/IP stack
- HTTP/HTTPS в деталях (заголовки, cookies, TLS handshake)
- DNS, DHCP, ARP, NAT
- Практика: Wireshark, Nmap, Masscan

**Ресурсы:**
- OTUS Модуль 2 (сетевые атаки, IDS/IPS)
- Professor Messer Network+ (YouTube)
- TryHackMe: «Pre-Security», «Network Fundamentals»

**Python-практика:**
- Скрипт для массового сканирования портов (asyncio + sockets)
- Анализатор PCAP с использованием scapy
- Простой DNS/HTTP-запросник для OSINT

### 1.2 Linux и командная строка

**Что учить:**
- Работа в shell, пайпы, grep/awk/sed
- Управление процессами, правами, сервисами
- Анализ логов
- Bash scripting

**Ресурсы:**
- OTUS Модуль 3 (LPE Linux)
- OverTheWire: Bandit → Leviathan → Natas
- TryHackMe: «Linux Fundamentals"

**Практика:**
- Реши 15 уровней Bandit
- Напиши bash-скрипт для автоматизации сбора системной информации

### 1.3 Веб-безопасность — основной фокус

Это твой primary specialization. Python backend-бэкграунд даёт огромное преимущество — ты уже знаешь, как устроены фреймворки, ORM, шаблонизаторы, middleware.

**Темы:**
- OWASP Top 10 2021
- SQL Injection (все виды + NoSQL/ORM-инъекции)
- XSS (Reflected, Stored, DOM-based, CSP bypass)
- CSRF, SSRF, XXE
- IDOR, небезопасная загрузка файлов
- Аутентификация/авторизация: JWT, OAuth 2.0/OpenID Connect, SAML
- API security: REST, GraphQL

**Ресурсы:**
- **PortSwigger Web Security Academy** — главный бесплатный ресурс
- **OTUS Модуль 5** — веб-уязвимости (SQLi, XSS, CSRF, XXE, SSRF, API, GraphQL)
- OWASP WebGoat, Juice Shop, DVWA
- TryHackMe: «OWASP Top 10", "Web Fundamentals"

**Python-практика:**
- Автоматизируй поиск SQLi/XSS на тестовых лабах
- Напиши скрипт для JWT security analysis
- Создай простой Burp Suite extension (Python + Jython) или ZAP addon

### 1.4 Безопасная разработка и code review

Используй свою сильную сторону.

**Что учить:**
- Secure SDLC
- OWASP ASVS (Application Security Verification Standard)
- OWASP Testing Guide
- Типичные уязвимости Python-приложений: SSTI, unsafe pickle, pickle/deserialization, path traversal, command injection, dependency vulnerabilities
- SAST/DAST: semgrep, bandit, safety, owasp dependency-check, Trivy

**Ресурсы:**
- OWASP ASVS 4.0
- OWASP Testing Guide 4.2
- Книга: «The Web Application Hacker's Handbook» (устаревает, но база отличная)
- Книга: «Real-World Bug Hunting» (Peter Yaworski)

### Phase 1 — контрольные точки

- [ ] Пройдены 50+ заданий PortSwigger Academy
- [ ] Решено 10+ уровней OverTheWire Bandit
- [ ] Пройдены уроки OTUS Модулей 1, 2, часть 3, 5
- [ ] Создан GitHub-репозиторий с 2-3 Python security tools
- [ ] Написано 3 write-up по лабораториям

---

## Phase 2: Core Pentesting & Active Directory (Месяцы 5-9)

### Цель
Получить практику на реалистичных средах. Сфокусироваться на вебе и AD — двух самых востребованных направлениях.

### 2.1 Продвинутая веб-безопасность

**Темы:**
- Business logic flaws
- Race conditions
- Advanced SSRF / XXE / SSTI
- OAuth 2.0 / OIDC / SAML атаки
- WebSocket security
- CSP bypass techniques
- Modern authentication flaws

**Ресурсы:**
- OTUS Модуль 5 (продолжение)
- HackTheBox / TryHackMe: web-ориентированные машины
- PortSwigger Academy: advanced topics
- CTF: PicoCTF, Hack The Box CTF

**Python-практика:**
- Фаззер для API-эндпоинтов
- Автоматизация тестирования JWT/OAuth
- Скрипт для поиска IDOR

### 2.2 Active Directory Pentesting

AD — огромный рынок. Для backend-разработчика поначалу непривычно, но даёт сильное конкурентное преимущество.

**Темы:**
- AD architecture: domains, trusts, forests, GPO
- Enumeration: BloodHound, ldapdomaindump
- Credential attacks: AS-REP Roasting, Kerberoasting
- NTLM relay, LLMNR/NBT-NS poisoning
- Kerberos delegation abuse
- ADCS (Active Directory Certificate Services) attacks
- Lateral movement, persistence

**Ресурсы:**
- OTUS Модуль 4 (полностью)
- TryHackMe: «Active Directory" paths
- HackTheBox: AD-машины
- Практические лаборатории: VulnHub «Active Directory" boxes

**Практика:**
- Разверни домен в VirtualBox/VMware
- Пройди хотя бы 3-5 AD-лабораторий
- Задокументируй полную цепочку атаки

### 2.3 Отчётность и методология

Критически важный навык, который часто игнорируют.

**Что учить:**
- PTES (Penetration Testing Execution Standard)
- OWASP Testing Guide
- Структура pentest report: executive summary, technical findings, remediation, CVSS
- Как писать proof-of-concept (PoC)

**Ресурсы:**
- OTUS Модуль 6 (оценка результата пентеста)
- Образцы реальных отчётов из bug bounty write-ups
- Шаблоны pentest reports

**Практика:**
- Для каждой пройденной лабы пиши мини-отчёт
- Оформи 1-2 профессиональных pentest report по пройденным машинам

### Phase 2 — контрольные точки

- [ ] Пройдены уроки OTUS Модулей 4 и 5
- [ ] 20+ машин HackTheBox / TryHackMe
- [ ] 3-5 Active Directory лабораторий
- [ ] 5 профессиональных write-up/отчётов
- [ ] Созданы 5+ Python security tools/scripts

---

## Phase 3: Специализация и сертификации (Месяцы 10-16)

### Цель
Выбрать primary track, подготовиться к сертификации, начать публично доказывать навыки.

### 3.1 Выбор специализации

На основе своих предпочтений выбери **один** primary track:

| Track | Подходит, если... | Целевая роль |
|-------|-------------------|--------------|
| **Web App Security** | Нравится ломать приложения, понимать логику | AppSec Engineer, Web Pentester |
| **Active Directory / Internal Pentest** | Нравится сети, Windows, домены | Internal Pentester, Red Team Junior |
| **DevSecOps / Cloud Security** | Хочешь остаться ближе к разработке | DevSecOps Engineer, Cloud Security Engineer |
| **Bug Bounty Hunter** | Гибкий график, хочешь работать на себя | Independent Researcher |

> **Рекомендация для тебя:** Primary = **Web App Security / AppSec**. Secondary = **DevSecOps/Cloud** или **AD Pentest**. Это лучше монетизирует Python-бэкграунд.

### 3.2 Сертификации

Без сертификатов сложно пройти HR-фильтры. Бюджетный подход:

| Сертификация | Стоимость | Сложность | Когда брать |
|--------------|-----------|-----------|-------------|
| **eJPT** (INE/eLearnSecurity) | ~$200 | Junior | Месяц 10-12 |
| **PNPT** (TCM Security) | ~$300 | Junior-Mid | Месяц 12-16 |
| **OSCP** (Offensive Security) | ~$1600+ | Mid | Месяц 14-20 |
| **OSWE** (Offensive Security) | ~$1600+ | Web-focused Mid | Месяц 16-22 |
| **BSCP** (PortSwigger) | ~$99 | Web-focused | Месяц 12-16 |

> **Стратегия:** Начни с eJPT или PNPT для подтверждения базы. OSCP — долгосрочная цель. OSWE/BSCP — если идёшь в AppSec/Web Pentest.

### 3.3 Bug Bounty — поздний старт

Не начинай bug bounty раньше, чем уверенно найдёшь SQLi/XSS/IDOR в лабораториях. Иначе выгорание.

**Стратегия:**
- Начни в месяц 10-12
- Выбери 2-3 программы с широким scope
- Фокусируйся на одном типе уязвимости за раз
- Веди профессиональную документацию

**Платформы:**
- HackerOne
- Bugcrowd
- Intigriti
- Open Bug Bounty

### 3.4 Облака и DevSecOps

Для AppSec Engineer это must-have.

**Темы:**
- AWS/Azure/GCP базовые сервисы (IAM, S3, EC2, Lambda)
- Container security: Docker, Kubernetes
- CI/CD security
- Infrastructure as Code (Terraform) security
- SAST/DAST в пайплайнах

**Ресурсы:**
- OTUS Модуль 6 (Kubernetes security)
- TryHackMe: «Cloud Security" rooms
- AWS Free Tier + vulnerable-by-design labs (CloudGoat, flaws.cloud)
- Kubernetes Goat

**Python-практика:**
- Плагин для CI/CD, который сканирует зависимости
- Скрипт для аудита AWS IAM/S3
- Автоматизация запуска security scanners

### Phase 3 — контрольные точки

- [ ] Получена первая сертификация (eJPT / PNPT / BSCP)
- [ ] 3-5 действительных bug bounty submissions
- [ ] Пройдены cloud security лаборатории
- [ ] GitHub-портфолио с 8-10 проектами
- [ ] 10+ технических статей/write-ups

---

## Phase 4: Переход в профессию (Месяцы 17-24)

### Цель
Найти первую роль в безопасности.

### 4.1 Целевые позиции

**Первые роли (наиболее реалистичные):**
- Application Security Engineer
- Web Application Penetration Tester
- Security Engineer (Product Security)
- Junior / Associate Penetration Tester
- DevSecOps Engineer

**Где искать:**
- LinkedIn (фильтр по «Application Security")
- Indeed, Glassdoor, Wellfound (AngelList)
- Специализированные: infosec-jobs.com, cybercoders.com
- Russian-speaking: Хабр Карьера, getmatch, moikrug

### 4.2 Портфолио

Должно включать:
- GitHub с Python security tools
- Write-ups CTF / HackTheBox / TryHackMe
- Bug bounty reports (anonymized)
- Технический блог (Medium, Telegraph, личный сайт)
- Примеры code review / secure development guidelines

### 4.3 Подготовка к интервью

**Технические темы:**
- Walkthrough найденной уязвимости
- Live code review на уязвимости
- Архитектурный анализ безопасности
- Объяснение OWASP Top 10 на практике
- Описание pentest methodology

**Behavioral:**
- Почему перешёл из разработки
- Как объясняешь риски бизнесу
- Примеры этических дилемм

### 4.4 Нетворкинг

- Локальные OWASP chapters
- Конференции: OFFZONE, Zero Nights, PHDays (RU), DEF CON, Black Hat (EN)
- Discord/ Telegram: Russian-speaking infosec communities
- LinkedIn: коннекти с AppSec / Pentesters

### Phase 4 — контрольные точки

- [ ] Подготовлено резюме под security-роли
- [ ] Создано портфолио
- [ ] Пройдено 10+ технических интервью
- [ ] Получен оффер или контракт

---

## Ключевые принципы успеха

### 1. Используй Python-компетенцию
- Пиши security tools
- Автоматизируй рутину
- Показывай, что разработчик может и ломать, и защищать
- Code review — твоё главное конкурентное преимущество

### 2. Практика > Теория
- 70% времени — hands-on
- 20% — чтение/видео
- 10% — нетворкинг/письменность

### 3. Не пытайся охватить всё
- Primary: Web App Security / AppSec
- Secondary: AD или Cloud/DevSecOps
- Остальное — позже

### 4. Пиши write-ups
- Это лучшее доказательство навыков
- Тренирует отчётность
- Помогает на интервью

### 5. Сертификации — инвестиция
- Без них сложнее пройти HR
- Начни с дешёвых (eJPT/PNPT/BSCP)
- OSCP — долгосрочная цель

---

## Использование OTUS-курса в роадмапе

| Месяц | Что проходить в OTUS | Параллельно |
|-------|----------------------|-------------|
| 1 | Модуль 1 (введение, лабы, OSINT) | TryHackMe Pre-Security, Bandit |
| 1-2 | Модуль 2 (сети, IDS/IPS, атаки) | PortSwigger basics, Nmap |
| 2-3 | Модуль 3 (Windows/Linux LPE) | TryHackMe Linux/Windows Fundamentals |
| 3-7 | Модуль 5 (веб-безопасность) | PortSwigger Academy, Juice Shop, WebGoat |
| 4-6 | Модуль 4 (Active Directory) | TryHackMe AD paths, HackTheBox AD boxes |
| 7-10 | Модуль 6 (SE, K8s, отчётность) | Cloud labs, bug bounty |

> **Важно:** OTUS даёт структуру, но для глубины по вебу проходи PortSwigger Academy параллельно. Для AD — TryHackMe + HackTheBox.

---

## Бюджет

### Бесплатно
- PortSwigger Web Security Academy
- TryHackMe free rooms
- HackTheBox free tier
- OverTheWire
- OWASP resources
- YouTube: IppSec, John Hammond, LiveOverflow, NetworkChuck

### Минимальные вложения
- Домен + хостинг блога: ~$30/год
- eJPT / PNPT / BSCP: $200-300
- OSCP: ~$1600 (отложить на позже)
- TryHackMe Premium / HackTheBox Academy: ~$10-15/мес

---

## Риски и как их мягчить

| Риск | Мягчение |
|------|----------|
| Выгорание от перегрузки | Меньше целей, больше глубины |
| Нет результатов в bug bounty | Не начинать раньше месяца 10; смотреть на обучение, не на деньги |
| Отсутствие сертификатов | eJPT/PNPT/BSCP как первые шаги |
| Конкуренция без security-опыта | Дифференциация через Python + code review + AppSec |
| Финансовый провал | Не увольняться сразу; совмещать обучение с текущей работой |

---

## Success Metrics

### Количественные
- 100+ заданий PortSwigger Academy
- 30+ машин HackTheBox / TryHackMe
- 5+ Active Directory лабораторий
- 3-5 bug bounty submissions
- 15+ Python security tools/scripts на GitHub
- 12+ технических write-ups
- 1 сертификация (eJPT/PNPT/BSCP)

### Качественные
- Уверенное проведение веб-пентеста
- Умение писать professional pentest report
- Способность объяснять риски бизнесу
- Понимание secure development lifecycle
- Готовность к интервью на AppSec / Pentest роли

---

## Итоговая рекомендация

1. **Не стремись стать «универсальным хакером»**. С твоим бэкграундом выгоднее войти через AppSec / Web App Pentesting.
2. **Используй OTUS-курс как скелет**, но дополняй PortSwigger Academy, TryHackMe, HackTheBox.
3. **Не увольняйся сразу** — совмещай обучение с работой первые 12-18 месяцев.
4. **Начни публично писать** через 2-3 месяца обучения — блог/GitHub критичны для портфолио.
5. **OSCP — не цель, а инструмент**. Накопи на него после первой сертификации.

---

*Роадмап составлен с учётом реалистичных сроков, имеющегося курса OTUS 2026 и максимальной монетизации Python/backend-бэкграунда.*
