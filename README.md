<div align="center">

# Moshi

Полностью бесплатный ИИ-компаньон и агент для Windows

[![Download](assets/badges/badge_download.svg)](https://github.com/AlexGridin/Moshi/releases/latest)
[![Free](assets/badges/badge_free.svg)](https://github.com/AlexGridin/Moshi/releases/latest)
[![Windows](assets/badges/badge_windows.svg)](https://github.com/AlexGridin/Moshi)
[![Built with Rust](assets/badges/badge_rust.svg)](https://github.com/AlexGridin/Moshi)
[![Telegram](assets/badges/badge_telegram.svg)](https://t.me/AlxeGridin)

<br/>

<img src="assets/preview_avatars_17.png" width="880" alt="Moshi — 17 Live2D моделей" />

</div>

---

## Что внутри

- **Сделано на Rust** — один закрытый файл `Moshi.exe` (`8.14 MB`), минимум нагрузки, без установщика и строго одно окно на панели задач.
- **Live2D-оверлей без рамок** — прозрачный фон поверх любых окон, мигание, дыхание, эмоции и точный липсинк под речь.
- **17 Live2D-моделей** — аниме-девочки, Акено (фембой) и другие образы + импорт своих `.zip`.
- **Живые голоса** — 10 тембров речи и 5 характеров в окне **«Сознание»**.
- **Агент на Windows** — файлы, терминал, окна, буфер обмена, мышь/клавиатура и 4 режима доступа (`Запрос проверки`, `Обычный`, `Авто`, `Турбо`).
- **Мульти-ключи и сеть** — авто-переключение при `429` и автоматическое восстановление после обрыва интернета без перезапуска.
- **4 темы оформления** — `Graphite Noir`, `Nordic Slate`, `Velvet Dusk`, `Porcelain Studio`.
- **Полностью бесплатно** — без подписок и платных ограничений.

<div align="center">
<img src="assets/preview_overlay.png" width="820" alt="Moshi Live2D Overlay" />
<br/><br/>
<img src="assets/preview_permissions.png" width="820" alt="Moshi Local Permissions" />
</div>

---

## Где взять бесплатные API-ключи и как добавить

> Подробный **видео-тутор** закреплён в Telegram-канале: **[t.me/AlxeGridin](https://t.me/AlxeGridin)**

### 1. Где получить ключ бесплатно
- **Google AI Studio (Gemini — лучшее для чата и живых голосов):**
  1. Откройте [aistudio.google.com/apikey](https://aistudio.google.com/apikey) и войдите через Google-аккаунт.
  2. Нажмите **Create API key** → скопируйте готовый ключ (бесплатный лимит, карта не нужна).
- **OpenRouter (резерв с бесплатными моделями):**
  Откройте [openrouter.ai/keys](https://openrouter.ai/keys), создайте ключ и выберите модели с меткой `:free`.
- **Локально без ключей и интернета:**
  Подойдут **Ollama** (`http://localhost:11434/v1`) или **LM Studio** (`http://localhost:1234/v1`).

### 2. Как подключить ключ в Moshi (если ключ уже есть)
1. Откройте вкладку **«Ключи»** в левом меню.
2. Нажмите кнопку **`+ Добавить ключ`** справа вверху.
3. Выберите пресет (**`Google AI`**, **`OpenRouter`**, **`OpenAI`**, **`DeepSeek`**, **`Ollama`**, **`LM Studio`** или **`Свой URL`**) и вставьте ключ — всё сохраняется автоматически.
4. Оставьте **«Активная модель» → `Автовыбор`**: при лимите `429` или обрыве сети Moshi сам переключится на следующий ключ.

---

## Версии

| Версия | Что изменилось |
| :--- | :--- |
| **`v0.1`** | Первый прототип чата и базовый вывод модели |
| **`v0.5`** | Live2D-анимация, мимика, липсинк, голосовой режим, 10 тембров и 5 характеров |
| **`v0.8`** | 17 Live2D-моделей, свои цвета субтитров, 4 темы и импорт `.zip` |
| **`v1.0`** | Написано на `Rust`, 4 режима доступа агента, авто-failover при `429`, авто-восстановление сети, защита от дублей окон (`8.14 MB`) |

---

## Модели (17)

- **Аниме-девочки:** Камелия (`Camellya`), Фуга (`Tingyun`), Искорка (`Sparkle`), Март 7 (`March 7th`), Белль (`Belle ZZZ`), Фувака (`Fuwaka`), Снежана (`Ice Girl`), Гань Юй (`Ganyu Maid`), Энджи (`Angel Dog`), Хохо (`Huohuo`), Хакуко (`Hakuko`), Мику (`Miku`), Ливероид (`LiveroiD`), Эпсилон (`Epsilon`), Пуэра (`Puerincatenis`), Тоска (`Tosca`)
- **Другой образ:** Акено (`Фембой` — отдельный персонаж с мужским родом и сладким голосом)

---

## Тембры и характеры

- **Тембры (10):** `Лёгкий` · `Тёплый` · `Реалистичный` · `Придурковатый` · `Бархатный` · `Деловой` · `Милый` · `Дерзкий` · `Тихий` · `Сладкий (Фембой)`
- **Характеры (5):** `Приятная и тёплая` · `Живая и остроумная` · `Пошлая и игривая` · `Спокойная и мягкая` · `Собранный ассистент`

---

## Хоткеи

- **`Ctrl + Shift + X`** — экстренно остановить фоновую задачу агента.
- **`Alt` (удерживать)** — клик сквозь модель по окнам за ней.
- **Колесо мыши по модели** — изменить размер.
- **`Ctrl + K`** — палитра команд в меню.
- **`Ctrl + N`** — новый диалог.

---

## Установка (Windows 10 / 11)

1. Скачайте **`Moshi.exe`** из [**Releases → Moshi v1.0**](https://github.com/AlexGridin/Moshi/releases/latest).
2. Запустите файл (установщик не требуется).
3. Откройте **«Ключи»** и добавьте свой API-ключ по инструкции выше.

---

## FAQ

<details>
<summary><b>Это правда бесплатно?</b></summary>
Да, сама программа полностью бесплатная. Вы подключаете свои API-ключи (в том числе бесплатные ключи Google AI Studio или локальную Ollama).
</details>

<details>
<summary><b>Что делать, если пропал интернет?</b></summary>
Перезапускать не нужно — программа сама сбрасывает зависшие соединения и кулдауны, когда сеть возвращается.
</details>

<details>
<summary><b>Можно ли добавить свою Live2D-модель?</b></summary>
Да: <b>«Аватары» → «Импорт .zip»</b> и выберите архив с <code>.model3.json</code>.
</details>

<details>
<summary><b>Где следить за обновлениями и туторами?</b></summary>
В моём Telegram-канале: <a href="https://t.me/AlxeGridin"><b>t.me/AlxeGridin</b></a>.
</details>

---

<div align="center">

**Telegram:** [t.me/AlxeGridin](https://t.me/AlxeGridin) · **GitHub:** [github.com/AlexGridin](https://github.com/AlexGridin)

</div>
