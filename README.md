# Moshi

Десктопный ИИ-компаньон и автономный агент для Windows, написанный на **Rust**.

[Скачать v1.0](https://github.com/AlexGridin/Moshi/releases/latest) · [API-ключи](#api-ключи) · [Telegram](https://t.me/AlxeGridin)

<br/>

<img src="assets/preview_avatars_17.png" width="100%" alt="Moshi — 17 Live2D-моделей" />

## Установка

1. Скачайте `Moshi.exe` (`8.14 MB`) из [Releases](https://github.com/AlexGridin/Moshi/releases/latest).
2. Запустите файл — установщик не нужен, на панели задач держится одно окно.
3. Откройте вкладку **Ключи** и подключите свой API-ключ (или локальную Ollama / LM Studio).

## Платформы

| Платформа | Статус |
| :--- | :--- |
| Windows 10 / 11 (`x64`) | Готово — `Moshi.exe` |
| Linux (`AppImage` / `.deb`) | В планах (бинарник ещё не собран) |

## API-ключи

Видео-тутор закреплён в [t.me/AlxeGridin](https://t.me/AlxeGridin).

- **Google AI Studio** (бесплатно, чат + живые голоса): [aistudio.google.com/apikey](https://aistudio.google.com/apikey) → `Create API key`
- **OpenRouter** (резерв с `:free` моделями): [openrouter.ai/keys](https://openrouter.ai/keys)
- **Локально без ключей:** `Ollama` (`http://localhost:11434/v1`) или `LM Studio` (`http://localhost:1234/v1`)

Подключение: **Ключи** → **`+ Добавить ключ`** → выберите провайдера и вставьте ключ. Оставьте **Автовыбор**, чтобы при лимите `429` или обрыве сети ключи переключались сами.

## Что внутри

- **Rust + Tauri v2** — закрытый бинарник `8.14 MB`, минимальная нагрузка и авто-восстановление соединений после обрыва сети.
- **17 Live2D-моделей** — аниме-девочки, Акено и импорт своих `.zip` (`.model3.json`).
- **Оверлей без рамок** — прозрачный фон поверх окон, мимика и липсинк под речь.
- **Голос и характеры** — 10 тембров речи и 5 пресетов характера.
- **Агент на ПК** — файлы, терминал, окна, буфер обмена, мышь/клавиатура и 4 режима доступа (`Запрос проверки`, `Обычный`, `Авто`, `Турбо`).
- **4 темы интерфейса** — `Graphite Noir`, `Nordic Slate`, `Velvet Dusk`, `Porcelain Studio`.

<img src="assets/preview_overlay.png" width="100%" alt="Moshi Live2D Overlay" />

## Управление

| Клавиша | Действие |
| :--- | :--- |
| `Ctrl + Shift + X` | Экстренно остановить задачу агента |
| `Ctrl + M` | Переключиться на Live2D-модель |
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
<summary>Нужно ли перезапускать после обрыва интернета?</summary>
Нет. При возврате сети соединения и кулдауны сбрасываются автоматически.
</details>

<details>
<summary>Есть ли сборка под Linux?</summary>
Пока нет. Сейчас готова только версия для Windows 10/11 (x64); Linux (`AppImage` / `.deb`) запланирован отдельно.
</details>

<details>
<summary>Где исходный код?</summary>
В репозитории публикуются только готовые релизы `Moshi.exe` без исходного кода.
</details>

---

[Telegram · @AlxeGridin](https://t.me/AlxeGridin)
