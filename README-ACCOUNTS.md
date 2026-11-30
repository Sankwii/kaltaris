# Развёртывание Voltaris v4 на Render

## 1. Обнови файлы на GitHub

Открой в Render настройки сервиса `kaltaris` и сверь репозиторий, ветку и Root Directory. Если Root Directory пустой, положи четыре файла из `deploy/render` в корень ветки. Если указан подкаталог, положи все четыре файла туда.

- `Dockerfile`
- `.dockerignore`
- `voltaris-auth-service.jar`
- `postgresql.jar`

Для сервиса выбери Docker и путь `./Dockerfile` относительно Root Directory. Укажи проверку `/healthz`. Dockerfile слушает порт `10000` по умолчанию. Проверь, что в коммите лежит свежий JAR из этой папки. [Настройки Docker на Render](https://render.com/docs/docker)

## 2. Добавь ключ v4

В Render открой **Environment → Add variable** и создай `VOLTARIS_ACCOUNT_SIGNING_KEY`. Вставь содержимое локального файла `.signing/account-response.key` одной строкой. Этот файл хранится локально и передаётся только как секрет Render. Собранный EXE уже содержит соответствующий публичный ключ.

Для существующего сервиса сохрани значения переменных ниже. При создании сервиса с нуля заполни их перед первым запуском.

| Переменная | Значение |
| --- | --- |
| `VOLTARIS_AUTH_STATE_B64` | Содержимое локального `deploy-private/render/server-state.b64` |
| `VOLTARIS_ADMIN_PUBLIC_KEY` | Строка из `deploy-private/operator/admin-public-key.txt` |
| `VOLTARIS_DB_URL` | JDBC-адрес Neon в формате `jdbc:postgresql://HOST/DB` |
| `VOLTARIS_DB_USER` | Пользователь PostgreSQL |
| `VOLTARIS_DB_PASSWORD` | Пароль PostgreSQL |
| `VOLTARIS_ACCOUNT_RELEASE` | Идентификатор релиза из состояния сервера для текущего `voltaris-memory-pe.jar` |
| `VOLTARIS_RELEASE_URL` | Рабочая HTTPS-ссылка на тот же `voltaris-memory-pe.jar` |

При новой установке идентификатор для `VOLTARIS_ACCOUNT_RELEASE` — SHA‑256 файла `META-INF/np.manifest` внутри `voltaris-memory-pe.jar`. Посчитать его можно из корня проекта:

```powershell
Add-Type -AssemblyName System.IO.Compression.FileSystem
$zip = [IO.Compression.ZipFile]::OpenRead((Resolve-Path 'voltaris-memory-pe.jar').Path)
try {
    $manifest = $zip.GetEntry('META-INF/np.manifest').Open()
    try { (Get-FileHash -InputStream $manifest -Algorithm SHA256).Hash.ToLowerInvariant() }
    finally { $manifest.Dispose() }
} finally { $zip.Dispose() }
```

Выбери **Save, rebuild, and deploy**. В **Events** дождись статуса **Live** у коммита со свежим JAR. Если запустился другой коммит, сверь привязанную ветку и используй **Manual Deploy → Deploy a specific commit**. [Переменные Render](https://render.com/docs/configure-environment-variables) · [Ручной деплой](https://render.com/docs/deploys#manual-deploys)

## 3. Проверь сервер и запусти клиент

Открой `/healthz`: рабочий сервис отвечает `200` и `ok`. Для проверки v4 отправь запрос из PowerShell. Он создаёт только временный запрос на вход и не требует пароля или токена.

```powershell
$base = 'https://kaltaris.onrender.com'
$nonce = [guid]::NewGuid().ToString('N') + [guid]::NewGuid().ToString('N')
$body = "deploycheck_$($nonce.Substring(0,8))`nlogin"
$result = Invoke-WebRequest -Uri "$base/v4/account/challenge" -Method Post `
  -ContentType 'text/plain; charset=utf-8' -Headers @{'X-Voltaris-Nonce' = $nonce} -Body $body
$result.StatusCode
$result.Headers['X-Voltaris-Signature']
```

Ожидай `200` и заголовок `X-Voltaris-Signature`. `404` при рабочем `/healthz` означает, что на этом адресе маршрут v4 не подключён. Проверь версию JAR и наличие секрета. Старый `/v3/account/challenge` на включённой v4 вернёт `426`.

В адресной строке браузера `/v4/account/challenge` вернёт `405`. Браузер отправляет `GET`, а этот маршрут принимает `POST`. Для проверки в браузере открывай `/healthz` или `/admin`.

Открой `Voltaris.exe` и войди в существующий аккаунт. Для нового аккаунта нажми «Создать аккаунт», затем выдай дни подписки через `/admin`. Если меняешь хост, впиши его HTTPS-адрес в `launcher/backend-url.txt` и пересобери EXE. Для сохранения аккаунтов и подписок используй ту же базу PostgreSQL.

## Смена релиза в существующем сервисе

На Google Drive выкладывается только подписанный JAR. В Render в одном обновлении укажи новый `VOLTARIS_ACCOUNT_RELEASE`, соответствующий приватный `VOLTARIS_AUTH_STATE_B64` и новую прямую HTTPS-ссылку в `VOLTARIS_RELEASE_URL`. Старые лаунчеры ожидают предыдущий релиз. Перед переключением подготовь EXE, привязанный к новому JAR, например `build-voltaris-launcher.ps1 -ReleaseJar <путь-к-JAR> -OutputExecutable <путь-к-новому-EXE>`.

## Релиз с проверкой целостности

Собери бэкенд задачей `authRuntime`, а затем скопируй новый `voltaris-auth-service.jar` в Docker-контекст. Используй стандартный подписанный Fabric JAR и соответствующую сборку лаунчера. Прежний защищённый JAR и этот лаунчер несовместимы.

- Установи `VOLTARIS_VERIFICATION_ONLY=true`, новый `VOLTARIS_ACCOUNT_RELEASE` (SHA-256 записи `META-INF/np.manifest`) и HTTPS-ссылку на новый JAR в `VOLTARIS_RELEASE_URL` в одном деплое.
- Сохрани настройки базы данных, `VOLTARIS_ACCOUNT_SIGNING_KEY` и `VOLTARIS_ADMIN_PUBLIC_KEY`. `VOLTARIS_AUTH_STATE_B64` и `VOLTARIS_STATE_FILE` в этом режиме не используются.
- После деплоя проверь `/healthz`, вход и запуск через новый EXE. Маршрут `/v1/authorize` в этом режиме возвращает `404`.

Лаунчер проверяет доступ и SHA‑256 файла. Fabric получает обычный JAR.

### Приватная раздача через Cloudflare R2

1. Создай закрытый бакет R2 без публичного `r2.dev` и публичного домена. Загрузи подписанный JAR под ключом `releases/<VOLTARIS_ACCOUNT_RELEASE>/Voltaris.jar`. Для каждого релиза используй свой ключ объекта. [Cloudflare R2](https://developers.cloudflare.com/r2/get-started/s3/)
2. Создай S3 API-токен R2 с доступом только на чтение объектов этого бакета. В Render задай `VOLTARIS_R2_ACCOUNT_ID`, `VOLTARIS_R2_BUCKET`, `VOLTARIS_R2_ACCESS_KEY_ID` и `VOLTARIS_R2_SECRET_ACCESS_KEY`. Ключи остаются в Render.
3. В том же деплое включи `VOLTARIS_VERIFICATION_ONLY=true`, укажи нужный `VOLTARIS_ACCOUNT_RELEASE` и удали `VOLTARIS_RELEASE_URL`. При неполных настройках R2 или одновременном указании публичной ссылки сервер сообщит об ошибке конфигурации.

После проверки подписки сервер выдаёт подписанный URL `GET` на 90 секунд. Файл загружается напрямую из R2. Ссылку можно использовать до истечения срока, а полученный обычный JAR можно скопировать. Чтобы закрыть публичный путь к этому же релизу, отключи общий доступ к его копиям на Google Drive. [Срок действия ссылок R2](https://developers.cloudflare.com/r2/api/s3/presigned-urls/)
