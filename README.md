<div align="center">

# Привет, я Дмитрий Ледовской 👋
### AI-разработчик · Full-stack & Systems Engineer

*12+ лет в IT-инфраструктуре → разработка AI-инструментов на базе LLM, прикладного ПО и веб-платформ под ключ*

[![Website](https://img.shields.io/badge/Website-ledovskoyai.ru-FF6B00?style=for-the-badge&logo=googlechrome&logoColor=white)](https://ledovskoyai.ru)
[![Telegram](https://img.shields.io/badge/Telegram-@ledoffcomp-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/ledoffcomp)
[![hh.ru](https://img.shields.io/badge/hh.ru-Резюме_AI_разработчик-D6001C?style=for-the-badge)](https://hh.ru/resume/189f5d2fff117704180039ed1f385a4f776636)
[![Email](https://img.shields.io/badge/Email-ledoffcomp%40icloud.com-555555?style=for-the-badge&logo=icloud&logoColor=white)](mailto:ledoffcomp@icloud.com)

![Profile Views](https://komarev.com/ghpvc/?username=ledoffcomp&label=Просмотры%20профиля&color=0e75b6&style=flat-square)

</div>

---

## 🧠 Обо мне и специализации

Превращаю сложные инфраструктурные и бизнес-задачи в прикладные программные продукты. Объединяю глубокое знание реальной эксплуатации (сети, серверы, Windows/Linux, 1С, торговое оборудование, БД) с разработкой:

- **LLM и AI-интеграции:** подключение **Google Gemini API**, **OpenAI**, **DeepSeek**, локальной **Ollama**; реализация **Context Injection** (подмешивание диагностических JSON-сводок в системный промпт), **Smart Offline Fallback** и строгого JSON-вывода с **Whitelist-контролем** системных операций.
- **Системное и прикладное ПО:** утилиты на **Python (FastAPI, PyQt6)**, **C# / .NET 8 (WPF, WinForms, Windows Services)** и **Go** (WebSocket-ретрансляторы, сетевые сканеры, проксирование NVR/CCTV), упаковка в автономные `.exe` и **Docker**.
- **Full-stack и 3D Web:** **React 18/19**, **TypeScript**, **Node.js / Express**, **Three.js (GLSL-шейдеры, `.glb`-модели)**, **GSAP**, интеграция платёжных систем (**API ЮKassa v3**, webhooks, 54-ФЗ).

---

## 🛠 Технологический стек

<p align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/Google_Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Google Gemini"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React"/>
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js"/>
  <img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="Go"/>
  <img src="https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white" alt="C#"/>
  <img src="https://img.shields.io/badge/.NET_8-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt=".NET 8"/>
  <img src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white" alt="Three.js"/>
  <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/>
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux"/>
</p>

---

## 🚀 Ключевые проекты

### 🤖 AI-инструменты и диагностика
* **1C Doctor & AI Assistant** — портативная утилита аудита баз *«1С:Розница 3.0» / «1С:УНФ 3.0»* (Read-Only) на `Python` + `FastAPI` + `COM V83`. Мультипровайдерный AI-чат (`Gemini`, `OpenAI/DeepSeek`, `Ollama` + `Smart Offline Fallback`), Context Injection отчёта сканирования в системный промпт, плагинная архитектура, генерация `.bsl`-скриптов исправления, Mock-симулятор 1С и автотесты.
* **LEDOVCOMP PC Doctor v2.0 / v3.0** — Windows-утилита диагностики и лечения ПК на `C# / .NET 8 (WPF)` с расчётом **Health Score (0–100)**. Интеграция с **Google Gemini** через `PromptBuilder` со строгим JSON-планом и Whitelist из 16 безопасных операций, защита от Command Injection, карантин с откатом, анализ BSOD/АКБ и экспорт в PDF.

### 🖥 Системное ПО и бизнес-автоматизация
* **«Энергия Доступ» (NRG Remote)** — корпоративная система удалённого рабочего стола, сетевого сканирования и CCTV-мониторинга филиалов: relay-сервер на `Go 1.26` (WebSocket, RBAC, HTTP-прокси для NVR, деплой на Linux VPS 512 МБ ОЗУ) и Windows хост-агент/служба на `C# / .NET` с unit-тестами.
* [**Простая Розница (simple-retail)**](https://github.com/ledoffcomp/simple-retail) — POS-касса (РМК) и складской учёт для малого бизнеса на `React 18` + `TypeScript` + `Express` + `SQLite` + `Docker` (горячие клавиши `F1–F8`, сканер и генератор EAN-13, термопринтеры 58/80 мм, Z-отчёты, дашборд прибыли).
* [**LanFixer**](https://github.com/ledoffcomp/LanFixer) — портативная Windows-утилита на `C#` для автоматической диагностики и ремонта локальной сети, SMB-доступа и сетевых принтеров в 1 клик (службы, брандмауэр, патчи RPC `0x00000709/0x0000011b`, очередь `Spooler`).
* **VIP-Plast ERP** — десктопная ERP-система для производственного цеха на `Python` + `PyQt6` + `SQLite` + `ReportLab` (генерация PDF-накладных A5 и прямая печать через `win32print`).

### 🌐 Full-stack сервисы и 3D-веб
* **HotelFlow** — сервис бронирования отеля (`FastAPI` + `Pydantic` + `React 18` + `Chart.js`) с паттернами `Repository` и `Strategy` (динамическое ценообразование, штрафы отмены) и тестами.
* **Магазин электроники** — Full-stack e-commerce на `React 19` + `TypeScript` + `Express` с доменной ООП-архитектурой (`Strategy` по OCP, `Factory`, `Observer/EventBus`, `Repository`) и автотестами.
* **SQL Keys Visualizer** — интерактивный веб-тренажёр реляционных БД (`Vanilla JS` + SVG-кривые Безье + `Python`) для визуализации PK/FK, `ON DELETE`, `JOIN` и живой SQL-консолью с парсером.
* **Коммерческие веб-платформы:** [ledovskoyai.ru](https://ledovskoyai.ru) (`React 19`, `GSAP`, `Lenis`, `ЮKassa API v3`); портал телеком-оператора **«Глобал Алания»** (`Three.js` + GLSL-шейдеры, конструктор тарифов, симулятор CCTV); сайт-магазин **ЗТР Лелаева А. Л.** (`Three.js` 3D-модели `.glb`, СДЭК, PHP-сервер для `API ЮKassa v3` и 54-ФЗ).

---

## 📦 Публичные репозитории GitHub (автообновление)

<!-- REPOS:START -->
- [ledoffcomp/simple-retail](https://github.com/ledoffcomp/simple-retail) — POS-касса и складской учёт для малого бизнеса (`TypeScript`)
- [ledoffcomp/LanFixer](https://github.com/ledoffcomp/LanFixer) — Портативная утилита диагностики и ремонта локальной сети и сетевых принтеров Windows (`C#`)
<!-- REPOS:END -->

---

## 🎓 Сертификаты (Stepik, 2026)

* **Знакомство с Docker** — 84%, с отличием ([сертификат №3327086](https://stepik.org/cert/3327086))
* **Основы Git и GitHub** — 88%, с отличием ([сертификат №3324108](https://stepik.org/cert/3324108))
* **«Поколение Python»: курс для начинающих** ([сертификат №3320977](https://stepik.org/cert/3320977))

---

## 📊 Статистика GitHub

<div align="center">

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=ledoffcomp&show_icons=true&theme=tokyonight&hide_border=true&locale=ru)
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=ledoffcomp&layout=compact&theme=tokyonight&hide_border=true&locale=ru)

[![GitHub Streak](https://streak-stats.demolab.com?user=ledoffcomp&theme=tokyonight&hide_border=true&locale=ru)](https://git.io/streak-stats)

</div>
