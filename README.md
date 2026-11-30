# ✈️ TeleClean (WinUI 3 · v3.1.1)

<div align="center">
  <img src="docs/screenshots/showcase_github.png" width="100%" alt="TeleClean WinUI 3 Showcase" />

  <br />

  [![Download](https://img.shields.io/badge/Скачать-Windows_x64_EXE-0078D4?logo=windows11&logoColor=white)](https://github.com/hiez1337/TeleClean/releases/latest/download/TeleClean-WinUI-win-x64.exe)
  [![Release](https://img.shields.io/github/v/release/hiez1337/TeleClean?label=Release&color=1D6BFF)](https://github.com/hiez1337/TeleClean/releases/latest)
  [![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
  [![WinUI 3](https://img.shields.io/badge/WinUI_3-App_SDK_1.5-0078D4?logo=windows11&logoColor=white)](https://learn.microsoft.com/windows/apps/winui/)
  [![WTelegramClient](https://img.shields.io/badge/MTProto-WTelegramClient_4.4.8-26A5E4?logo=telegram&logoColor=white)](https://github.com/wiz0u/WTelegramClient)
  [![Build CI](https://github.com/hiez1337/TeleClean/actions/workflows/ci.yml/badge.svg?branch=winui)](https://github.com/hiez1337/TeleClean/actions?query=branch%3Awinui)
</div>

---

## 📖 Обзор проекта

**TeleClean** — нативное десктопное приложение для Windows 10/11, позволяющее удобно просматривать подписки Telegram (каналы, чаты, ботов и удалённые аккаунты), сравнивать активность диалогов и безопасно выполнять массовую очистку с предварительным подтверждением.

Основная версия **WinUI 3** построена на **C# / .NET 8** и **Windows App SDK 1.5** с поддержкой системных материалов **Mica**, **Mica Alt** и **Acrylic**, адаптивных макетов от компактного окна (`610×750`) до полноэкранного режима (`1920×1080`), входа по **QR-коду / телефону / 2FA** и встроенной поддержкой **MTProxy**.

---

## 🖥️ Сводка экранов и возможностей

| Экран | Скриншот | Ключевой функционал | Реализованные компоненты |
|:---|:---:|:---|:---|
| **1. Список диалогов** | [Просмотр](docs/screenshots/dialogs-dark.png) | Категории («Каналы», «Чаты», «Боты», «Удалённые»), поиск `Ctrl+F`, фильтры, сортировка по колонкам, контекстное меню и выбор элементов перед проверкой. | `DialogsView.xaml`, `DialogListViewModel`, виртуализированный `ListView`, `AvatarControl`, `StatusBadge` |
| **2. Операции и журнал** | [Просмотр](docs/screenshots/operations-dark.png) | Последовательная массовая обработка с настраиваемой паузой, автоматическим ожиданием `FloodWait`, паузой/остановкой, таймером и копируемым журналом. | `ProgressView.xaml`, `BulkExecutionViewModel`, `BulkExecutionEngine`, `leave_history.jsonl` |
| **3. Настройки** | [Просмотр](docs/screenshots/settings-dark.png) | Выбор темы (системная, светлая, тёмная), материала окна (`Mica`, `Mica Alt`, `Акрил`, `Сплошной`), паузы между запросами, `MTProxy`, API-ключей, кэша аватаров и сессии. | `SettingsView.xaml`, `SettingsViewModel`, `SettingsCard`, `WindowBackdropManager` |
| **4. Подключение Telegram** | [Просмотр](docs/screenshots/auth-dark.png) | Вход по QR-коду или номеру телефона, поддержка облачного пароля 2FA, автоматическое восстановление сохранённой сессии и настройка `MTProxy` до входа. | `AuthView.xaml`, `AuthViewModel`, `QrCodeRenderer`, `TelegramService` |

<details>
<summary>🖼️ Развернуть полноразмерные скриншоты (1920×1080)</summary>

<br />

**Список диалогов и выбор**
![Список диалогов (1920×1080)](docs/screenshots/dialogs-dark.png)

**Выполнение массовой операции и журнал**
![Операции (1920×1080)](docs/screenshots/operations-dark.png)

**Настройки и материалы окна**
![Настройки (1920×1080)](docs/screenshots/settings-dark.png)

**Подключение Telegram по QR-коду**
![Вход по QR-коду (1920×1080)](docs/screenshots/auth-dark.png)

</details>

---

## 🛠️ Технологический стек и архитектура

### Дизайн-система Windows 11 Fluent & Адаптивность
- **Материалы окна**: поддержка системных эффектов Windows 11 — **Mica**, **Mica Alt**, полупрозрачный **Акрил** и **Сплошной** фон с корректной сменой тем и режима высокой контрастности.
- **Адаптивная сетка**: плавная перестройка интерфейса от узкого окна (`610×750`) к стандартному (`1100×750`) и полноэкранному (`1920×1080`), включая двухколоночные макеты для «Операций» и «Настроек».
- **Безопасность операций**: обязательное окно подтверждения с перечнем выбранных диалогов и описанием последствий; удаление истории с ботом очищает переписку, не блокируя самого бота.
- **Быстрая навигация**: горячие клавиши `Ctrl+F` (поиск) и `F5` (обновление списка), виртуализация строк `ListView` и асинхронная подгрузка аватаров с локальным кэшированием.

### Модульная архитектура (UI · Core · Storage)
```text
┌──────────────────────────────┐     ┌──────────────────────────────┐     ┌──────────────────────────────┐
│     TeleClean.App (WinUI)    │     │      TeleClean.Core (.NET)   │     │   Локальное хранилище        │
│   Views · ViewModels · MVVM  │────▶│  WTelegramClient · Engine    │────▶│   %APPDATA%/TeleClean        │
├──────────────────────────────┤     ├──────────────────────────────┤     ├──────────────────────────────┤
│ • NavigationView + Frame     │     │ • MTProto 2.0 + MTProxy      │     │ • teleclean_v2.session       │
│ • CommunityToolkit.Mvvm      │     │ • Последовательная очередь   │     │ • config.json (тема, прокси) │
│ • IDispatcherService         │     │ • Автообработка FloodWait    │     │ • leave_history.jsonl        │
│ • Демо-режим (--demo)        │     │ • Атомарная запись кэша      │     │ • Локальный кэш аватаров     │
└──────────────────────────────┘     └──────────────────────────────┘     └──────────────────────────────┘
```

---

## 🚀 Установка и запуск

### 1. Готовая сборка для Windows x64 (рекомендуется)
1. Скачайте **[TeleClean-WinUI-win-x64.exe](https://github.com/hiez1337/TeleClean/releases/latest/download/TeleClean-WinUI-win-x64.exe)** со страницы [релизов](https://github.com/hiez1337/TeleClean/releases/latest) — установка и отдельная загрузка `.NET` не требуются.
2. Запустите файл и подключите Telegram по QR-коду или номеру телефона (при необходимости настройте `MTProxy` на экране входа).
3. Выберите нужную категорию, отметьте диалоги и нажмите **Проверить выбор**.

### 2. Демо-режим без подключения к Telegram
Позволяет проверить поиск, фильтрацию, сортировку, подтверждение и выполнение операций на тестовых данных в изолированном временном профиле:

```powershell
# Основной интерфейс с демонстрационными диалогами
.\TeleClean-WinUI-win-x64.exe --demo

# Экран входа с тестовым QR-кодом
.\TeleClean-WinUI-win-x64.exe --demo-login
```

### 3. Сборка из исходников
**Требования**: Windows 10 (19041+) или Windows 11, `.NET 8 SDK` и `Windows SDK`.

```powershell
# Клонирование репозитория
git clone https://github.com/hiez1337/TeleClean.git
cd TeleClean

# Запуск модульных тестов (xUnit)
dotnet test src/TeleClean.Tests/TeleClean.Tests.csproj -c Release

# Сборка и запуск приложения
dotnet build src/TeleClean.App/TeleClean.App.csproj -c Release -p:Platform=x64
.\src\TeleClean.App\bin\x64\Release\net8.0-windows10.0.19041.0\win-x64\TeleClean.App.exe
```

Публикация одного самодостаточного EXE-файла (профиль `WinX64`):

```powershell
dotnet publish src/TeleClean.App/TeleClean.App.csproj -c Release -p:Platform=x64 -p:PublishProfile=WinX64 -p:DebugType=none --artifacts-path artifacts/single-file-build -o artifacts/publish
Copy-Item artifacts/publish/TeleClean.App.exe artifacts/TeleClean.exe
```

---

## 🔐 Локальные данные и ветки

- **Профиль данных**: по умолчанию `%APPDATA%/TeleClean` (также поддерживается переносной каталог `.teleclean`).
- **Сессия**: закрытие окна сохраняет авторизацию (`teleclean_v2.session`); кнопка **Выйти из аккаунта** завершает сессию на сервере Telegram.
- **API и прокси**: пользовательские ключи и `MTProxy` сохраняются в локальном `config.json` (либо передаются через переменные окружения `TELEGRAM_API_ID` и `TELEGRAM_API_HASH`).
- **История**: результаты массовых операций дописываются в `leave_history.jsonl` с сохранением чтения прежнего `leave_history.json`.
- **Версия на Python**: альтернативная реализация на Python / PySide6 поддерживается в отдельной ветке [`python`](https://github.com/hiez1337/TeleClean/tree/python) (релиз [v2.0.37](https://github.com/hiez1337/TeleClean/releases/tag/v2.0.37)).
