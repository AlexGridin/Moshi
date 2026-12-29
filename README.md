# Moshi

Десктопный ИИ-компаньон и автономный агент для **Windows, Linux и macOS**, написанный на **Rust** (с нативным ядром на **Blood**).

[Скачать v1.2](https://github.com/AlexGridin/Moshi/releases/latest) · [Быстрый старт с 0](#быстрый-старт-с-0) · [API-ключи](#api-ключи) · [Telegram](https://t.me/AlxeGridin)

<br/>

<img src="assets/preview_avatars_17.png" width="100%" alt="Moshi — 17 Live2D-моделей" />

## Быстрый старт с 0

Видео-тутор: **[Moshi-Setup-Tutorial-16x9.mp4](https://github.com/AlexGridin/Moshi/releases/latest/download/Moshi-Setup-Tutorial-16x9.mp4)** *(50 сек — от скачивания до живой модели на столе)*.

1. **Скачай программу и один архив моделей** из [Releases → v1.2](https://github.com/AlexGridin/Moshi/releases/latest):
   - Своя ОС: `Moshi.exe` (Windows), `Moshi-Linux-x64.AppImage` / `.deb` (Linux) или `Moshi-macOS-*.dmg` (macOS)
   - Все 17 скинов одним файлом: **`Moshi-All-17-Models.zip`** (`138.60 MB`)
2. **Установи все 17 моделей одним движением:** открой вкладку **Аватары** и просто **перетащи `Moshi-All-17-Models.zip` в окно** (или вставь через `Ctrl+V`). Программа сама распакует и подключит все 17 моделей сразу.
3. **Подключи бесплатный API-ключ:** получи ключ в [Google AI Studio](https://aistudio.google.com/apikey) → вкладка **Ключи** → **`+ Добавить ключ`** → выбери `Google AI Studio` → вставь ключ и оставь **Автовыбор**.

## Скачать

Все файлы лежат в [Releases → v1.2](https://github.com/AlexGridin/Moshi/releases/latest):

| Платформа / Пакет | Файл | Примечание |
| :--- | :--- | :--- |
| Windows 10 / 11 (`x64`) | `Moshi.exe` | Без установщика, `8.12 MB` |
| **Все 17 Live2D-моделей** | **`Moshi-All-17-Models.zip`** | Один архив (`138.60 MB`) — перетащить во вкладку «Аватары» |
| **Видео-тутор с 0** | **`Moshi-Setup-Tutorial-16x9.mp4`** | Пошаговая настройка (ключ + скины + запуск, `4.59 MB`) |
| macOS Apple Silicon (`M1–M4`) | `Moshi-macOS-arm64.dmg` | Без подписи Apple ID — см. ниже |
| macOS Intel (`x64`) | `Moshi-macOS-x64.dmg` | Без подписи Apple ID — см. ниже |
| Linux (`x64`) | `Moshi-Linux-x64.AppImage` / `.deb` | Ubuntu 22.04+ / Debian / универсальный |
| Blood Core (`Linux x64`) | `moshi-core-blood-linux-x64` | Нативное ядро на Blood (`v0.0.25`) |

- **macOS (первый запуск):** правый клик по `Moshi.app` → **Открыть**, либо в терминале `xattr -cr /Applications/Moshi.app`.
- **Linux AppImage:** `chmod +x Moshi-Linux-x64.AppImage && ./Moshi-Linux-x64.AppImage`.
- **Blood Core (Linux):** `chmod +x moshi-core-blood-linux-x64 && ./moshi-core-blood-linux-x64`.

## API-ключи

- **Google AI Studio** (бесплатно, чат + живые голоса): [aistudio.google.com/apikey](https://aistudio.google.com/apikey) → `Create API key`
- **OpenRouter** (резерв с `:free` моделями): [openrouter.ai/keys](https://openrouter.ai/keys)
- **Локально без ключей:** `Ollama` (`http://localhost:11434/v1`) или `LM Studio` (`http://localhost:1234/v1`)

Подключение: **Ключи** → **`+ Добавить ключ`** → выберите провайдера и вставьте ключ. Оставьте **Автовыбор**, чтобы при лимите `429` или обрыве сети ключи переключались сами.

## Что внутри

- **Rust + Tauri v2** — нативная сборка под Windows, Linux и macOS, авто-восстановление соединений, нативные диалоги/автозапуск/буфер обмена.
- **Blood Core (`blood-lang.org` v0.0.25)** — типизированное ядро (конфиг, роутер ключей `429`, slugify/импорт скинов, гарды безопасности и редакция секретов).
- **17 Live2D-моделей** — импорт одним файлом `Moshi-All-17-Models.zip`, одиночных `.zip`, папок или картинок через drag-and-drop / `Ctrl+V`.
- **Чат и история с шагами агента** — сохранение вызовов инструментов (`Файл`, `Терминал`, `Экран`, `Браузер`), синхронизация с оверлеем, кнопка **`Остановить`** везде и по `Esc`.
- **Оверлей без рамок** — плавный переход **`На стол` ↔ `Меню`**, прозрачный фон, мимика и липсинк под речь.
- **Голос и характеры** — 10 тембров речи и 5 пресетов характера.
- **Агент на ПК** — файлы, терминал, окна, буфер обмена и 4 режима доступа (`Запрос проверки`, `Обычный`, `Авто`, `Турбо`).
- **4 темы интерфейса** — `Graphite Noir`, `Nordic Slate`, `Velvet Dusk`, `Porcelain Studio`.

<img src="assets/preview_overlay.png" width="100%" alt="Moshi Live2D Overlay" />

## Управление

| Клавиша | Действие |
| :--- | :--- |
| `Ctrl + Shift + X` | Экстренно остановить задачу агента |
| `Ctrl + M` | Переключиться на Live2D-модель (`На стол`) |
| `Ctrl + K` | Командная палитра |
| `Ctrl + N` | Новый диалог |
| `Ctrl + B` | Показать / скрыть боковую панель |
| `Esc` | Остановить генерацию или озвучку |
| `Alt` (удерживать) | Клик сквозь модель |

## FAQ

<details>
<summary>Программа платная?</summary>
Нет, Moshi бесплатный. Вы подключаете свои API-ключи (включая бесплатные лимиты Google AI Studio) или локальные модели.
</details>

<details>
<summary>Можно ли распаковать 17 моделей вручную?</summary>
Да — распакуйте содержимое `Moshi-All-17-Models.zip` в `%APPDATA%\Moshi\skins\` (Windows) или `~/.config/Moshi/skins/` (Linux), но проще просто перетащить `.zip` во вкладку **Аватары** внутри Moshi.
</details>

<details>
<summary>Где исходный код?</summary>
В репозитории публикуются только готовые релизы для Windows, Linux и macOS без исходного кода.
</details>

---

[Telegram · @AlxeGridin](https://t.me/AlxeGridin)
