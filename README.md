# 👋 Hi! I'm a Software Developer

---

## 🚀 About Me

Software developer focused on **practical tooling and automation**. I build self-contained utilities that solve real, everyday problems - file management, system administration, developer workflows - and I write most of them twice: in **Python** and in **Rust**. Clean web UIs, zero unnecessary dependencies, single-file executables. My background includes industrial automation (programming controllers in JavaScript) and enterprise infrastructure, which taught me to make tools that are reliable and simple enough for anyone to use.

---

## 💼 What I Do

- Design and development of **cross-platform utilities** in Python and Rust
- **Self-contained desktop tools** with local web UIs - no Electron, no bloat, one file to run
- **MCP servers for AI agents:** 69 tools across two servers, published to the Official MCP Registry
- **Automation of routine tasks:** batch file operations, system cleanup, service monitoring
- **Developer tooling:** regex testing, HTTP client, JSON utilities, diff, hashing
- **Industrial automation:** Wiren Board controllers, wb-rules engine (JavaScript ES5), sensors, relay control
- System-level Windows programming: registry, services, startup, UAC, native dialogs

---

## 🛠 Tech Stack

### Languages

[![Languages](https://skillicons.dev/icons?i=py,rust,js,cs,bash,powershell&theme=dark)](https://skillicons.dev)

### Networking & Systems

[![Systems](https://skillicons.dev/icons?i=windows,linux,debian,nginx,git,bash&theme=dark)](https://skillicons.dev)

### Tools & Platforms

[![Tools](https://skillicons.dev/icons?i=docker,visualstudio,vscode,github,unity,raspberrypi&theme=dark)](https://skillicons.dev)

---

## 🎯 Key Skills

- **Development:** Python, Rust (including from-scratch implementations: regex engine, SHA-256/MD5/SHA-1/SHA-512, JSON parser), JavaScript (ES5/ES6), C#/.NET, PowerShell, Bash
- **Desktop tooling:** local web UIs, single-file executables, native Windows dialogs, UAC, heartbeat auto-shutdown
- **Industrial Automation:** Wiren Board (wb-rules), Modbus, sensor integration, I/O signal tables
- **System Administration:** Windows Server (AD, GPO, roaming profiles), Linux, SSH
- **Web Services:** Apache, Nginx, Samba
- **Networking:** DNS, IPv6, TCP/IP, Cisco Packet Tracer
- **DevOps:** Git, GitHub, Docker, CI fundamentals

---

## 🔨 Projects

Standalone utilities ship **two implementations (Python + Rust) in a single repository**. Ready-to-run `.exe` files are in **Releases**.

### 🧰 Hubs - everything in one window

| Project | What's inside |
|---|---|
| [**Net Tools**](https://github.com/AtomikSage/net-tools) | network center: DNS test, port scanner, LAN discovery, Wi-Fi, connection quality, speed test, SSL check, IP/WHOIS, WoL |
| [**Admin Tools**](https://github.com/AtomikSage/admin-tools) | admin center: startup, services, hosts file, password generator, env editor, battery report |
| [**File Tools**](https://github.com/AtomikSage/file-tools) | file center: duplicates, batch rename, temp cleaner, PDF/DOCX, metadata, encoding converter, file splitter |
| [**Dev Tools**](https://github.com/AtomikSage/dev-tools) | developer hub: Regex, HTTP, JSON, Diff, Hash, DEC↔HEX, Timestamp, JWT Decoder, Color Converter |

### 🌐 Network

| Project | Description |
|---|---|
| [**Network Tester**](https://github.com/AtomikSage/network-tester) | speed test of 20 DNS providers, one-click DNS setup |
| [**Port Scanner**](https://github.com/AtomikSage/port-scanner) | host/subnet port scanner, presets, CSV export |
| [**LAN Discovery**](https://github.com/AtomikSage/lan-discovery) | who's on the network: IP, hostname, MAC, vendor, ping |
| [**Wi-Fi Analyzer**](https://github.com/AtomikSage/wifi-analyzer) | nearby networks, signal, 2.4 GHz channel usage |
| [**Wake-on-LAN**](https://github.com/AtomikSage/wake-on-lan) | wake PCs over the network, device list, availability check |
| [**Network Fixer**](https://github.com/AtomikSage/network-fixer) | Windows network diagnostics (DNS + IPv6) |

### 🛡 Administration

| Project | Description |
|---|---|
| [**Startup Manager**](https://github.com/AtomikSage/startup-manager) | autostart: registry, folders, task scheduler; reversible disabling |
| [**Service Watchdog**](https://github.com/AtomikSage/service-watchdog) | Windows service monitoring, auto-restart on failure |
| [**Hosts Editor**](https://github.com/AtomikSage/hosts-editor) | hosts file editor: profiles, backups, DNS flush |
| [**Password Generator**](https://github.com/AtomikSage/password-generator) | cryptographic passwords (BCryptGenRandom / secrets) |

### 📁 Files & Documents

| Project | Description |
|---|---|
| [**Duplicate Finder**](https://github.com/AtomikSage/duplicate-finder) | duplicate file search via SHA-256, groups, auto-select |
| [**Batch Renamer**](https://github.com/AtomikSage/batch-renamer) | batch file renaming by pattern with preview |
| [**Temp Cleaner**](https://github.com/AtomikSage/temp-cleaner) | temp file cleanup, auto-UAC, skipped-files report |
| [**Office Meta Cleaner**](https://github.com/AtomikSage/office-meta-cleaner) | metadata removal from docx/xlsx/pptx |
| [**PDF ↔ DOCX Converter**](https://github.com/AtomikSage/pdf-docx-converter) | Word COM and LibreOffice engines |
| [**DEC ↔ HEX Converter**](https://github.com/AtomikSage/dec-hex-converter) | batch conversion, history |

### 🤖 AI / MCP

| Project | Description |
|---|---|
| [**win-admin-mcp**](https://github.com/AtomikSage/win-admin-mcp) | MCP server giving AI agents real sysadmin powers on Windows: 24 system tools - services, startup, processes, scheduled tasks, screenshot, power. Single file, zero dependencies |
| [**win-toolkit-mcp**](https://github.com/AtomikSage/win-toolkit-mcp) | Companion to win-admin-mcp: 17 file, disk, hosts and Windows network tools - disk health, duplicate finder, hosts editor, Wi-Fi, DNS, WoL. Single file, zero dependencies |
| [**net-admin-mcp**](https://github.com/AtomikSage/net-admin-mcp) | 30 network diagnostics tools for AI agents: ping, port scans, DNS benchmarks, speed test, SSL, traceroute, WHOIS. Cross-platform, published in the Official MCP Registry |
| [**dev-tools-mcp**](https://github.com/AtomikSage/dev-tools-mcp) | 18 developer toolbox tools for AI agents: JSON, base64/URL, JWT, regex, hashes, timestamps, colors, cron, diff. Cross-platform, published in the Official MCP Registry |

### 👨‍💻 Development

| Project | Description |
|---|---|
| [**Regex Tester**](https://github.com/AtomikSage/regex-tester) | match & group highlighting; the Rust version has a custom regex engine built from scratch |
| [**HTTP Tester**](https://github.com/AtomikSage/http-tester) | mini-Postman: request → status, headers, timing |
| [**JSON Toolkit**](https://github.com/AtomikSage/json-toolkit) | formatting, validation, minification, JSON→CSV, Base64 |
| [**Diff Viewer**](https://github.com/AtomikSage/diff-viewer) | line-by-line text comparison with highlights |
| [**Hash Tool**](https://github.com/AtomikSage/hash-tool) | MD5/SHA-1/SHA-256/SHA-512 of text and files, reference check |

> 💡 Rust versions are a single `.exe` with no dependencies: download from **Releases** and run.
> Web UI on `localhost`, no console window, the app shuts itself down when you close the tab.

---

## 🏆 Achievements

- Developed and deployed **industrial automation system** for office premises on Wiren Board controllers (motion/light sensors, relay control, work-hours scenarios)
- Deployed **Windows Server domain infrastructure** with AD, GPO, and roaming profiles from scratch
- Set up **Apache web server** and **Samba file server** in enterprise environment
- Built a full portfolio of **29 open-source projects**, most in two languages each (Python + Rust)
- Published **four MCP servers** for AI agents: net-admin-mcp and dev-tools-mcp are in the Official MCP Registry, all are listed on the Glama catalog

---

## 📈 Currently Learning

- Advanced Rust patterns and async programming
- Kubernetes and container orchestration
- Network automation with Python (Netmiko, NAPALM)
- Security best practices and hardening

---

## 📊 GitHub Stats

<div align="center">

![Stats](https://raw.githubusercontent.com/AtomikSage/github-stats/generated/overview.svg#gh-dark-mode-only)
![Stats](https://raw.githubusercontent.com/AtomikSage/github-stats/generated/overview.svg#gh-light-mode-only)

![Streak](https://streak-stats.demolab.com?user=AtomikSage&theme=github-dark&hide_border=true&date_format=j%20M%5B%20Y%5D&v=20261224)

![Top Langs](https://raw.githubusercontent.com/AtomikSage/github-stats/generated/languages.svg#gh-dark-mode-only)
![Top Langs](https://raw.githubusercontent.com/AtomikSage/github-stats/generated/languages.svg#gh-light-mode-only)

</div>

---

<div align="center">

*Always open to new challenges and interesting projects!* 🚀

</div>

---
---

# 🇷🇺 Русская версия

## 🚀 Обо мне

Разработчик ПО, специализация - **практичные инструменты и автоматизация**. Делаю самодостаточные утилиты, решающие реальные повседневные задачи: работа с файлами, администрирование системы, рабочие процессы разработчика. Большинство проектов пишу дважды - на **Python** и на **Rust**. Аккуратные веб-интерфейсы, ноль лишних зависимостей, один исполняемый файл. За плечами - промышленная автоматизация (программирование контроллеров на JavaScript) и корпоративная инфраструктура: это научило меня делать надёжные инструменты, которыми может пользоваться кто угодно.

---

## 💼 Чем занимаюсь

- Проектирование и разработка **кроссплатформенных утилит** на Python и Rust
- **Самодостаточные десктопные инструменты** с локальным веб-интерфейсом - без Electron, без лишнего веса, один файл для запуска
- **MCP-серверы для AI-агентов:** 69 инструментов в двух серверах, публикация в Official MCP Registry
- **Автоматизация рутины:** пакетные операции с файлами, очистка системы, мониторинг служб
- **Инструменты разработчика:** тестер регулярных выражений, HTTP-клиент, JSON-утилиты, сравнение текстов, хеширование
- **Промышленная автоматизация:** контроллеры Wiren Board, движок wb-rules (JavaScript ES5), датчики, управление реле
- Системное программирование под Windows: реестр, службы, автозагрузка, UAC, нативные диалоги

---

## 🎯 Ключевые навыки

- **Разработка:** Python, Rust (в том числе реализации с нуля: regex-движок, SHA-256/MD5/SHA-1/SHA-512, JSON-парсер), JavaScript (ES5/ES6), C#/.NET, PowerShell, Bash
- **Десктопные инструменты:** локальные веб-интерфейсы, однофайловые .exe, нативные диалоги Windows, UAC, автоотключение по heartbeat
- **Промышленная автоматизация:** Wiren Board (wb-rules), Modbus, интеграция датчиков, таблицы сигналов I/O
- **Системное администрирование:** Windows Server (AD, GPO, перемещаемые профили), Linux, SSH
- **Веб-сервисы:** Apache, Nginx, Samba
- **Сети:** DNS, IPv6, TCP/IP, Cisco Packet Tracer
- **DevOps:** Git, GitHub, Docker, основы CI

---

## 🔨 Проекты

Отдельные утилиты - в двух реализациях (**Python** + **Rust**) в одном репозитории. Готовый `.exe` - в **Releases**.

### 🧰 Хабы - всё в одном окне

| Проект | Что внутри |
|---|---|
| [**Net Tools**](https://github.com/AtomikSage/net-tools) | сетевой центр: DNS-тест, сканер портов, обнаружение устройств, Wi-Fi, качество канала, тест скорости, SSL, IP/WHOIS, WoL |
| [**Admin Tools**](https://github.com/AtomikSage/admin-tools) | админ-центр: автозагрузка, службы, hosts, генератор паролей, редактор переменных среды, отчёт о батарее |
| [**File Tools**](https://github.com/AtomikSage/file-tools) | файловый центр: дубли, переименование, очистка, PDF/DOCX, метаданные, кодировки, разрезание файлов |
| [**Dev Tools**](https://github.com/AtomikSage/dev-tools) | хаб разработчика: Regex, HTTP, JSON, Diff, Hash, DEC↔HEX, Timestamp, JWT Decoder, Color Converter |

### 🌐 Сеть

| Проект | Описание |
|---|---|
| [**Network Tester**](https://github.com/AtomikSage/network-tester) | тест скорости 20 DNS-провайдеров, установка DNS одним кликом |
| [**Port Scanner**](https://github.com/AtomikSage/port-scanner) | сканер портов хоста/подсети, пресеты, экспорт CSV |
| [**LAN Discovery**](https://github.com/AtomikSage/lan-discovery) | кто в сети: IP, имя, MAC, производитель, пинг |
| [**Wi-Fi Analyzer**](https://github.com/AtomikSage/wifi-analyzer) | сети вокруг, сигнал, загруженность каналов 2.4 ГГц |
| [**Wake-on-LAN**](https://github.com/AtomikSage/wake-on-lan) | пробуждение ПК по сети, список устройств, проверка доступности |
| [**Network Fixer**](https://github.com/AtomikSage/network-fixer) | диагностика сети Windows (DNS + IPv6) |

### 🛡 Администрирование

| Проект | Описание |
|---|---|
| [**Startup Manager**](https://github.com/AtomikSage/startup-manager) | автозагрузка: реестр, папки, планировщик; обратимое отключение |
| [**Service Watchdog**](https://github.com/AtomikSage/service-watchdog) | мониторинг служб Windows, автоперезапуск при падении |
| [**Hosts Editor**](https://github.com/AtomikSage/hosts-editor) | редактор hosts: профили, бэкапы, flush DNS |
| [**Password Generator**](https://github.com/AtomikSage/password-generator) | криптостойкие пароли (BCryptGenRandom / secrets) |

### 📁 Файлы и документы

| Проект | Описание |
|---|---|
| [**Duplicate Finder**](https://github.com/AtomikSage/duplicate-finder) | поиск дублей файлов по SHA-256, группы, авторазметка |
| [**Batch Renamer**](https://github.com/AtomikSage/batch-renamer) | массовое переименование по шаблону с предпросмотром |
| [**Temp Cleaner**](https://github.com/AtomikSage/temp-cleaner) | очистка временных файлов, авто-UAC, отчёт о пропущенных |
| [**Office Meta Cleaner**](https://github.com/AtomikSage/office-meta-cleaner) | очистка метаданных из docx/xlsx/pptx |
| [**PDF ↔ DOCX Converter**](https://github.com/AtomikSage/pdf-docx-converter) | движки Word COM и LibreOffice |
| [**DEC ↔ HEX Converter**](https://github.com/AtomikSage/dec-hex-converter) | пакетный перевод, история |

### 🤖 AI / MCP

| Проект | Описание |
|---|---|
| [**win-admin-mcp**](https://github.com/AtomikSage/win-admin-mcp) | MCP-сервер: AI-агенты получают права администратора Windows - 24 системных инструмента: службы, автозагрузка, процессы, задачи, скриншот, питание. Один файл, ноль зависимостей |
| [**win-toolkit-mcp**](https://github.com/AtomikSage/win-toolkit-mcp) | Спутник win-admin-mcp: 17 инструментов для файлов, дисков, hosts и Windows-сети - здоровье дисков, поиск дублей, редактор hosts, Wi-Fi, DNS, WoL. Один файл, ноль зависимостей |
| [**net-admin-mcp**](https://github.com/AtomikSage/net-admin-mcp) | 30 инструментов сетевой диагностики для AI-агентов: ping, скан портов, DNS-бенчмарки, тест скорости, SSL, трассировка, WHOIS. Кроссплатформенный, опубликован в Official MCP Registry |
| [**dev-tools-mcp**](https://github.com/AtomikSage/dev-tools-mcp) | 18 инструментов разработчика для AI-агентов: JSON, base64/URL, JWT, regex, хэши, таймстемпы, цвета, cron, diff. Кроссплатформенный, опубликован в Official MCP Registry |

### 👨‍💻 Разработка

| Проект | Описание |
|---|---|
| [**Regex Tester**](https://github.com/AtomikSage/regex-tester) | подсветка совпадений и групп; в Rust-версии свой regex-движок с нуля |
| [**HTTP Tester**](https://github.com/AtomikSage/http-tester) | мини-Postman: запрос → статус, заголовки, время |
| [**JSON Toolkit**](https://github.com/AtomikSage/json-toolkit) | форматирование, валидация, минификация, JSON→CSV, Base64 |
| [**Diff Viewer**](https://github.com/AtomikSage/diff-viewer) | построчное сравнение текстов с подсветкой |
| [**Hash Tool**](https://github.com/AtomikSage/hash-tool) | MD5/SHA-1/SHA-256/SHA-512 текста и файлов, сверка с эталоном |

> 💡 Rust-версии - один `.exe` без зависимостей: скачал из **Releases** и запустил.
> Веб-интерфейс на `localhost`, консоль не показывается, при закрытии вкладки программа выключается сама.

---

## 🏆 Достижения

- Разработал и внедрил **систему промышленной автоматизации** офисных помещений на контроллерах Wiren Board (датчики движения/освещения, управление реле, сценарии по рабочему времени)
- Развернул **доменную инфраструктуру Windows Server** с AD, GPO и перемещаемыми профилями с нуля
- Настроил **веб-сервер Apache** и **файловый сервер Samba** в корпоративной среде
- Собрал портфолио из **29 open-source проектов**, большинство - на двух языках (Python + Rust)
- Опубликовал **четыре MCP-сервера** для AI-агентов: net-admin-mcp и dev-tools-mcp - в Official MCP Registry, все представлены в каталоге Glama

---

## 📈 Сейчас изучаю

- Продвинутые паттерны Rust и асинхронное программирование
- Kubernetes и оркестрацию контейнеров
- Сетевую автоматизацию на Python (Netmiko, NAPALM)
- Практики безопасности и hardening

---

## 📊 Статистика GitHub

<div align="center">

![Stats](https://raw.githubusercontent.com/AtomikSage/github-stats/generated/overview.svg#gh-dark-mode-only)
![Stats](https://raw.githubusercontent.com/AtomikSage/github-stats/generated/overview.svg#gh-light-mode-only)

![Streak](https://streak-stats.demolab.com?user=AtomikSage&theme=github-dark&hide_border=true&date_format=j%20M%5B%20Y%5D&v=20261224)

![Top Langs](https://raw.githubusercontent.com/AtomikSage/github-stats/generated/languages.svg#gh-dark-mode-only)
![Top Langs](https://raw.githubusercontent.com/AtomikSage/github-stats/generated/languages.svg#gh-light-mode-only)

</div>

---

<div align="center">

*Всегда открыт новым вызовам и интересным проектам!* 🚀

</div>
