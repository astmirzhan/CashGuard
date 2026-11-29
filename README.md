<div align="center">

<img src="docs/readme/banner.png" alt="CashGuard: finds cash-discipline violations in checkout camera video" width="100%" />

# CashGuard — нарушения кассовой дисциплины по видео

**Загружаешь запись с камеры кассы — получаешь тип нарушения, таймкод, кадры-доказательства и пункт нормы НБРК.**

<p align="center">
  <img src="https://img.shields.io/badge/Built_for-ForteBank_Datathon_26-951B4C?style=for-the-badge" alt="Built for ForteBank Datathon 26" />
  <img src="https://img.shields.io/badge/License-Apache_2.0-2ea44f?style=for-the-badge" alt="Apache 2.0" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Qwen2.5--VL-32B_AWQ-615CED?style=for-the-badge" alt="Qwen2.5-VL-32B AWQ" />
  <img src="https://img.shields.io/badge/vLLM-local_inference-30A2FF?style=for-the-badge" alt="vLLM" />
  <img src="https://img.shields.io/badge/FastAPI-0.115-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/OpenCV-frames-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV" />
  <img src="https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js 16" />
  <img src="https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker Compose" />
</p>

</div>

---

## 🏦 Что это

Сервис принимает запись с камеры кассового узла, находит эпизоды, похожие на нарушения кассовой дисциплины, и для каждого показывает тип, таймкод, три кадра-доказательства и пункт нормы НБРК. Это подсказка проверяющему, а не юридическое заключение: сервис оценивает только то, что видно на видео.

| | |
| --- | --- |
| **Для кого** | Внутренний контроль банка: вместо часов записей — список эпизодов с таймкодами |
| **Что находит** | 10 типов нарушений из Правил НБРК [№ 231](https://adilet.zan.kz/rus/docs/V1900019680) и [№ 14](https://adilet.zan.kz/rus/docs/V2000020075) |
| **Где работает** | Полностью локально: видео не уходит во внешние AI-сервисы, переносится во внутренний контур через Docker Compose |
| **Скорость** | Ролик 42 с — около 5 с на одной GPU A40 |

## 📱 Интерфейс

<img src="docs/readme/screens.png" alt="Загрузка записи и ход анализа в интерфейсе CashGuard" width="100%" />

## 🔁 Схема

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#fbe4ec", "primaryTextColor": "#3a0d22", "primaryBorderColor": "#951B4C", "lineColor": "#951B4C", "secondaryColor": "#ffd5e2", "tertiaryColor": "#fff5f8", "fontFamily": "monospace"}}}%%
flowchart LR
  A["🎥 Видео .mov<br/>с камеры кассы"] --> B["🖼️ Кадры 1 FPS<br/>OpenCV"]
  B --> C["🪟 Окна 8 с<br/>шаг 4 с"]
  C --> D["🤖 Qwen2.5-VL-32B<br/>10 вопросов «да/нет»<br/>на окно"]
  D --> E["📏 P(«Да») ≥ порог<br/>из logprobs"]
  E --> F["🧩 Склейка соседних окон<br/>→ таймкод"]
  F --> G["📸 3 кадра-доказательства<br/>+ пункт нормы НБРК"]
  G --> H["✅ Вердикт<br/>violation / no_violation"]
```

**Почему вопросы «да/нет».** Модель не пишет список нарушений сама: по каждому окну бэкенд задаёт 10 закрытых вопросов, по одному на правило, и берёт вероятность ответа «Да» из logprobs. Решение — число с порогом, а тип нарушения и пункт нормы всегда берутся из базы правил `backend/rules_kb.json`, поэтому модель не может выдумать нарушение или статью.

## 📊 Результаты

Прогон через API на всех 42 размеченных видео хакатона, единый порог 0.5:

| Метрика | Значение |
| --- | --- |
| Вердикт верный | 24 / 42 |
| Нарушение найдено | 14 / 22 |
| Верный тип и время ±3 с | 6 / 22 |
| Ложные тревоги на чистых видео | 10 / 20 |
| Максимальное время на видео | 89 с (лимит 300 с) |

Лучше всего находятся наглядные события: личные вещи на столе, деньги без присмотра, посторонний через незакрытую дверь. Нарушения «по бездействию» (не проверил документ, не пересчитал) пока почти не видны.

Отдельно мы дообучили **Qwen2.5-VL-7B через QLoRA** (304 клипа). Результат отрицательный: модель выучила формат ответа, но не решение, поэтому в сервисе работает 32B без дообучения. Код обучения лежит в `ml/`.

## 🚨 Что распознаётся

| Нарушение | Норма |
| --- | --- |
| Приём наличных без идентификации клиента | № 231, п. 19 |
| Нет пересчёта или проверки подлинности | № 231, п. 19, 20 |
| Неполная выдача наличных | № 231, п. 31 |
| Деньги или инкассаторская сумка без присмотра | № 231, п. 20 |
| Два клиента одновременно, смешивание денег | № 231, п. 20, 21 |
| Кассир покинул рабочее место | № 231, п. 22 |
| Открытый сейф или ключ в замке | № 231, п. 20 |
| Незакрытая дверь кассового узла | № 14, п. 8 |
| Личные вещи на кассовом столе | № 231, п. 12 |
| Клиент ушёл до конца пересчёта | № 231, п. 20 |

## 🛠️ Запуск

Нужны Docker, NVIDIA Container Toolkit и GPU с 48 ГБ памяти (A40, L40S, A6000).

```bash
git clone https://github.com/astmirzhan/CashGuard.git && cd CashGuard
export API_KEY="<свой-ключ>"
docker compose up --build -d     # Qwen2.5-VL-32B-AWQ + API :8080 + интерфейс :3000
```

На GPU-поде RunPod: `bash deploy/runpod.sh setup`, затем `bash deploy/runpod.sh start`.

API: `POST /api/v1/analyze` (видео) → `job_id`, затем `GET /api/v1/jobs/{job_id}` до статуса `done`. Все запросы с заголовком `X-API-Key`.

## 📁 Структура

```
backend/   FastAPI: очередь задач, окна → VLM → правила → вердикт, база правил rules_kb.json
frontend/  Next.js: загрузка, ход анализа, таймлайн нарушений, карточки с кадрами
ml/        датасет, обучение QLoRA, мёрж адаптера
deploy/    запуск на RunPod, оценка и калибровка порогов
```

## 👥 Команда

- **[astmirzhan](https://github.com/astmirzhan)**: инференс и QA-режим на Qwen2.5-VL-32B, калибровка порогов, оценка на размеченных видео, деплой на RunPod, интерфейс.
- **[xJam-byte](https://github.com/xJam-byte)**: первая версия и обучение модели.

Оригинальный репозиторий команды: [xJam-byte/Datathon_analysis_of_comp_vision](https://github.com/xJam-byte/Datathon_analysis_of_comp_vision).

## 📄 Лицензия

Apache 2.0, совместима с лицензией Qwen2.5-VL.

<div align="center">

**CashGuard** · ForteBank Datathon 26 · подсказка проверяющему, а не приговор 🏦

</div>
