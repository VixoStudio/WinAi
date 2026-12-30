# WinAi

WinAi — офлайн-приложение на Android: локальный приватный ИИ-ассистент с чатом, историей диалогов, светлой и тёмной темой, пониманием фото через VLM-слой **WinVLM** и генерацией изображений прямо в чате моделью **WinFoto Mini** (без ПК-сервера). Автор и создатель линеек **WinLLM**, **WinVLM**, **WinFoto** и приложения — **VixoStudio**. Стек: Kotlin + Jetpack Compose; вендоренные llama.cpp **v1.2.0** с **libmtmd** (чат и VLM) и stable-diffusion.cpp `5498cc0d` + ggml (локальная генерация изображений, отдельная библиотека `libwinimage.so`); package `com.winai.app`, версия `1.3.0` (versionCode 10300), `minSdk 26`, `compileSdk`/`targetSdk` 35.

Веса не входят в APK: после загрузки моделей интернет не требуется, история чатов и файлы моделей хранятся на устройстве (`allowBackup=false`). В каталоге **13 моделей** по категориям: **Текст** — WinLLM Ember 2.0, Spark 2.0, Pulse 2.0, Flare 2.0, Beam 2.0, Zenith 2.1; **Фото** — WinVLM Glint 1.0, Vela 1.0, Lumen 1.1; **Видео** — WinVLM Motion 1.0; **Аудио** — WinVLM Hear 1.0; **Генерация фото** — WinFoto Mini 1.0; **Play** — WinLLM Muse 3B 1.0.

## Что нового (30 декабря 2026, обновление 5 — WinAi 1.3.0)

- **Zenith 2.1 и Lumen 1.1 — дотренированы и опубликованы (1.3.0).** **WinLLM Zenith 2.1** (Gemma 2 9B abliterated): QLoRA 60 шагов (seq 128, grad_accum 2, lr 2e-4), train_loss 1,7290, eval_loss 1,4084 против 3,2309 / 2,7556 у 6-шаговой Zenith 2.0; в eval Q4_K_M верно решает `3x + 7 = 22 → x = 5`, корректно объясняет Rayleigh scattering и дождь без обрыва; HF `VixoStudio/WinLLM-Zenith-2.1-GGUF`. **WinVLM Lumen 1.1** (SmolVLM2-2.2B): QLoRA 240 шагов на 68 изображениях / 237 примерах (15,1 мин, loss 0,0088, пик VRAM 3,60 ГБ); лучше идентичность WinVLM Lumen и OCR чеков (итог 839.50, НДС 139.92, цены 58.00 / 94.50 / 288.00, заголовок «ПИВО 24»), но свободные описания сцен и мелкий текст остаются слабыми; HF `VixoStudio/WinVLM-Lumen-1.1-GGUF`. Каталог обновлён на `winllm-zenith-2.1` и `winvlm-lumen-1.1`: установленная 1.2.0 по политике последовательных поколений увидит шаги 2.0 → 2.1 и 1.0 → 1.1.

- **Видео в чате через WinVLM Motion (1.2.0).** В композере рядом с кнопкой фото появилась кнопка видео: приложение берёт выбранный клип, извлекает 4 последовательных кадра (на 10%, 37%, 63% и 90% длительности), собирает подписанный коллаж 2×2 (640×480, номера кадров и таймкоды) и передаёт его WinVLM Motion 1.0 через существующий VLM-слой; Motion описывает сцену по кадрам, затем основная WinLLM отвечает с учётом описания. WinVLM Motion теперь доступен для скачивания в категории «Видео» (`status: base`); WinVLM Hear по-прежнему «Скоро в приложении». Тяжёлая LLM на время обработки видео выгружается из памяти.
- **Play: управление чатами и смена PIN (1.2.0).** В Play добавлено меню «Чаты Play» (кнопка в шапке): выбрать чат, переименовать (пользовательское название сохраняется), удалить один чат или все чаты пространства с подтверждением (сценарий сохраняется). На экране входа появилась кнопка «Сменить PIN»: текущий PIN входа и два новых PIN-кода с подтверждением; без верного текущего PIN изменение отклоняется.

- **Автообновление приложения (WinAi 1.1.0).** При запуске (не чаще раза в час) и по кнопке в «Настройках → Обновления» приложение проверяет GitHub Releases (`VixoStudio/WinAi`). Если найдена версия выше текущей — показывается диалог «Обновление WinAi»: скачивание APK с прогрессом, проверка SHA-256 (если указан в релизе), установка через системный установщик (`FileProvider`, `REQUEST_INSTALL_PACKAGES`; при необходимости открывается экран «Установка неизвестных приложений»). Ручная проверка и установка также доступны в настройках.
- **Автообновление каталога ИИ-моделей по шагам.** Приложение периодически читает `models.json` из последнего GitHub-релиза (зеркало — `raw.githubusercontent.com/VixoStudio/WinAi/main/models.json`) и сравнивает версии моделей. Поколения подключаются строго по одному шагу: **2.0 → 2.1 → 2.2**; если в удалённом каталоге уже есть 2.2, но нет 2.1, обновление 2.2 пропускается с пояснением; мажорные скачки (3.0) автоматически не ставятся; новые линейки принимаются только с версии 1.0. Обновлённый каталог сохраняется в `filesDir/models_remote.json` и заменяет встроенный.
- **Своя подпись release APK.** Release собирается подписанным собственным ключом VixoStudio (RSA 4096, APK Signature Scheme v2; отпечаток сертификата SHA-256 `1C:B5:C2:59:B2:26:F4:37:9F:9D:7F:26:AC:00:40:8C:5A:A1:03:8A:37:50:8E:AB:28:55:FE:80:9D:80:35:6E`); ключ и `keystore.properties` лежат вне репозитория (`D:\runtime\winai-toolchain\keys`).

- **Генерация фото прямо в чате, без ПК-сервера.** Запрос «сгенерируй фото …» или «нарисуй …» перехватывается `ImageRequestDetector`; активная WinLLM составляет короткий визуальный промпт из запроса, последних сообщений и описаний фото от WinVLM; затем **WinFoto Mini 1.0** (SD 1.5 + LCM LoRA, Q4_0) рисует PNG на устройстве через stable-diffusion.cpp + ggml (`libwinimage.so`, JNI) — в чате видна анимация «Рисую изображение… N%» и готовая картинка с кнопкой «Сохранить»; результат хранится в `filesDir/chat_images` и сохраняется в Галерею (`Pictures/WinFoto` на Android 10+; на Android 8–9 — папка приложения с показом пути). Генерацию можно остановить кнопкой «Стоп». Старая ПК-студия WinFoto (SDXL-сервер) вынесена из проекта и приложения, `usesCleartextTraffic` отключён.
- **Категории моделей.** Каталог и экран «Модели» разделены на секции **Текст / Фото / Видео / Аудио / Генерация фото / Play** с бейджами WinLLM, WinVLM, WinFoto и Play.
- **Новые модели:** **WinVLM Lumen 1.0** (2.2B, дообучен VixoStudio), **WinVLM Motion 1.0** (видео и последовательности кадров, SmolVLM2-2.2B), **WinVLM Hear 1.0** (быстрая расшифровка речи, Whisper large-v3-turbo), **WinLLM Muse 3B 1.0** (Play, Qwen 2.5 3B), **WinFoto Mini 1.0** (генерация фото на устройстве). VLM-репозитории переименованы в `VixoStudio/WinVLM-*-1.0-GGUF`.
- **Play с двумя PIN.** Вход в Play по 4-значному PIN: при первом входе задаются основной PIN и второй PIN. Основной открывает реальные Play-чаты, второй — пустое пространство (реальные переписки не удаляются и не показываются). Play-чаты хранятся отдельно (`play_real.json` / `play_decoy.json`) и не попадают в обычную историю. В Play работает отдельный движок `playEngine` с моделью WinLLM Muse 3B 1.0; сценарий («Кто она», «Кто я», «Сценарий») задаётся в самом Play-пространстве. В обычном чате Muse 3B не используется.
- **WinLLM 2.0 для старших слотов.** Flare 2.0 (Qwen2.5-7B, 80 шагов QLoRA, eval_loss 1.0414), Beam 2.0 (Qwen3-8B, 60 шагов, eval_loss 1.3383) и **Zenith 2.0** (Gemma 2 9B abliterated вместо прежней 12B; короткое QLoRA-дообучение 6 шагов, eval_loss 2.7556 — честное ограничение 8 ГБ VRAM) обучены и выложены в `VixoStudio/WinLLM-Flare-2.0-GGUF`, `WinLLM-Beam-2.0-GGUF`, `WinLLM-Zenith-2.0-GGUF`.
- **Чистка формулировок.** Из UI, каталога, документации и карточек Hugging Face убраны запрещённые надписи; вместо Play-терминов используется только «Play». JVM-тест `UiTextGuardTest` следит за текстами интерфейса.

