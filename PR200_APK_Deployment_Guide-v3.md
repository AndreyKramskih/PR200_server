# Документация по развертыванию и обновлению PR200 Control (APK + Configs + Видео)

Документ описывает архитектуру раздачи Android-приложения (`.apk`), обучающего видео (`guide.mp4`) и пользовательских JSON-конфигураций через VPS под управлением Ubuntu 22.04 и веб-сервера Caddy, а также регламент выпуска обновлений и переноса проекта на новый сервер.

> **Примечание по подстановке адреса:**
> - `<MyIP>` — IP-адрес вашего VPS в стандартном формате (например, `203.0.113.10`).
> - `<MyIP-dashes>` — тот же IP-адрес, но с дефисами вместо точек (например, `203-0-113-10`).

---

## 1. Архитектура и маршруты сервера

Веб-сервер **Caddy** автоматически обслуживает HTTPS (Let's Encrypt) для домена `<MyIP-dashes>.sslip.io` и разделяет входящий трафик по трем направлениям:

| Путь URL | Назначение | Источник на сервере |
| :--- | :--- | :--- |
| `https://<MyIP-dashes>.sslip.io/download/` | Веб-страница скачивания APK и просмотра видеоинструкции | `/var/www/apk-download/` (`index.html`, `*.apk`, `guide.mp4`) |
| `https://<MyIP-dashes>.sslip.io/configs/<имя>.json` | Прямые ссылки на JSON-конфигурации (для QR-кодов в приложении) | `/var/www/apk-configs/` |
| `https://<MyIP-dashes>.sslip.io/docs` (и все остальные пути) | Backend API / Swagger UI | `localhost:8000` (FastAPI / Python) |

---

## 2. Текущая конфигурация Caddy (`/etc/caddy/Caddyfile`)

```caddyfile
<MyIP-dashes>.sslip.io {
    # Редирект со ссылки без слэша на корректный путь со слэшем
    redir /download /download/ 301

    # 1. Раздача страницы скачивания APK и видеоинструкции
    handle_path /download/* {
        root * /var/www/apk-download
        header / Cache-Control "no-cache, no-store, must-revalidate"
        header /index.html Cache-Control "no-cache, no-store, must-revalidate"
        file_server
    }

    # 2. Раздача JSON-конфигураций для QR-кодов (без просмотра списка директории)
    handle_path /configs/* {
        root * /var/www/apk-configs
        header Cache-Control "no-cache, no-store, must-revalidate"
        header Access-Control-Allow-Origin "*"
        file_server
    }

    # 3. Основной бэкенд (API)
    handle {
        reverse_proxy localhost:8000
    }
}
```

Применение изменений после редактирования `Caddyfile`:
```bash
sudo systemctl reload caddy
```

---

## 3. Подготовка и сборка новой версии во Flutter

### Правила версионирования (`pubspec.yaml`)
Перед каждой сборкой, предназначенной для публикации на сервере, необходимо обновить строку `version:` в файле `pubspec.yaml`:

```yaml
# Формат: ВИДИМАЯ_ВЕРСИЯ + ВНУТРЕННИЙ_НОМЕР_СБОРКИ (versionCode)
version: 1.0.15+15
```

- **Число после `+` (`versionCode`)** должно быть строго больше предыдущего (`+14` → `+15` → `+16`). Если число не увеличить, Android заблокирует установку обновления поверх старой версии.
- **Цифры до `+` (`versionName`)** отображаются пользователю в настройках системы и должны совпадать с версией в имени файла и на веб-странице.

### Сборка релизного APK
В терминале VS Code выполните:
```bash
flutter build apk --release
```
Готовый файл создается по пути: `build/app/outputs/flutter-apk/app-release.apk`.

### Важно: Подпись приложения (`debug.keystore`)
Сейчас сборка подписывается локальным отладочным ключом (`signingConfigs.getByName("debug")`). Чтобы обновления ставились поверх старой версии без удаления приложения:
- Не меняйте ключ подписи на другой.
- Храните резервную копию файла `C:\Users\<Имя_пользователя>\.android\debug.keystore`. При смене ПК или переустановке Windows скопируйте этот файл обратно в папку `.android` перед сборкой.
- **Никогда не загружайте** файлы ключей (`.keystore`, `.jks`, `key.properties`) в публичный GitHub.

---

## 4. Регламент обновления APK на сервере

Перезагружать Caddy при обновлении файлов не требуется.

### Шаг 1. Загрузка нового APK с ПК на VPS
Отправьте собранный файл на сервер, сразу задав ему имя с новым номером версии (например, `1_0_15`):
```bash
scp build/app/outputs/flutter-apk/app-release.apk root@<MyIP>:/var/www/apk-download/P200_control_1_0_15.apk
```

### Шаг 2. Удаление старого APK и обновление `index.html`
Подключитесь к серверу по SSH:
```bash
ssh root@<MyIP>
```

1. Удалите предыдущую версию APK:
   ```bash
   sudo rm /var/www/apk-download/P200_control_1_0_14.apk
   ```
2. Откройте HTML-страницу:
   ```bash
   sudo nano /var/www/apk-download/index.html
   ```
3. Обновите номер версии и имя файла в двух строчках:
   ```html
   <div class="version">Версия 1.0.15 • Android</div>
   <a href="P200_control_1_0_15.apk" class="btn" download>Скачать APK</a>
   ```
4. Сохраните файл (`Ctrl + O`, `Enter`, `Ctrl + X`).

### Шаг 3. Обновление обучающего видео (при необходимости)
Если нужно заменить видеоинструкцию, загрузите новый `.mp4` файл поверх старого с именем `guide.mp4`:
```bash
scp /путь/к/новому/video.mp4 root@<MyIP>:/var/www/apk-download/guide.mp4
```

---
## 4.1. Файл `version.json` — проверка обновлений в приложении

Начиная с версии `1.0.19+8`, приложение при старте проверяет наличие новой версии на сервере. Источник данных — статический файл `version.json`, который лежит рядом с APK в папке `/var/www/apk-download/` и раздаётся Caddy по адресу:

```
https://<MyIP-dashes>.sslip.io/download/version.json
```

Caddy уже обслуживает `/download/*` из `/var/www/apk-download/`, поэтому **правки в `Caddyfile` и `main.py` не требуются**. Файл читается приложением напрямую (без `X-API-Key`).

### Формат `version.json`

```json
{
  "version": "1.0.19",
  "build": 8,
  "url": "https://152-228-98-9.sslip.io/download/P200_control_1_0_19.apk",
  "notes": "Проверка обновлений, настройки порогов ПИД-теста",
  "mandatory": false
}
```

| Поле | Тип | Назначение |
| :--- | :--- | :--- |
| `version` | string | Видимая версия (`versionName` из `pubspec.yaml`, часть до `+`). Показывается в диалоге. |
| `build` | int | Внутренний номер сборки (`versionCode`, часть после `+`). **По нему сравнивается** с текущим. |
| `url` | string | Прямая ссылка на APK. Должна совпадать с именем файла в `/var/www/apk-download/`. |
| `notes` | string | Что нового (показывается в диалоге). Можно пустую строку. |
| `mandatory` | bool | `true` — обновление обязательное (только кнопка «Обновить», диалог нельзя закрыть). `false` — есть «Позже» и «Не спрашивать». |

**Как сравнивается версия:** приложение берёт свой `build` (`PackageInfo.fromPlatform().buildNumber`) и сравнивает с `build` из `version.json`. Если `build` на сервере **строго больше** — показывается диалог обновления. Если равно или меньше — диалога нет (версия актуальна).

### Обновление `version.json` при релизе

Порядок действий при выпуске новой версии:

1. Поднять версию в `pubspec.yaml` (`version: 1.0.19+8` — `+8` строго больше предыдущего).
2. Собрать APK: `flutter build apk --release`.
3. Загрузить APK на сервер:
   ```bash
   scp build/app/outputs/flutter-apk/app-release.apk root@<MyIP>:/var/www/apk-download/P200_control_1_0_19.apk
   ```
4. Обновить `index.html` (номер версии + ссылка) — как в Разделе 4.
5. Обновить `version.json`:
   ```bash
   ssh root@<MyIP>
   sudo nano /var/www/apk-download/version.json
   ```
   Поменять `version`, `build`, `url`, при необходимости `notes` и `mandatory`. Сохранить.
6. Удалить старый APK (как в Разделе 4).

**Перезапуск Caddy и `main.py` не требуется** — `version.json` статический, Caddy отдаёт его сразу после сохранения.

> **Важно:** `build` в `version.json` должен совпадать с `versionCode` в собранном APK (часть после `+` в `pubspec.yaml`). Если в `version.json` указать `build: 8`, а APK собран с `+7` — приложение будет предлагать обновление бесконечно (сервер считает «новее», приложение — «та же»). Всегда синхронизируйте.

### Поведение приложения

- При старте (после загрузки конфига, **не блокируя** автоподключение) приложение делает `GET /download/version.json` с таймаутом 5 сек.
- Если сервер недоступен / ответ не 200 / JSON битый — проверка тихо пропускается (в лог пишется предупреждение), приложение работает как обычно.
- Если `build` на сервере новее — показывается диалог:
  - `mandatory: false`: «Позже» (закрыть, спросить в следующий раз), «Не спрашивать» (запомнить `build` в `SharedPreferences` и не спрашивать эту версию), «Обновить» (открыть `url` в браузере).
  - `mandatory: true`: только «Обновить», диалог нельзя закрыть тапом/назад.
- «Не спрашивать» сохраняет `skipped_build` в `SharedPreferences`. Если позже выйдет версия с `build` больше — диалог появится снова (потому что `build` изменился).

### Переезд на новый сервер

В приложении базовый URL для проверки захардкожен константой:

```dart
static const String _defaultBaseUrl = 'https://152-228-98-9.sslip.io';
```

При переезде на новый VPS — поправить эту константу в `lib/services/app_version_service.dart` (и пересобрать APK). Либо — если в конфиге задан `http_config.base_url` — приложение использует его (приоритет), и тогда можно не пересобирать, а поменять `base_url` в JSON-конфиге (но константа остаётся как fallback).

---
## 5. Работа с JSON-конфигурациями (для QR-кодов)

Папка `/var/www/apk-configs` предназначена для хранения конфигурационных файлов, по которым приложение строит меню. Просмотр списка файлов в папке отключен в целях безопасности.

### Добавление новой конфигурации
1. Загрузите `.json` файл на сервер с вашего ПК:
   ```bash
   scp /путь/к/файлу/object_01.json root@<MyIP>:/var/www/apk-configs/
   ```
   > **Рекомендация:** Если файл содержит чувствительные параметры объекта, используйте сложные непредсказуемые имена (например, `cfg_8f92a1_boiler.json`), чтобы исключить подбор ссылки.
2. Прямая ссылка для вставки в генератор QR-кодов:
   ```text
   https://<MyIP-dashes>.sslip.io/configs/object_01.json
   ```

### Обновление существующей конфигурации
Просто перезапишите файл на сервере тем же именем:
```bash
scp /путь/к/обновленному/object_01.json root@<MyIP>:/var/www/apk-configs/object_01.json
```
QR-код менять не нужно — благодаря заголовку `Cache-Control: no-cache` приложение при следующем запросе скачает обновленный JSON.

---

## 6. Развертывание с нуля (инструкция при переезде на новый VPS)

Если вы арендуете новый сервер (Ubuntu 22.04 / 24.04) с новым IP-адресом `<MyIP>`:

### Шаг 1. Установка веб-сервера Caddy
```bash
sudo apt update
sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https curl
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo apt update
sudo apt install -y caddy
```

### Шаг 2. Создание рабочих директорий
```bash
sudo mkdir -p /var/www/apk-download
sudo mkdir -p /var/www/apk-configs
```

### Шаг 3. Восстановление `index.html` (со встроенным видеоплеером)
Создайте файл `/var/www/apk-download/index.html`:
```bash
sudo nano /var/www/apk-download/index.html
```

Вставьте шаблон:
```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="Cache-Control" content="no-cache, no-store, must-revalidate">
    <meta http-equiv="Pragma" content="no-cache">
    <meta http-equiv="Expires" content="0">
    <title>Скачать PR200 Control</title>
    <style>
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
            padding: 16px;
            box-sizing: border-box;
            background-color: #f4f4f9;
            color: #1c1e21;
        }
        .card {
            background: white;
            padding: 32px 24px;
            border-radius: 16px;
            box-shadow: 0 4px 16px rgba(0, 0, 0, 0.08);
            text-align: center;
            max-width: 360px;
            width: 100%;
        }
        h1 { font-size: 22px; margin: 0 0 8px 0; }
        .version {
            display: inline-block;
            background: #eef4ff;
            color: #0066cc;
            font-size: 13px;
            font-weight: 600;
            padding: 4px 12px;
            border-radius: 20px;
            margin-bottom: 24px;
        }
        .btn {
            display: block;
            width: 100%;
            box-sizing: border-box;
            background-color: #007bff;
            color: white;
            text-decoration: none;
            padding: 14px 24px;
            border-radius: 10px;
            font-weight: 600;
            font-size: 16px;
            border: none;
            cursor: pointer;
            transition: background-color 0.2s;
        }
        .btn:hover { background-color: #0056b3; }
        .btn-secondary {
            background-color: #eef4ff;
            color: #0066cc;
            margin-top: 12px;
        }
        .btn-secondary:hover { background-color: #dce9ff; }
        .hint {
            margin-top: 20px;
            padding-top: 16px;
            border-top: 1px solid #eee;
            font-size: 12px;
            line-height: 1.5;
            color: #666;
            text-align: left;
        }
        .modal {
            display: none;
            position: fixed;
            inset: 0;
            background: rgba(0, 0, 0, 0.8);
            justify-content: center;
            align-items: center;
            padding: 16px;
            z-index: 1000;
        }
        .modal.active { display: flex; }
        .modal-content {
            background: #000;
            border-radius: 12px;
            width: 100%;
            max-width: 720px;
            position: relative;
            overflow: hidden;
        }
        .close-btn {
            position: absolute;
            top: 10px;
            right: 12px;
            background: rgba(255, 255, 255, 0.85);
            border: none;
            border-radius: 50%;
            width: 32px;
            height: 32px;
            font-size: 18px;
            font-weight: bold;
            cursor: pointer;
            z-index: 10;
        }
        video {
            width: 100%;
            max-height: 80vh;
            display: block;
        }
    </style>
</head>
<body>
    <div class="card">
        <h1>PR200 Control</h1>
        <div class="version">Версия 1.0.14 • Android</div>

        <a href="P200_control_1_0_14.apk" class="btn" download>Скачать APK</a>
        <button type="button" class="btn btn-secondary" onclick="openVideo()">▶ Видеоинструкция</button>

        <div class="hint">
            <strong>Как установить:</strong><br>
            1. Нажмите «Скачать APK» и откройте загруженный файл.<br>
            2. Если система попросит, разрешите установку приложений из этого браузера.
        </div>
    </div>

    <div class="modal" id="videoModal" onclick="closeVideo(event)">
        <div class="modal-content" onclick="event.stopPropagation()">
            <button type="button" class="close-btn" onclick="closeVideo()">✕</button>
            <video id="guidePlayer" controls playsinline preload="metadata">
                <source src="guide.mp4" type="video/mp4">
                Ваш браузер не поддерживает воспроизведение видео.
            </video>
        </div>
    </div>

    <script>
        const modal = document.getElementById('videoModal');
        const player = document.getElementById('guidePlayer');

        function openVideo() {
            modal.classList.add('active');
            player.play();
        }

        function closeVideo() {
            player.pause();
            modal.classList.remove('active');
        }
    </script>
</body>
</html>
```

### Шаг 4. Настройка Caddyfile и выпуск SSL
1. Откройте `/etc/caddy/Caddyfile` и вставьте конфигурацию из **Раздела 2**, подставив новый IP-адрес `<MyIP-dashes>` (через дефис).
2. Проверьте, что в фаерволе открыты порты `80` и `443`:
   ```bash
   sudo ufw allow 80/tcp
   sudo ufw allow 443/tcp
   ```
3. Перезапустите Caddy (SSL-сертификат Let's Encrypt выпустится автоматически при старте):
   ```bash
   sudo systemctl restart caddy
   ```

### Шаг 5. Перенос файлов
Загрузите актуальный `.apk`, файл `guide.mp4` в `/var/www/apk-download/` и `.json` файлы в `/var/www/apk-configs/` через `scp`.
