# Moshi

Десктопный ИИ-компаньон и автономный агент для **Windows, Linux и macOS**, написанный на **Rust** (с нативным ядром на **Blood**).

[Скачать v1.1](https://github.com/AlexGridin/Moshi/releases/latest) · [API-ключи](#api-ключи) · [Telegram](https://t.me/AlxeGridin)

<br/>

<img src="assets/preview_avatars_17.png" width="100%" alt="Moshi — 17 Live2D-моделей" />

## Скачать

Все сборки лежат в [Releases → v1.1](https://github.com/AlexGridin/Moshi/releases/latest):

| Платформа | Файл | Примечание |
| :--- | :--- | :--- |
| Windows 10 / 11 (`x64`) | `Moshi.exe` | Без установщика, `8.08 MB`, одно окно |
| macOS Apple Silicon (`M1–M4`) | `Moshi-macOS-arm64.dmg` | Без подписи Apple ID — см. ниже |
| macOS Intel (`x64`) | `Moshi-macOS-x64.dmg` | Без подписи Apple ID — см. ниже |
| Linux (`x64`) | `Moshi-Linux-x64.AppImage` / `.deb` | Ubuntu 22.04+ / Debian / универсальный |
| Blood Core (`Linux x64`) | `moshi-core-blood-linux-x64` | Нативное ядро на Blood (`v0.0.25`) |

- **macOS (первый запуск):** правый клик по `Moshi.app` → **Открыть**, либо в терминале `xattr -cr /Applications/Moshi.app`.
- **Linux AppImage:** `chmod +x Moshi-Linux-x64.AppImage && ./Moshi-Linux-x64.AppImage`.
- **Blood Core (Linux):** `chmod +x moshi-core-blood-linux-x64 && ./moshi-core-blood-linux-x64`.

## API-ключи

Видео-тутор закреплён в [t.me/AlxeGridin](https://t.me/AlxeGridin).

- **Google AI Studio** (бесплатно, чат + живые голоса): [aistudio.google.com/apikey](https://aistudio.google.com/apikey) → `Create API key`
- **OpenRouter** (резерв с `:free` моделями): [openrouter.ai/keys](https://openrouter.ai/keys)
- **Локально без ключей:** `Ollama` (`http://localhost:11434/v1`) или `LM Studio` (`http://localhost:1234/v1`)

Подключение: **Ключи** → **`+ Добавить ключ`** → выберите провайдера и вставьте ключ. Оставьте **Автовыбор**, чтобы при лимите `429` или обрыве сети ключи переключались сами.

## Что внутри

- **Rust + Tauri v2** — нативная сборка под Windows, Linux и macOS, авто-восстановление соединений после обрыва сети, нативные диалоги/автозапуск/буфер обмена.
- **Blood Core (`blood-lang.org` v0.0.25)** — типизированное ядро (конфиг, роутер ключей `429`, slugify/импорт скинов, гарды безопасности и редакция секретов).
- **17 Live2D-моделей** — аниме-девочки, Акено и импорт своих `.zip` (`.model3.json`).
- **Оверлей без рамок** — прозрачный фон поверх окон, мимика и липсинк под речь.
- **Голос и характеры** — 10 тембров речи и 5 пресетов характера.
- **Агент на ПК** — файлы, терминал, окна, буфер обмена и 4 режима доступа (`Запрос проверки`, `Обычный`, `Авто`, `Турбо`).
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
<summary>Где исходный код?</summary>
В репозитории публикуются только готовые релизы для Windows, Linux и macOS без исходного кода.
</details>

---

[Telegram · @AlxeGridin](https://t.me/AlxeGridin)