## Скриншоты

Сняты в `preview/latest/` (и скопированы в `preview/showcase/`) на эмуляторе Android 15 в headless-режиме на подписанном release APK WinAi 1.1.0 с 13 моделями, категориями Текст / Фото / Видео / Аудио / Генерация фото / Play и разделом «Обновления»; после съёмки эмулятор остановлен. Устаревшие кадры старой версии (в том числе экран WinFoto) удалены.

| | | |
|---|---|---|
| ![Первый запуск](preview/showcase/01-first-run.png)<br>Первый запуск, автоподбор модели | ![Пустой чат](preview/showcase/02-chat-empty.png)<br>«Чем помочь?», подсказки и кнопка отправки | ![Модели](preview/showcase/04-models.png)<br>«Модели»: категории и 13 моделей |
| ![Старшие и WinVLM](preview/showcase/05-models-flagship.png)<br>Flare/Beam/Zenith 2.0, секция «Фото» | ![Настройки](preview/showcase/06-settings.png)<br>Настройки: тема, генерация, память | ![Обновления](preview/showcase/07-settings-updates.png)<br>«Настройки → Обновления»: приложение и модели ИИ |

## Возможности приложения

- Светлая и тёмная тема (системная/ручная), интерфейс на Jetpack Compose; чат, каталог моделей, настройки; стриминг токенов и остановка генерации.
- История чатов: несколько диалогов в `filesDir/chats.json`, поиск, группы по датам, переименование, удаление, копирование ответа; фото и подписи VLM сохраняются в сообщениях. Play-переписки в обычную историю не входят.
- Локальный рендерер Markdown и LaTeX (`$$...$$` через Compose-вёрстку, `$...$` упрощаются до Unicode; не полный TeX).
- Три пресета над клавиатурой — «Кратко», «По шагам», «Обычный чат»; скрытая инструкция добавляется только в запрос.
- Автоподбор основной LLM по ОЗУ (`minTotalRamMb`), VLM-слои в автоподборе не участвуют; выбор VLM-слоя для фото — автоматический по ОЗУ или вручную.
- Генерация изображений в чате: детектор запросов, план промпта активной WinLLM, WinFoto Mini на устройстве, прогресс, отмена, сохранение в Галерею; при отсутствии модели приложение предлагает открыть каталог.
- Play: отдельный экран входа по PIN, два PIN (реальное и пустое пространство), сценарий, отдельная история, отдельный движок и модель.
- Менеджер моделей: загрузка с Hugging Face и зеркал, докачка через `Range` по `.part` (206/200/416), повторы с экспоненциальным backoff, проверка SHA-256, маркер `.verified`, общий прогресс и скорость, foreground-сервис с уведомлением, удаление. Для VLM-слоёв скачиваются и проверяются два файла: основной GGUF и `mmproj`.
- Память: `mmap` включён, `mlock` выключен; оценка весов + KV-кэша + `mmproj`; ступенчатое снижение контекста, авто-потоки CPU, один активный контекст llama.cpp, реакция на нехватку памяти и `onTrimMemory`; на время генерации фото основная LLM выгружается.
- Настройки: температура, top_p, максимум токенов, контекст, потоки CPU, GPU-ускорение (только при сборке с Vulkan), тема, сведения о лицензиях.
- CPU-инференс на всех ABI; бэкенд Vulkan для llama.cpp — экспериментальный флаг `-Pwinai.vulkan=true` (не собирался и не проверялся).

## Структура репозитория

| Путь | Содержание |
|---|---|
| `models.json` | Каталог из 13 моделей: размеры, SHA-256, URL, `role` (`llm`/`vision`/`video`/`audio`/`image`/`play`), `vision`/`mmproj`, ОЗУ, контекст, лицензии, `creator: "VixoStudio"` |
| `app/src/main/java/com/winai/app/` | Kotlin-исходники: UI (`ui/`, `ui/play/`, `ui/models/`), ViewModel, загрузка, инференс (`inference/`), генерация изображений (`imagegen/`), обновления (`update/`: `SemVer`, `ModelUpdatePlanner`, `AppUpdateChecker`, `ModelCatalogUpdater`, `AppUpdateDownloader`), данные и настройки (`data/`) |
| `app/src/main/cpp/` | JNI-мосты `llama_jni.cpp` и `image_jni.cpp`, CMake, вендоренные llama.cpp v1.2.0 + libmtmd и `sdcpp/` (stable-diffusion.cpp + ggml) |
| `app/src/main/assets/models.json` | Копия каталога внутри APK (совпадает с корневым) |
| `app/src/main/res/font/` | Source Serif 4, Manrope, JetBrains Mono (SIL OFL 1.1) |
| `app/src/test/` | JVM-тесты: каталог, роли и категории, `VisionAdvisor`, `PlayAdvisor`/`PlayStore`/`PlayPins`, `ImageRequestDetector`, `UiTextGuardTest`, `ChatHistory`, `ThemeMode`, промпты и язык, форматирование, Markdown/LaTeX — **108 тестов** (включая `PlayTest`, `ImageRequestDetectorTest`, `ModelRolesTest`, `UiTextGuardTest`, `SemVerTest`, `ModelUpdatePlannerTest`, `AppUpdateCheckerTest`) |
| `preview/` | Эмулятор для предпросмотра UI, watcher inbox, галерея и эталонные скриншоты (`preview/showcase/`) |
| `research/` | Исследование баз, VLM-пар, датасет и прогоны WinVLM Lumen, референс UI Claude |
| `dataset/` | План, источники, фильтры и сборщик данных для дообучения |
| `training/` | Конфиги QLoRA, локальный тренер, финализация слотов, eval, merge, GGUF-конвейер, публикация на HF |
| `scripts/` | Тулчейн, сборка APK, preview-эмулятор, проверка каталога (с HF-токеном опционально), GGUF-метаданных и позиционирования, публикация обновлений `publish_update.py` (GitHub Releases) |
| `dist/` | `WinAi-1.3.0-universal-release-signed.apk` (3 ABI, подписан ключом VixoStudio); `WinAi-1.2.0-universal-release-signed.apk`, `WinAi-1.1.0-universal-release-signed.apk` и `WinAi-1.0.0-universal-release-unsigned.apk` — архивы прошлых версий; `dist/gguf/` (v1 + Vela/Glint), `dist/gguf-v2/` (WinLLM 2.0), `dist/gguf-v3/` (Flare/Beam/Zenith 2.0) |

Локальные журналы `Errors.md` и `NewsObnovlenie.md` ведутся только на машине и не публикуются. Старая ПК-студия WinFoto (SDXL, сервер на ПК) вынесена за пределы репозитория в `D:\runtime\winai-toolchain\winfoto-legacy\` и в поставку не входит.

## Быстрый старт и сборка APK

Требования: JDK 17, Android SDK 35, build-tools 35.0.0, NDK 27.2.12479018, CMake 3.22.1, Gradle 8.10.2.

```powershell
powershell -ExecutionPolicy Bypass -File scripts\setup_android_toolchain.ps1
powershell -ExecutionPolicy Bypass -File scripts\build_android.ps1 -Task assembleRelease
powershell -ExecutionPolicy Bypass -File scripts\build_android.ps1 -Task assembleDebug
```

По умолчанию собираются **3 ABI**: `arm64-v8a`, `armeabi-v7a` и `x86_64`; нативные библиотеки сжаты (`useLegacyPackaging=true`). В сборку входят `libwinai.so` (llama.cpp + libmtmd) и `libwinimage.so` (stable-diffusion.cpp). Флаги: `-Pwinai.includeArm32=false`, `-Pwinai.includeX86_64=false`, `-Pwinai.vulkan=true` (экспериментально), `-Pwinai.githubRepo=VixoStudio/WinAi`, `-Pwinai.catalogUrl=…`, `-Pwinai.catalogMirror=…`. Release подписывается ключом из `keystore.properties` (корень проекта или `D:/runtime/winai-toolchain/keys/keystore.properties`); без него APK остаётся неподписанным.

Финальный подписанный release WinAi **1.3.0** (3 ABI, versionCode 10300): **31 517 606 Б** (≈30,06 МБ), SHA-256 `53c514a12b5c79e34e6fa031bcab9016a529ef13fc30cb0fb4fc805f13db88c3`, файл `dist/WinAi-1.3.0-universal-release-signed.apk`. Подпись проверена `apksigner verify --print-certs`: APK Signature Scheme v2, signer `CN=VixoStudio, OU=WinAi, O=VixoStudio, L=WinAi, C=RU`, SHA-256 сертификата `1cb5c259b226f4379f9d7f26ac00408c5aa1038a37508eab2855fe809d80356e`. В APK входят `libwinai.so` и `libwinimage.so` для arm64-v8a / armeabi-v7a / x86_64 и `assets/models.json` на 13 моделей (Zenith 2.1, Lumen 1.1). Предыдущие `WinAi-1.2.0-universal-release-signed.apk`, `WinAi-1.1.0-universal-release-signed.apk` и `WinAi-1.0.0-universal-release-unsigned.apk` оставлены в `dist/` как архив.

## Автообновление, каталог моделей и подпись

**Источники обновлений приложения.** `UpdateConfig` берёт значения из BuildConfig (`winai.githubRepo` = `VixoStudio/WinAi`, `winai.catalogUrl`, `winai.catalogMirror`). Проверка идёт только по GitHub `releases/latest`; выбирается версия новее текущей по `SemVer` (`1.3.0` → versionCode 10300). APK-ассеты со словом `unsigned` игнорируются, предпочитается `universal-signed`. Скачанный APK кладётся в `filesDir/updates/`; если в релизе указан SHA-256 (GitHub `digest` или строка `SHA256: …` в описании), он проверяется. Установка — через `FileProvider` (`${applicationId}.fileprovider`, `res/xml/file_paths.xml`) и системный установщик; Android требует подтверждения установки, а при смене ключа подписи откажет в обновлении поверх.

**Публикация релиза.** `python scripts/publish_update.py --apk dist/WinAi-1.3.0-universal-release-signed.apk --version 1.3.0 --notes "…" --yes` (по умолчанию dry-run). Скрипт сам находит вход в GitHub: переменная `GITHUB_TOKEN`, команда `gh auth token` или сохранённые учётные данные Git Credential Manager (`git credential fill`); пароль/токен не печатается. Он создаёт репозиторий `VixoStudio/WinAi` (если его нет), кладёт `README.md`, `models.json`, `.gitignore`, создаёт GitHub Release `v1.3.0` и загружает подписанный APK и `models.json` (каталог моделей доступен по `releases/latest/download/models.json`). Обновления идут только через GitHub. Опубликованный релиз: [VixoStudio/WinAi v1.3.0](https://github.com/VixoStudio/WinAi/releases/tag/v1.3.0) (предыдущие — [v1.2.0](https://github.com/VixoStudio/WinAi/releases/tag/v1.2.0) и [v1.1.0](https://github.com/VixoStudio/WinAi/releases/tag/v1.1.0)).

**Политика поколений моделей.** `ModelUpdatePlanner` (чистый Kotlin, покрыт тестами): линейка определяется по id без суффикса версии (`winllm-spark-2.0` → `winllm-spark`); принимается только следующий минор (`2.0 → 2.1`, `2.1 → 2.2`); если удалённый каталог содержит только `2.2` при текущей `2.0`, выводится «Пропущено … сначала нужна 2.1»; мажорный скачок (`3.0`) не ставится автоматически; новые линейки — только `1.0`. После «Обновить каталог» принятые модели заменяются на месте и сохраняются в `filesDir/models_remote.json`; следующая проверка увидит `2.1` и предложит `2.2`. Удаление данных приложения возвращает встроенный каталог.

**Ключ подписи.** `D:\runtime\winai-toolchain\keys\winai-release.jks` (PKCS12, alias `winai`, RSA 4096, действует до 2054-05-17) и `keystore.properties` лежат вне репозитория; `app/build.gradle.kts` ищет `keystore.properties` в корне проекта или в `D:/runtime/winai-toolchain/keys/`. Сертификат: `CN=VixoStudio, OU=WinAi, O=VixoStudio, L=WinAi, C=RU`, SHA-256 `1cb5c259b226f4379f9d7f26ac00408c5aa1038a37508eab2855fe809d80356e`. Храните копию ключа: обновления поверх установленного приложения возможны только с той же подписью.

## Инструмент предпросмотра UI (`preview/`)

Поднимает эмулятор Android 15 (x86_64, WHPX) в `D:\runtime\winai-toolchain\avd`, ставит APK, проходит по экранам и собирает галерею `preview/latest/index.html`.

```powershell
powershell -ExecutionPolicy Bypass -File scripts\setup_preview_emulator.ps1   # разово
preview\watch-inbox.bat                                                        # watcher: положить .apk в preview\inbox
preview\preview-apk.bat dist\WinAi-1.3.0-universal-release-signed.apk         # разово
```

Для WinAi скрипт снимает чат, «Модели», «Настройки» (через `--es winai_screen models|settings`). Неподписанный release APK подписывается временным `preview-debug.keystore` только для предпросмотра. Подробности — `preview/README.md`.

## Модели и категории

Каталог `models.json` (и его копия в `assets`) — 13 моделей. Автор линейки — VixoStudio. Размеры — по `sizeBytes`.

| Категория | Модель | База | Квант | Размер | ОЗУ | Контекст | Лицензия | HF |
|---|---|---|---|---:|---|---|---|---|
| Текст | **WinLLM Ember 2.0** | `huihui-ai/Qwen2.5-0.5B-Instruct-abliterated-v3` | Q4_0 | 352 160 032 Б | 2–3 ГБ ОЗУ | 1024–2048 | Apache-2.0 | `VixoStudio/WinLLM-Ember-2.0-GGUF` |
| Текст | **WinLLM Spark 2.0** | `huihui-ai/Huihui-Qwen3-1.7B-abliterated-v2` | Q4_K_M | 1 107 410 720 Б | 4 ГБ ОЗУ | 2048–4096 | Apache-2.0 | `VixoStudio/WinLLM-Spark-2.0-GGUF` |
| Текст | **WinLLM Pulse 2.0** | `huihui-ai/Qwen2.5-3B-Instruct-abliterated-SFT` | Q4_K_M | 1 929 911 008 Б | 6–8 ГБ ОЗУ | 4096–4096 | Apache-2.0 | `VixoStudio/WinLLM-Pulse-2.0-GGUF` |
| Текст | **WinLLM Flare 2.0** | `huihui-ai/Qwen2.5-7B-Instruct-abliterated-v2` | Q4_K_M | 4 683 080 192 Б | 12–16 ГБ ОЗУ | 4096–8192 | Apache-2.0 | `VixoStudio/WinLLM-Flare-2.0-GGUF` |
| Текст | **WinLLM Beam 2.0** | `huihui-ai/Huihui-Qwen3-8B-abliterated-v2` | Q4_K_M | 5 027 787 808 Б | 12–16 ГБ ОЗУ | 4096–8192 | Apache-2.0 | `VixoStudio/WinLLM-Beam-2.0-GGUF` |
| Текст | **WinLLM Zenith 2.1** | `IlyaGusev/gemma-2-9b-it-abliterated` | Q4_K_M | 5 761 067 520 Б | 12–16 ГБ ОЗУ | 4096–8192 | Gemma Terms of Use | `VixoStudio/WinLLM-Zenith-2.1-GGUF` |
| Play | **WinLLM Muse 3B 1.0** *(Play, веса Pulse 2.0)* | `huihui-ai/Qwen2.5-3B-Instruct-abliterated-SFT` | Q4_K_M | 1 929 911 008 Б | 6–8 ГБ ОЗУ | 4096–4096 | Apache-2.0 | `VixoStudio/WinLLM-Muse-3B-1.0-GGUF` |
| Фото | **WinVLM Glint 1.0** | `HuggingFaceTB/SmolVLM-500M-Instruct` | Q4_K_M + mmproj Q8_0 | 303 252 160 Б + 108 783 360 Б | 2 ГБ ОЗУ | 2048–4096 | Apache-2.0 | `VixoStudio/WinVLM-Glint-1.0-GGUF` |
| Фото | **WinVLM Vela 1.0** | `mlabonne/gemma-3-4b-it-abliterated` | Q4_K_M + mmproj F16 | 2 489 894 304 Б + 851 251 104 Б | 8 ГБ ОЗУ | 2048–4096 | Gemma Terms of Use | `VixoStudio/WinVLM-Vela-1.0-GGUF` |
| Фото | **WinVLM Lumen 1.1** | `HuggingFaceTB/SmolVLM2-2.2B-Instruct` | Q4_K_M + mmproj Q8_0 | 1 112 603 616 Б + 592 523 200 Б | 6 ГБ ОЗУ | 2048–4096 | Apache-2.0 | `VixoStudio/WinVLM-Lumen-1.1-GGUF` |
| Видео | **WinVLM Motion 1.0** | `HuggingFaceTB/SmolVLM2-2.2B-Instruct` | Q4_K_M + mmproj Q8_0 | 1 112 602 656 Б + 592 523 200 Б | 6 ГБ ОЗУ | 4096–8192 | Apache-2.0 | `VixoStudio/WinVLM-Motion-1.0-GGUF` |
| Аудио | **WinVLM Hear 1.0** *(скоро в приложении)* | `openai/whisper-large-v3-turbo` | Q5_0 | 574 041 195 Б | 2–3 ГБ ОЗУ | 448–448 | MIT | `VixoStudio/WinVLM-Hear-1.0` |
| Генерация фото | **WinFoto Mini 1.0** | `Lykon/dreamshaper-8-lcm` | Q4_0 | 1 625 373 856 Б | 3 ГБ ОЗУ | 512–512 | CreativeML OpenRAIL-M | `VixoStudio/WinFoto-Mini-1.0` |

- Поля записи: `id`, `name`, `version`, `params`, `targetParams`, `paramsBillions`, `family`, `quant`, `fileName`, `sizeBytes`, `sha256`, `url`, `mirrors`, `minTotalRamMb`, `ramLabel`, `contextDefault`, `contextMax`, `mmapRequired`, `promptFormat`, `baseModel`, `baseGgufRepo`, `baseGgufFile`, `license` (+ `licenseNote`/`licenseUrl` для Gemma), `status`, `releaseNotes`, `creator`, `role`; у VLM-слоёв — объект `vision` (`mmprojFile`, `mmprojUrl`, `mmprojMirrors`, `mmprojSha256`, `mmprojSizeBytes`, `dtype`).
- Роли: `llm` (основной чат), `vision` (фото-слой WinVLM), `video` (видео-слой WinVLM), `audio` (речь, ggml `.bin`), `image` (WinFoto Mini), `play` (WinLLM Muse 3B для Play). В автоподборе основной модели участвуют только `llm`.

## WinVLM: слои для фото, видео и аудио

| Слой | Категория | База | Файлы | ОЗУ | Лицензия | HF |
|---|---|---|---|---|---|---|
| **WinVLM Glint 1.0** | Фото (слабые телефоны) | `HuggingFaceTB/SmolVLM-500M-Instruct` (0,51B) | Q4_K_M 303 252 160 Б + mmproj Q8_0 108 783 360 Б | 2 ГБ | Apache-2.0 | `VixoStudio/WinVLM-Glint-1.0-GGUF` |
| **WinVLM Vela 1.0** | Фото (средние/сильные) | `mlabonne/gemma-3-4b-it-abliterated` (4,3B) | Q4_K_M 2 489 894 304 Б + mmproj F16 851 251 104 Б | 8 ГБ | Gemma Terms of Use | `VixoStudio/WinVLM-Vela-1.0-GGUF` |
| **WinVLM Lumen 1.1** | Фото (средние телефоны) | `HuggingFaceTB/SmolVLM2-2.2B-Instruct`, LoRA VixoStudio (2,25B) | Q4_K_M 1 112 603 616 Б + mmproj Q8_0 592 523 200 Б | 6 ГБ | Apache-2.0 | `VixoStudio/WinVLM-Lumen-1.1-GGUF` |
| **WinVLM Motion 1.0** | Видео / мультикадр | `HuggingFaceTB/SmolVLM2-2.2B-Instruct` (2,25B) | Q4_K_M 1 112 602 656 Б + mmproj Q8_0 592 523 200 Б | 6 ГБ | Apache-2.0 | `VixoStudio/WinVLM-Motion-1.0-GGUF` |
| **WinVLM Hear 1.0** | Аудио / речь | `openai/whisper-large-v3-turbo` (0,81B) | ggml Q5_0 `.bin` 574 041 195 Б | 2–3 ГБ | MIT | `VixoStudio/WinVLM-Hear-1.0` |

**Lumen 1.1** — средний фото-слой: SmolVLM2-2.2B-Instruct (Apache-2.0), дообучен VixoStudio: QLoRA 4-bit только текстового декадера (LoRA r=16 α=32, 18,09 млн параметров), 240 шагов / 480 микро-батчей на 68 изображениях и 237 примерах (15,1 мин, пик VRAM 3,60 ГБ, loss 0,0088). На ПК-тесте 1.1 заметно лучше 1.0: точнее идентичность «Я — WinVLM Lumen от VixoStudio…», в чеке распознаны итог 839.50 и НДС 139.92, цены 58.00 / 94.50 / 288.00, заголовок вывески «ПИВО 24»; при этом мелкие названия искажаются, а свободные описания сцен остаются слабыми (возможны повторы в хвосте; `--repeat-penalty 1.2` помогает, но связность низкая) — для документов используйте WinVLM Vela 1.0.



**Фото-слой в чате.** Пользователь прикрепляет фото → `WinAiViewModel.preparePhotoLayer` проверяет выбранный слой (`VisionAdvisor.pick`: ручной выбор → самый способный скачанный, влезающий в ОЗУ → самый лёгкий скачанный; если ничего не скачано — рекомендация по ОЗУ) → `ensureVisionLayerLoadedLocked` загружает слой и `mmproj` → `PromptBuilder.VISION_SYSTEM_PROMPT`/`VISION_USER_PROMPT` просят коротко описать изображение и дословно переписать видимый текст → описание попадает в сообщение пользователя (`withVisionCaption`), а скрытая подсказка `languageHint` заставляет основную LLM ответить на языке пользователя; пользователь видит раскрывающийся блок «WinVLM увидел · может ошибаться». В приложении основная LLM выгружается перед загрузкой VLM-слоя и перезагружается после описания.

- **Vela** на ПК (`llama-mtmd-cli`, CPU): чек и доска объявлений — все числа и строки верны; газета — 572 символа, все числа верны; пейзаж — связное русское описание. Скорость 66–98 с на изображение (≈45 с кодирование Gemma 3), пик private ~3,4 ГБ. Для Vela лимит ответа 512 токенов; Q8_0 mmproj падал в libmtmd 1.2.0, поэтому используется F16. В эмуляторе с 6 ГБ ОЗУ Vela не завершила работу — нужен телефон с 8 ГБ ОЗУ.
- **Glint**: простые сцены описывает (10–25 с на ПК CPU), но на русских промптах к текстовым изображениям повторяет инструкцию или зацикливается — для документов выбирайте Vela или Lumen.
- **Motion 1.0** (ПК, `llama-mtmd-cli`, CPU): 4 кадра с надписями — все 4 распознаны по порядку (114 с); пейзаж — связное описание (62 с); 3 кадра движения мяча — движение определено, мелкие детали сцены может путать; плотный русский текст газеты — повтор/галлюцинация, для OCR не подходит. Предназначен для подачи видео кадрами/мультикадром.
- **Hear 1.0** (ПК, whisper.cpp через `pywhispercpp`, CPU): английский и русский тестовые WAV распознаны практически дословно; при явном языке точность выше, чем при автодетекте. В приложении пока нет встроенного движка расшифровки — модель опубликована и доступна в каталоге для загрузки.
- **Ограничения:** встроенная подача видео/аудио в чат появится отдельным шагом; сейчас WinVLM Motion/Hear — опубликованные модели в категориях «Видео» и «Аудио», а в чате работает фото-цепочка (Glint/Vela/Lumen). Vela и Zenith распространяются по Gemma Terms of Use.

## WinFoto Mini — генерация изображений в чате

Генерация полностью локальная: ПК-сервер не нужен, интернет после скачивания модели не требуется. В приложении за это отвечает движок **stable-diffusion.cpp** (`5498cc0d`, ggml `2d3876d5`, вендорен в `app/src/main/cpp/sdcpp/`), собранный отдельной нативной библиотекой `libwinimage.so` (JNI `ImageBridge` + 10 функций, экспорт символов скрыт version script `winimage.map`, поэтому ggml внутри `libwinimage.so` не конфликтует с ggml в `libwinai.so`). В движок добавлен патч WinAi для отмены генерации между шагами.

| Параметр | Значение |
|---|---|
| Модель | **WinFoto Mini 1.0** — DreamShaper 8 LCM (SD 1.5 + LCM LoRA), UNet ~0,86 млрд, CLIP ViT-L, VAE |
| Файл | `WinFoto-Mini-1.0-Q4_0.gguf`, 1 625 373 856 Б (≈1,51 ГиБ), SHA-256 `a59b0154…78866` |
| HF | [VixoStudio/WinFoto-Mini-1.0](https://huggingface.co/VixoStudio/WinFoto-Mini-1.0) (GGUF, README, LICENSE, manifest) |
| Лицензия | CreativeML OpenRAIL-M |
| Настройки | 512×512 (на слабом устройстве 384×384), 4 шага (2–6), CFG 1.5, сэмплер LCM, негатив `blurry, low quality, watermark`; промпт на английском |
| Память | на CPU пик ~1,7–2,0 ГБ (веса 1,55 ГБ + буферы), на устройстве закладывать ~2,0–2,5 ГБ |
| Резерв | WinFoto Nano 1.0 (Tiny-SD, Q4_K, 739 МБ, 20 шагов, CFG 7.0, Euler a) — только локально, на HF не выгружалась |

**Как это работает в чате.** `ImageRequestDetector` (кириллица и латиница, без `\b`/`\w`) распознаёт запросы вида «сгенерируй фото …», «нарисуй …», «создай картинку …», «generate an image …», «draw a …» и извлекает описание сцены, не срабатывая на обычные сообщения. `WinAiViewModel.startImageGeneration` добавляет сообщение пользователя и пузырь ассистента, собирает контекст последних сообщений (включая `visionCaption` от WinVLM), просит активную WinLLM через `PromptBuilder.IMAGE_PLANNER_SYSTEM_PROMPT` составить один короткий английский промпт (до 60 слов), затем выгружает основную LLM, загружает `WinFoto-Mini-1.0-Q4_0.gguf` через `ImageEngine.load`, генерирует PNG в `filesDir/chat_images/gen-<id>.png` с прогрессом «Рисую изображение… N%» и освобождает движок в `finally`. После этого сообщение сохраняется в истории с `generatedImagePath` и показывается в чате с кнопкой «Сохранить» в Галерею (`ImageSaver`: MediaStore, `Pictures/WinFoto`, на API 26–28 — папка приложения с показом пути). Кнопка «Стоп» вызывает `ImageEngine.cancel()` и отменяет корутину; ошибки показываются в сообщении. Если модель WinFoto не скачана, приложение предлагает открыть каталог. Пока идёт генерация, ввод в чат заблокирован, как и при обычном ответе.

**Проверено на хосте** (официальный prebuilt `sd-cli` master-400a530, модели — наши файлы; хост был частично занят другими задачами, поэтому времена пессимистичны):
- CPU, 512×512, 4 шага, CFG 1.5, LCM, 8 потоков: **116,2 с** (загрузка ~2 с, сэмплирование 79,0 с, VAE-декод 33,3 с), пик RAM **1928 МБ**, PNG 512×512 «рыжий лис в осеннем лесу» — качество хорошее.
- CPU, 384×384, 4 шага: **66,2 с**, пик RAM 1695 МБ.
- GPU Vulkan (RTX 5060 Laptop, 8 ГБ), 512×512, 4 шага: **89,5 с**; первый шаг 46,6 с (создание Vulkan-пайплайнов), далее ~0,12 с/шаг, VAE-декод 12,5 с; пик RAM 1049 МБ, пик VRAM по nvidia-smi 6,4–7,5 ГБ (WDDM).
- Сборка: `libwinimage.so` для `arm64-v8a`, `armeabi-v7a`, `x86_64` (после strip 15,78 / 14,97 / 16,04 МБ), release APK ~30 МБ; R8 сохраняет `ImageBridge` и native-методы (проверено `mapping.txt`/`dexdump`).

**Vulkan/OpenCL на Android.** Флаг `-Pwinai.vulkan=true` теперь прокидывается и в sdcpp (`SD_VULKAN=ON`), configure для `arm64-v8a` проходит (NDK r27: stub `libvulkan.so`, `glslc`), но сборка **заблокирована** отсутствием host C++ компилятора для утилиты `vulkan-shaders-gen` (`cl.exe`/`g++.exe` на машине нет). OpenCL не включался: в NDK нет OpenCL SDK. Поэтому на устройстве по умолчанию работает **CPU-бэкенд ggml** (NEON/AVX); Vulkan-вариант `.so` не собран и на устройстве не проверялся.

**Ограничения (честно).** Реальный инференс на Android-устройстве или эмуляторе не выполнялся (эмулятор выключен по условию, физического устройства нет): проверены нативная сборка всех ABI, экспорт JNI, упаковка в APK и R8, а сам рендер — на хосте через `sd-cli` более новой сборки (master-400a530), не на точном пине `5498cc0d`. Ожидаемое время на телефоне — десятки секунд — минуты на CPU; при первом запуске смотреть logcat `WinAiImage`. WinFoto Nano на HF не выгружалась и в каталоге не заявлена.

## Play и WinLLM Muse 3B 1.0

- **Вход.** В Play вход по 4-значному PIN. При первом входе задаются два PIN: основной и второй (`PlayPins` — соль + SHA-256, в открытом виде не хранятся). Основной PIN открывает реальные Play-чаты; второй открывает пустое пространство — реальные переписки при этом не удаляются и не показываются.
- **Хранение.** Реальные и пустые Play-чаты лежат раздельно (`play_real.json` / `play_decoy.json`) в приватной папке приложения и не попадают в обычную историю чатов.
- **Сценарий.** В Play-пространстве можно задать «Кто она», «Кто я» и «Сценарий» (место, время, настроение, завязка). `PromptBuilder.playSystemPrompt` собирает системный промпт WinLLM Muse 3B с учётом сценария и выбранного чата.
- **Модель.** **WinLLM Muse 3B 1.0** (`role: play`, 3,1B, Qwen 2.5 3B + QLoRA VixoStudio, Q4_K_M 1 929 911 008 Б) — отдельный HF-репозиторий `VixoStudio/WinLLM-Muse-3B-1.0-GGUF`; веса соответствуют WinLLM Pulse 2.0. В Play используется отдельный движок `playEngine`, основная LLM чата выгружается. Выбор модели — `PlayAdvisor` по ОЗУ; если модель не скачана, экран Play предлагает открыть каталог.

## Данные для дообучения

- Датасет `data/processed/{train.jsonl, val.jsonl, stats.json, READY}`: **5643 примера** (5474 train / 169 val), **3,14 млн токенов** (токенизатор Qwen2.5-0.5B), доля русского ~13%, формат `messages` (`system`/`user`/`assistant`).
- 17 из 19 источников `data/sources_scout.json`; исключены `camel_physics`/`camel_chemistry` (зависание на удалённых zip) и `ru_evol_instruct`/`ru_turbo_alpaca` (`datasets` 5.x не поддерживает dataset-скрипты). Причины — `data/processed/SOURCES_ERRORS.txt`, план и лицензии — `dataset/PLAN.md`. Датасет и веса баз в репозиторий не входят.

## Дообучение WinLLM

Метод: QLoRA 4-bit NF4 double-quant (`transformers 5.27.1 + peft 0.22.0 + bitsandbytes 0.51.0`, `torch 2.11.0+cu128`, нативный Windows-тренер `training/train_winllm_local.py`), assistant-only лосс, `paged_adamw_8bit`, cosine LR, gradient checkpointing; merge в 16-bit HF (для старших слотов — потоковый in-place `training/merge_lora_stream_v3.py`), конвертация GGUF, квантизация llama.cpp; eval через `llama-cli`. Датасет: `data/processed/{train,val}.jsonl`, 5474 train / 169 val, 3,14 млн токенов, доля русского ~13%.

**Малые слоты 2.0** (полный датасет, `outputs-v2/`, `dist/gguf-v2/`):

| Слот | Статус | Примеров | Шаги / эпохи | seq / eff.batch | LoRA | train_loss | eval_loss | Время | Пик VRAM | GGUF |
|---|---|---|---:|---|---|---:|---:|---:|---:|---|
| Ember 2.0 | **done** | 5474 | 446 / 1,3 | 512 / 16 | r16 α32 | 1,1112 | 1,0428 | 24,4 мин | 2,86 ГиБ | Q4_0, 352 160 032 Б, sha `8e871ef1…` |
| Spark 2.0 | **done** | 5474 | 429 / 1,25 | 512 / 16 | r16 α32 | 1,0080 | 0,9002 | 55,2 мин | 4,57 ГиБ | Q4_K_M, 1 107 410 720 Б, sha `f4d2d86f…` |
| Pulse 2.0 | **done** | 5474 | 857 / 1,25 | 448 / 8 | r32 α64 | 0,8882 | 0,8167 | 110,4 мин | 4,51 ГиБ | Q4_K_M, 1 929 911 008 Б, sha `fef73a3f…` |

**Качество 2.0 (честно):** **Spark 2.0** — лучший: верно решает `3x + 7 = 22` по шагам (`x = 5`), связно отвечает по-русски и по-английски, объясняет дождь и фотосинтез (местами упрощённо). **Pulse 2.0** — хорошо решает математику и физику, отвечает по-английски; на открытом вопросе о фотосинтезе галлюцинирует, без системного промпта может назвать себя базовой Qwen (в приложении задан системный промпт WinAi). **Ember 2.0** — метрики улучшились, но 0,5B-модель путает шаги, повторяется и иногда отвечает по-английски на «Привет»; для сложных задач выбирайте Spark/Pulse. Eval-сэмплы — `outputs-v2/<slot>/eval_samples.txt`.

**Старшие слоты 2.0** (QLoRA на 8 ГБ VRAM, артефакты `outputs-v3/`, GGUF `dist/gguf-v3/`):

| Слот | База | Шаги / эпохи | seq / eff.batch | LoRA | train_loss | eval_loss | Время | Пик VRAM | GGUF Q4_K_M |
|---|---|---|---:|---|---:|---:|---:|---:|---|
| Flare 2.0 | `huihui-ai/Qwen2.5-7B-Instruct-abliterated-v2` (7,6B) | 80 / 0,625 | 192 / 8 | r8 α16 | 1,3527 | 1,0414 | 646,6 с | 8,69 ГиБ | 4 683 080 192 Б, sha `f7f84aef…` |
| Beam 2.0 | `huihui-ai/Huihui-Qwen3-8B-abliterated-v2` (8,2B) | 60 / 0,469 | 192 / 8 | r8 α16 | 1,7462 | 1,3383 | 651,5 с | 9,67 ГиБ | 5 027 787 808 Б, sha `59f1ea5e…` |
| Zenith 2.1 | `IlyaGusev/gemma-2-9b-it-abliterated` (Gemma 2 9,2B) | 60 / 0,117 | 128 / 2 | r8 α16 | 1,7290 | 1,4084 | 1806,9 с | 9,74 ГиБ | 5 761 067 520 Б, sha `627b0762…` |

- **Flare 2.0:** QLoRA 4-bit NF4 (seq 192, batch 1, grad_accum 8, lr 1e-4 cosine, LoRA r=8 α=16 на q/k/v/o, paged_adamw_8bit, gradient checkpointing), 80 шагов на 1024 примерах; eval Q4_K_M (4 промпта, n=128): верные шаги `3x+7=22 → x=5`, корректное объяснение рассеяния света, связный рассказ про дождь, приветствие по-русски. Дополнительный прогон +80 шагов (eval_loss 1,1158) в финальную публикацию не включён — метрика хуже.
- **Beam 2.0:** QLoRA 4-bit, 60 шагов; eval Q4_K_M: базовая Qwen3-8B даже с шаблоном `qwen3_nothink` склонна уходить в блок рассуждений, поэтому ответы на математику/физику обрываются на 128 токенах (в рассуждениях видны верные шаги), приветствие по-русски — «Привет! 😊 Как дела? …». Ограничение зафиксировано в карточке HF и в `releaseNotes`.
- **Zenith 2.1 (9B, второе поколение после короткой 2.0):** база Gemma 2 9B abliterated (9,25B, контекст 8192, Gemma Terms of Use); QLoRA 4-bit, 60 шагов (0,117 эпохи на 1024 примерах), seq 128, grad_accum 2, LoRA r8 α16, lr 2e-4: train_loss 1,7290, eval_loss 1,4084 (32 val) против 3,2309 / 2,7556 у 6-шаговой Zenith 2.0; 1806,9 с (30,1 с/шаг), пик VRAM 9,74 ГиБ. Eval Q4_K_M (`llama-completion` с Gemma-шаблоном, n=128): `3x + 7 = 22 → x = 5` верно и компактно, en-sky корректен (Rayleigh scattering), ru-rain — полное объяснение без обрыва (у 2.0 обрывалось), приветствие по-русски. Обучение всё ещё короткое (0,117 эпохи) — для полного нужна GPU ≥24 ГБ VRAM; это честно указано в карточке. Zenith 2.0 (6 шагов) и репозиторий-архив остаются на HF.
- Адаптеры и merged-чекпоинты лежат локально (`outputs-v3/<slot>/`), на HF выгружаются только GGUF.

## Публикация на Hugging Face

Токен VixoStudio (write) хранился вне репозитория (`D:\runtime\winai-toolchain\.hf_token`) и удалён после загрузок; в файлах и документации секретов нет. Содержимое репозиториев, размеры и LFS SHA-256 проверены через HF API.

**WinLLM (модели, GGUF):**
- [VixoStudio/WinLLM-Ember-2.0-GGUF](https://huggingface.co/VixoStudio/WinLLM-Ember-2.0-GGUF) — `WinLLM-Ember-2.0-Q4_0.gguf`, 352 160 032 Б, LFS `8e871ef145c6…`.
- [VixoStudio/WinLLM-Spark-2.0-GGUF](https://huggingface.co/VixoStudio/WinLLM-Spark-2.0-GGUF) — `WinLLM-Spark-2.0-Q4_K_M.gguf`, 1 107 410 720 Б, LFS `f4d2d86fde2b…`.
- [VixoStudio/WinLLM-Pulse-2.0-GGUF](https://huggingface.co/VixoStudio/WinLLM-Pulse-2.0-GGUF) — `WinLLM-Pulse-2.0-Q4_K_M.gguf`, 1 929 911 008 Б, LFS `fef73a3f7b72…`.
- [VixoStudio/WinLLM-Flare-2.0-GGUF](https://huggingface.co/VixoStudio/WinLLM-Flare-2.0-GGUF) — `WinLLM-Flare-2.0-Q4_K_M.gguf`, 4 683 080 192 Б, LFS `f7f84aef619a…`.
- [VixoStudio/WinLLM-Beam-2.0-GGUF](https://huggingface.co/VixoStudio/WinLLM-Beam-2.0-GGUF) — `WinLLM-Beam-2.0-Q4_K_M.gguf`, 5 027 787 808 Б, LFS `59f1ea5ea31c…`.
- [VixoStudio/WinLLM-Zenith-2.1-GGUF](https://huggingface.co/VixoStudio/WinLLM-Zenith-2.1-GGUF) — `WinLLM-Zenith-2.1-Q4_K_M.gguf`, 5 761 067 520 Б, LFS `627b07622893…` (Gemma 2 9B, QLoRA 60 шагов, eval_loss 1,4084); прежний `WinLLM-Zenith-2.0-GGUF` остаётся архивом.
- [VixoStudio/WinLLM-Muse-3B-1.0-GGUF](https://huggingface.co/VixoStudio/WinLLM-Muse-3B-1.0-GGUF) — `WinLLM-Muse-3B-1.0-Q4_K_M.gguf`, 1 929 911 008 Б, LFS `fef73a3f7b72…` (Play-модель).
- Старые `WinLLM-Ember-1.0-GGUF`, `WinLLM-Spark-1.0-GGUF`, `WinLLM-Pulse-1.0-GGUF` остаются как архив v1.

**WinVLM (слои, GGUF / ggml):**
- [VixoStudio/WinVLM-Glint-1.0-GGUF](https://huggingface.co/VixoStudio/WinVLM-Glint-1.0-GGUF) — `WinVLM-Glint-1.0-Q4_K_M.gguf` + `WinVLM-Glint-1.0-mmproj-Q8_0.gguf`.
- [VixoStudio/WinVLM-Vela-1.0-GGUF](https://huggingface.co/VixoStudio/WinVLM-Vela-1.0-GGUF) — `WinVLM-Vela-1.0-Q4_K_M.gguf` + `WinVLM-Vela-1.0-mmproj-F16.gguf`.
- [VixoStudio/WinVLM-Lumen-1.1-GGUF](https://huggingface.co/VixoStudio/WinVLM-Lumen-1.1-GGUF) — `WinVLM-Lumen-1.1-Q4_K_M.gguf` (1 112 603 616 Б, LFS `91405630…`) + `WinVLM-Lumen-1.1-mmproj-Q8_0.gguf` (592 523 200 Б). Прежний `WinVLM-Lumen-1.0-GGUF` остаётся архивом.
- [VixoStudio/WinVLM-Motion-1.0-GGUF](https://huggingface.co/VixoStudio/WinVLM-Motion-1.0-GGUF) — `WinVLM-Motion-1.0-Q4_K_M.gguf` + `WinVLM-Motion-1.0-mmproj-Q8_0.gguf`.
- [VixoStudio/WinVLM-Hear-1.0](https://huggingface.co/VixoStudio/WinVLM-Hear-1.0) — `WinVLM-Hear-1.0-large-v3-turbo-q5_0.bin`.

**WinFoto:**
- [VixoStudio/WinFoto-Mini-1.0](https://huggingface.co/VixoStudio/WinFoto-Mini-1.0) — `WinFoto-Mini-1.0-Q4_0.gguf`, 1 625 373 856 Б, LFS `a59b01541f14…`, лицензия CreativeML OpenRAIL-M.
- Старые SDXL-репозитории `VixoStudio/WinFoto-Ember-1.0`, `WinFoto-Pulse-1.0`, `WinFoto-Flare-1.0` остаются как архив; их карточки и теги очищены от запрещённых надписей. В приложении эти SDXL-модели не используются.

- Адаптеры, merged-чекпоинты и датасет на HF не выгружались — только GGUF, mmproj и веса WinFoto. В GitHub ничего не публиковалось.

## Проверено / не проверено

| Проверено | Результат |
|---|---|
| JVM-тесты приложения | **108 OK**, 0 ошибок (каталог, роли и категории, `VisionAdvisor`, `PlayAdvisor`/`PlayStore`/`PlayPins`, `ImageRequestDetector` + негативные случаи, `UiTextGuardTest`, `ChatHistory`, `ThemeMode`, промпты и язык, Markdown/LaTeX, а также 14 новых тестов обновлений: `SemVerTest` 4, `ModelUpdatePlannerTest` 7, `AppUpdateCheckerTest` 3) |
| `assembleDebug` и `assembleRelease` (R8 + shrinkResources) | OK, 3 ABI; release 1.3.0 **подписан** ключом VixoStudio, `apksigner verify --print-certs` — Verifies (v2), сертификат SHA-256 `1cb5c259…0356e`; в APK `libwinai.so` и `libwinimage.so` для arm64-v8a / armeabi-v7a / x86_64, `assets/models.json` побайтово совпадает с корневым каталогом (13 моделей); R8 сохраняет `ImageBridge`/`nativeImage*` |
| `validate_catalog.py --check-hf` | OK: 13 моделей, размеры, SHA-256 и URL подтверждены HF (с `HF_TOKEN` в окружении); `models.json` = `assets/models.json` |
| HF API | 21 публичный репозиторий VixoStudio: 5 `WinLLM-*-2.0-GGUF` (Ember, Spark, Pulse, Flare, Beam), `WinLLM-Zenith-2.1-GGUF`, `WinLLM-Muse-3B-1.0-GGUF`, 3 архивных `WinLLM-*-1.0-GGUF`, `WinVLM-{Glint,Vela}-1.0-GGUF`, `WinVLM-Lumen-1.1-GGUF`, `WinVLM-Motion-1.0-GGUF`, `WinVLM-Hear-1.0`, `WinFoto-Mini-1.0` и 3 архивных SDXL `WinFoto-*-1.0` (плюс архивные `WinLLM-Zenith-2.0-GGUF` и `WinVLM-Lumen-1.0-GGUF`); размеры, LFS SHA-256 и карточки (0 запрещённых слов) проверены |
| GitHub Releases | Репозиторий [VixoStudio/WinAi](https://github.com/VixoStudio/WinAi) (public, ветка main, автор коммитов VixoStudio); релиз [v1.3.0](https://github.com/VixoStudio/WinAi/releases/tag/v1.3.0): `WinAi-1.3.0-universal-release-signed.apk` (31 517 606 Б, digest `sha256:53c514a1…`) и `models.json` (21 290 Б, `sha256:b070e685…`); каталог доступен по `releases/latest/download/models.json` и `raw.githubusercontent.com/VixoStudio/WinAi/main/models.json`; в репозитории README и скриншоты `preview/showcase/`; предыдущие релизы `v1.2.0` и `v1.1.0` сохранены |
| training: `unittest` / dataset: `unittest` | 33 OK / 13 OK |
| `check_positioning.py` | 0 нарушений |
| Реальное обучение WinLLM 2.0 | Ember/Spark/Pulse — полный датасет (`outputs-v2/`); Flare 2.0 (80 шагов), Beam 2.0 (60 шагов), Zenith 2.1 (60 шагов, Gemma 2 9B, eval_loss 1,4084) — `outputs-v3/`, GGUF `dist/gguf-v3/`, HF-публикация подтверждена |
| WinVLM Lumen 1.1 | QLoRA 4-bit 240 шагов на 68 изображениях / 237 примерах (905,5 с, пик VRAM 3,60 ГБ, loss 0,0088), адаптер 72,4 МБ, merged → F16 → Q4_K_M, HF `WinVLM-Lumen-1.1-GGUF` подтверждён; на ПК лучше идентичность и OCR чеков (итог/НДС, цены), свободные описания сцен слабые |
| WinVLM Motion / Hear на ПК | Motion: 4 кадра с надписями распознаны по порядку (114 с), пейзаж описан, движение мяча определено, плотный текст — слабо; Hear: EN/RU WAV распознаны почти дословно (pywhispercpp, CPU) |
| WinFoto Mini на хосте | `sd-cli` master-400a530: CPU 512×512/4 шага — 116,2 с, пик RAM 1928 МБ; 384×384 — 66,2 с, 1695 МБ; GPU Vulkan RTX 5060 — 89,5 с, пик VRAM 6,4–7,5 ГБ; Nano (Tiny-SD) CPU 20 шагов — 221 с, 1926 МБ |
| Эмулятор Android 15 x86_64 (headless, WinAi 1.3.0 signed APK) | Установка подписанного APK и запуск OK: первый запуск с подбором модели (WinLLM Ember 2.0 для 2,9 ГБ ОЗУ), пустой чат с подсказками и кнопками фото/видео, «Модели» — 13 моделей в секциях «Текст» и «Фото», бейдж WinVLM у Glint 1.0, «Настройки», раздел «Обновления» (Приложение 1.3.0 · GitHub Releases; Модели ИИ — шаги 2.0 → 2.1 → 2.2, кнопки «Проверить» и «Проверить модели»); снято 6 валидных PNG 1080×2400 (`preview/latest/`), эмулятор после съёмки остановлен. Сценарии Play, генерации фото, выбора видео и реальной установки APK-обновления в эмуляторе не прогонялись: нужны скачанные модели и видеофайл |

| Не проверено | Причина |
|---|---|
| Реальное ARM-устройство | нет физического устройства; проверка на эмуляторе x86_64 |
| Рендер WinFoto Mini на Android-устройстве/эмуляторе | проверены сборка всех ABI, JNI-экспорт, R8 и упаковка в APK; сам рендер проверен на хосте через `sd-cli` (более новый prebuilt master-400a530, не точный пин `5498cc0d`) |
| Vulkan-бэкенд `libwinimage.so` под Android | не собран: для `vulkan-shaders-gen` нужен host C++ тулчейн (VS Build Tools с C++ workload или MinGW-w64); OpenCL в NDK отсутствует; по умолчанию работает CPU |
| Vela и Lumen на телефонах с 8 ГБ ОЗУ | проверены на ПК (`llama-mtmd-cli`, CPU); в 6-ГБ эмуляторе Vela не завершила изображение из-за памяти |
| Motion и Hear в приложении | WinVLM Motion 1.0 работает в чате (видео разбирается по 4 кадрам-коллажу, без звука); WinVLM Hear 1.0 помечен `status: "soon"` — расшифровки аудио в чате пока нет |
| Полное обучение Zenith 2.1 | 60 шагов QLoRA (0,117 эпохи по 1024 примерам) — заметно лучше 6-шаговой 2.0 (eval_loss 1,4084 против 2,7556), но для полного обучения 9B нужна GPU ≥24 ГБ VRAM и время |
| Flare/Beam/Zenith в рантайме Android | нужен телефон с 12–16 ГБ ОЗУ; в эмуляторе с 3 ГБ не запускались |
| Сборка `-Pwinai.vulkan=true` для llama.cpp | бэкенд Vulkan не собран и не протестирован |

## Ограничения и риски

- **Модели и обучение.** Ember/Spark/Pulse 2.0 обучены на полном датасете (1,25–1,3 эпохи); Flare 2.0 и Beam 2.0 — короткое QLoRA (80 и 60 шагов, 1024 примера), Beam склонна уходить в блок рассуждений Qwen3; **Zenith 2.1** — 60 шагов QLoRA (0,117 эпохи, eval_loss 1,4084 против 2,7556 у 2.0), всё ещё короткое обучение для 9B; **WinLLM Muse 3B 1.0** — те же веса, что Pulse 2.0, в отдельном файле и репозитории; Glint, Vela и Motion — базовые веса без дообучения, Hear — базовый Whisper; **Lumen 1.1** — 240-шаговое LoRA (лучше OCR чеков и идентичность, но свободные описания сцен и мелкий текст слабые — для документов Vela). Качество Ember 0,5B ограничено (повторы, путаница в шагах, иногда английский на русское приветствие).
- **WinFoto Mini.** На реальном Android-устройстве генерация не проверялась (эмулятор выключен по условию); Vulkan-вариант `libwinimage.so` не собран (нет host C++ тулчейна), OpenCL в NDK отсутствует — работает CPU-бэкенд; WinFoto Nano (Tiny-SD) локальна и на HF не выгружена. На слабом устройстве используйте 384×384; модель 1,6 ГБ выгружается после каждой картинки, при нехватке памяти приложение останавливает генерацию с понятной ошибкой.
- **WinVLM Motion и Hear.** Motion 1.0 работает в чате: видео разбирается по 4 кадрам-коллажу (звук не анализируется, длинные клипы не разбиваются на части); Hear 1.0 пока помечен «Скоро в приложении» — встроенной расшифровки аудио в чате нет.
- **Play.** PIN ограничивает вход в интерфейс, но не шифрует файлы `play_real.json`/`play_decoy.json`; смена PIN и управление чатами (переименование, удаление одного/всех) реализованы, но сброса забытого PIN нет; после 5 неверных PIN действует пауза 15 с, которая сбрасывается выходом с экрана. В Play используется отдельный движок `playEngine`, основная LLM выгружается.
- **Лицензии.** Vela и Zenith 2.1 (а также архивная Zenith 2.0) распространяются по Gemma Terms of Use; остальные WinLLM/WinVLM-модели — Apache-2.0 или MIT; WinFoto Mini — CreativeML OpenRAIL-M; архивные SDXL WinFoto — CDLA-Permissive-2.0 и условия апстримов.
- **Датасет.** 17/19 источников, доля русского ~13%, есть NC-лицензии (`camel-ai/*`, `allenai/sciq`) — для коммерческого использования заменить (см. `dataset/PLAN.md`).
- **Сборка и обновления.** Release APK подписан собственным ключом VixoStudio (v2); ключ и пароли — только в `D:\runtime\winai-toolchain\keys`, без резервной копии ключа обновления поверх установленного приложения станут невозможны. Автообновление приложения и каталога моделей работает только через публичные GitHub Releases (`VixoStudio/WinAi`, релиз `v1.1.0` с APK и `models.json`); для публикации следующих версий — `scripts/publish_update.py` (вход через `GITHUB_TOKEN`, `gh auth token` или Git Credential Manager). Нативные библиотеки сжаты (`useLegacyPackaging=true`); `armeabi-v7a` не использует llamafile sgemm — большие модели запускайте на `arm64-v8a`; `preview/` требует Windows + WHPX.
- **Размеры баз** отличаются от целевых меток: Spark 1,7B, Pulse 3,1B, Flare 7,6B, Beam 8,2B, Zenith 9,2B, Lumen 2,2B, Motion 2,2B, Hear 0,8B, WinFoto Mini — UNet ~0,86B.

## Лицензии и благодарности

- [llama.cpp / ggml / libmtmd](https://github.com/ggml-org/llama.cpp) — MIT; вендоренная копия v1.2.0 (`7b923e60af99239b876f33c192b736623ab573cf`).
- [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp) — MIT, ревизия `5498cc0d67b0f95b4ef6004890b18cdbe3678175`; ggml `2d3876d554551d35c06dccc5852be50d5fd2a275`.
- [whisper.cpp](https://github.com/ggerganov/whisper.cpp) — MIT (формат ggml для WinVLM Hear 1.0).
- Шрифты [Source Serif 4](https://github.com/adobe-fonts/source-serif), [Manrope](https://github.com/sharanda/manrope), [JetBrains Mono](https://github.com/JetBrains/JetBrainsMono) — SIL Open Font License 1.1.
- Базовые модели WinLLM и WinVLM: Apache-2.0 (Qwen2.5/Qwen3, SmolVLM-500M, SmolVLM2-2.2B), [Gemma Terms of Use](https://ai.google.dev/gemma/terms) (Gemma 2 9B, Gemma 3 4B), MIT (Whisper large-v3-turbo).
- WinFoto Mini: DreamShaper 8 LCM (SD 1.5 + LCM LoRA), лицензия CreativeML OpenRAIL-M; архивные SDXL-версии WinFoto — CDLA-Permissive-2.0 и условия апстримов.
- Датасеты — по лицензиям отдельных источников (MIT, Apache-2.0, CC-BY-4.0, CC-BY-SA-3.0, ODC-BY, CC-BY-NC-4.0, CC-BY-NC-3.0); перечень — в `dataset/PLAN.md`.
