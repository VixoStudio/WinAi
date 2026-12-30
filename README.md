# WinAi

WinAi — приложение на Android: локальный приватный ИИ-ассистент с чатом, историей диалогов, светлой и тёмной темой, пониманием фото и видео через VLM-слои **WinVLM**, генерацией изображений моделью **WinFoto Mini** и облачной онлайн-моделью **WinLLM Orbit** (без регистрации и ключей). Автор и создатель линеек **WinLLM**, **WinVLM**, **WinFoto** и приложения — **VixoStudio**. Стек: Kotlin + Jetpack Compose; вендоренные llama.cpp **v1.2.0** с **libmtmd** (чат и VLM) и stable-diffusion.cpp `5498cc0d` + ggml (отдельная библиотека `libwinimage.so`); package `com.winai.app`, версия **2.1.0** (versionCode 20100), `minSdk 26`, `compileSdk`/`targetSdk` 35.

Веса не входят в APK: после загрузки моделей интернет не требуется (кроме онлайн-режима), история чатов и файлы моделей хранятся на устройстве (`allowBackup=false`). В каталоге **5 локальных моделей**: **Текст** — WinLLM Spark 2.1 и Pulse 2.1; **Фото и видео** — WinVLM Glint 1.0 и Lumen 1.1; **Рисунок** — WinFoto Mini 1.0. Плюс встроенная облачная модель **WinLLM Orbit** (вкладка «Онлайн») — без загрузки, без регистрации и ключей, нужен только интернет.

## Что нового (30 декабря 2026, обновление 7 — WinAi 2.1.0)

- **Онлайн без регистрации и ключей.** WinLLM Orbit работает через открытые OpenAI-совместимые сервисы без аккаунта и API-ключей: основной Pollinations classic (`openai`), резервные FLM (`auto`) и ApiAiFree (`free-ai`). Если сервис перегружен или не ответил, клиент автоматически переключается на следующий. Поддержаны SSE-стриминг, `reasoning`/`reasoning_content`, отмена запроса разрывом соединения, понятные ошибки на русском. Поля ключа и привязка к одному сервису полностью удалены из приложения, настроек и хранилища. Фото и видео онлайн-модель не принимает — для них есть локальные Spark/Pulse с WinVLM.
- **Собственный веб-поиск без ключей.** `data/WebSearch.kt`: запрос идёт в FreeSerp (`freeserp.ai`) с запасным разбором DuckDuckGo Lite, затем приложение выкачивает текст топ-2 страниц, подмешивает выдержки в промпт и добавляет блок «Источники» со ссылками. В настройках остались только переключатель «Искать в интернете и открывать сайты» и скорость ответа «Быстро / Вдумчиво».
- **Режимы на одном уровне.** В шапке главного экрана — спокойный таб-бар с подчёркиванием **Чат / Картинки / Разговор / Play** (без круглых пилюль). «Картинки» — студия WinFoto с подсказками и строкой стилей (Авто/Фото/Рисунок/Аниме/Кино/Минимализм/Карандаш); «Разговор» открывает полноэкранный голосовой режим; Play ведёт в переделанное личное пространство; фото и видео по-прежнему прикрепляются в строке ввода чата.
- **Линейка сокращена с 13 до 5 локальных моделей.** Удалены слабая 0,5B-модель, дубли (Play-модель с теми же весами Pulse, видео-двойник Lumen) и слишком тяжёлые для телефонов и ПК-обучения модели. Остались Spark 2.1 (4 ГБ ОЗУ), Pulse 2.1 (6–8 ГБ), Glint 1.0 (2 ГБ), Lumen 1.1 (6 ГБ) и WinFoto Mini 1.0 (3 ГБ). При обновлении с 2.0.0 каталог сбрасывается к встроенному (`catalogLineupVersion = 2`), а «осиротевшие» файлы удаляются (`DownloadManager.pruneNotInCatalog`). На Hugging Face остались только 5 активных репозиториев, старые удалены.
- **Play без отдельной модели.** Play использует уже скачанные локальные модели чата (Spark или Pulse) через `PlayAdvisor`: без второй загрузки и дублей весов. Экран Play переделан: верхняя панель, карточка сцены, вкладки чатов с подчёркиванием, спокойное пустое состояние со знаком WinAi; на входе — аккуратная «Настройка Play» с двумя PIN.
- **UI без пилюль и новая иконка.** Кнопки, иконки и чипы переведены на скруглённые прямоугольники 10–12 dp; категории моделей на экране «Модели» — 4 плитки **Чат / Онлайн / Фото / Рисунок**; карточки моделей стали чище, а подпись «подходит телефону» показывается только когда памяти действительно хватает. Знак WinAi (`WinAiMark`) — компактная контурная W: кремовый внешний штрих и терракотовый внутренний. Иконка приложения — фон #D97757 «как у Claude», уменьшенная контурная W (`ic_launcher_foreground.xml`, `preview/icon-512.png`), та же форма в анимации ожидания.
- **Автообновление в один тап.** Проверка релизов GitHub идёт при каждом запуске (без троттлинга) и при возврате в приложение (не чаще раза в 5 минут); неудачная проверка без сети не блокирует следующую. В чате появляется постоянный баннер «Доступно обновление X» с кнопкой **Обновить**: одно нажатие скачивает APK с прогрессом, проверяет SHA-256 и само открывает системный установщик. Блокирующий диалог убран, баннер можно скрыть; в настройках — та же кнопка «Обновить».
- **Оптимизация.** Авто-подбор токенов (`TokenBudget`) работает и в Play; стриминг UI обновляется не чаще ~16 раз в секунду; каталог и набор моделей меньше, release APK 2.1.0 — 31 585 382 Б (на 2,3 КБ меньше 2.0.0 при новых функциях). Все **121** JVM-тест проходят, включая новые тесты keyless-протокола, `WebSearch` и `PlayAdvisor`.

## Скриншоты

Сняты в `preview/latest/` и скопированы в `preview/showcase/` на эмуляторе Android 15 (headless) с подписанным release APK **WinAi 2.1.0** и локальной WinLLM Spark 2.1; после съёмки эмулятор остановлен.

| | | |
|---|---|---|
| ![Первый запуск](preview/showcase/01-first-run.png)<br>Первый запуск: подбор модели по памяти | ![Чат](preview/showcase/02-chat-empty.png)<br>Чат, таб-бар режимов и сценарии | ![Формулы и схемы](preview/showcase/03-demo-math.png)<br>Формулы, теорема Пифагора, схемы |
| ![Модели](preview/showcase/04-models.png)<br>«Модели»: 4 плитки категорий и выбор | ![Онлайн](preview/showcase/05-models-online.png)<br>Онлайн WinLLM Orbit без ключей | ![Настройки](preview/showcase/06-settings.png)<br>Настройки: онлайн без ключей |
| ![Обновления](preview/showcase/07-settings-updates.png)<br>«Обновления»: приложение и модели ИИ | ![Кроссворд](preview/showcase/08-demo-crossword.png)<br>Кроссворд: сетка, подсказки и ответы | ![Картинки](preview/showcase/09-images.png)<br>«Картинки»: студия WinFoto и стили |
| ![Play: настройка](preview/showcase/10-play-setup.png)<br>Play: настройка двух PIN | ![Play: комната](preview/showcase/11-play-room.png)<br>Play: личное пространство | ![Разговор](preview/showcase/12-voice.png)<br>«Разговор»: голосовой режим |

Иконка приложения: [preview/icon-512.png](preview/icon-512.png).

## Возможности приложения

- Светлая и тёмная тема (системная/ручная), интерфейс на Jetpack Compose; чат, каталог моделей, настройки; стриминг токенов, остановка генерации, анимированный контурный знак WinAi во время ожидания.
- **Режимы:** таб-бар «Чат / Картинки / Разговор / Play» в шапке главного экрана.
- **Чат:** пустой экран с 4 сценариями, пресеты «Кратко / По шагам / Обычный чат», история с поиском и группами по датам, переименование/удаление, копирование ответа; фото и подписи WinVLM сохраняются в сообщениях.
- **Онлайн-режим:** WinLLM Orbit без регистрации и ключей — рассуждение, веб-поиск и чтение страниц, блок «Источники»; скорость «Быстро / Вдумчиво»; автопереключение Pollinations → FLM → ApiAiFree. Работает только с интернетом.
- **Голосовой режим «Разговор»:** распознавание речи Android, отправка, озвучка TTS и цикл «слушаю → думаю → говорю»; прерывание, ошибки, ссылки на настройки речи; системные сервисы можно докачать в Android.
- **Модели:** 5 локальных + онлайн; плитки Чат / Онлайн / Фото / Рисунок; понятные уровни, размер и ОЗУ, предупреждение о нехватке памяти, одно основное действие; загрузка с HF, докачка `.part`, проверка SHA-256, foreground-сервис, удаление.
- **Текст и формулы:** рендерер Markdown + LaTeX (`$$...$$` — нативная вёрстка дробей/корней/степеней, `\boxed`, `\binom`; `$...$` — Unicode), таблицы, списки, цитаты, код; системный промпт требует LaTeX и точных определений.
- **Кроссворды и схемы:** интерактивные кроссворды и векторные чертежи из блоков `crossword`/`diagram`, с безопасным запасным отображением во время стриминга.
- **Фото и видео:** WinVLM-слои Glint 1.0 / Lumen 1.1 описывают снимок и передают текст основной LLM; видео разбирается выбранным слоем по коллажу из 4 кадров.
- **WinFoto Mini:** генерация изображений в чате и в режиме «Картинки», 7 стилей (Авто/Фото/Рисунок/Аниме/Кино/Минимализм/Карандаш), прогресс, отмена, сохранение в Галерею.
- **Play:** отдельный экран входа по PIN, два PIN (основной и пустое пространство), сцена, отдельная история, работа на скачанных Spark/Pulse без отдельной модели; смена PIN и управление чатами.
- **Память и оптимизация:** `mmap` включён, `mlock` выключен; оценка весов + KV-кэша + `mmproj`; ступенчатое снижение контекста, авто-потоки CPU, один активный контекст llama.cpp, реакция на нехватку памяти и `onTrimMemory`; авто-бюджет токенов (чат и Play) и троттлинг обновления UI при стриминге.
- **Автообновление:** баннер в чате и кнопка в настройках, загрузка с прогрессом и SHA-256, один тап до установщика Android.
- **Настройки:** авто-подбор токенов, контекст, «Тонкая настройка» (температура, top-p, потоки CPU, GPU-ускорение), тема, онлайн-поиск и скорость, сведения об устройстве, обновления, лицензии.

## Структура репозитория

| Путь | Содержание |
|---|---|
| `models.json` | Каталог из 5 локальных моделей: размеры, SHA-256, URL, `role` (`llm`/`vision`/`image`), `vision`/`mmproj`, ОЗУ, контекст, лицензии, `creator: "VixoStudio"`; онлайн-модель встроена в код (`OnlineModels`) и в каталог не входит |
| `app/src/main/java/com/winai/app/` | Kotlin-исходники: UI (`ui/`, `ui/models/`, `ui/settings/`, `ui/voice/`, `ui/markdown/`, `ui/play/`), ViewModel, загрузка, инференс (`inference/`: `TokenBudget`, `PromptBuilder`), keyless-онлайн (`data/OnlineClient.kt`, `OnlineProtocol.kt`, `WebSearch.kt`), генерация изображений (`imagegen/`), обновления (`update/`), данные и настройки (`data/`) |
| `app/src/main/cpp/` | JNI-мосты `llama_jni.cpp` и `image_jni.cpp`, CMake, вендоренные llama.cpp v1.2.0 + libmtmd и `sdcpp/` (stable-diffusion.cpp + ggml) |
| `app/src/main/assets/models.json` | Копия каталога внутри APK (совпадает с корневым) |
| `app/src/main/res/font/` | Source Serif 4, Manrope, JetBrains Mono (SIL OFL 1.1) |
| `app/src/main/res/drawable/ic_launcher_foreground.xml` | Векторная иконка WinAi: уменьшенная контурная W на терракотовом фоне #D97757 |
| `app/src/test/` | JVM-тесты: каталог, роли и категории, `VisionAdvisor`, `Play`, `ImageRequestDetector`, `UiTextGuardTest`, `ChatHistory`, `ThemeMode`, промпты, Markdown/LaTeX, обновления (`SemVer`, `ModelUpdatePlanner`, `AppUpdateChecker`), `FeatureV2Test` (кроссворды, схемы, keyless-онлайн, `WebSearch`, `TokenBudget`, `SpeechText`, LaTeX, стили рисования) |
| `preview/` | Предпросмотр UI, эмулятор, галерея и эталонные скриншоты (`preview/showcase/`), `preview/icon-512.png` |
| `research/` | Исследование баз, VLM-пар, датасет и прогоны WinVLM Lumen, референс UI Claude |
| `dataset/` | План, источники, фильтры и сборщик данных для дообучения; локальные материалы набора 2.1 (не входят в поставку) |
| `training/` | Конфиги QLoRA, локальный тренер, финализация слотов, eval, merge, GGUF-конвейер, локальные скрипты подготовки набора 2.1 и финализации, публикация на HF |
| `scripts/` | Тулчейн, сборка APK, preview-эмулятор, проверка каталога (с HF опционально), GGUF-метаданных и позиционирования, публикация обновлений `publish_update.py` (GitHub Releases) |
| `dist/` | `WinAi-2.1.0-universal-release-signed.apk` (3 ABI, подписан ключом VixoStudio); архивы `WinAi-2.0.0`, `1.3.0`, `1.2.0`, `1.1.0`, `1.0.0`; папки `dist/gguf-v4/` (Spark/Pulse 2.1), `dist/gguf/`, `dist/gguf-v2/`, `dist/gguf-v3/` |

Локальные журналы `Errors.md` и `NewsObnovlenie.md` ведутся только на машине и не публикуются. Старая ПК-студия WinFoto (SDXL, сервер на ПК) вынесена за пределы репозитория в `D:\runtime\winai-toolchain\winfoto-legacy\` и в поставку не входит.

## Быстрый старт и сборка APK

Требования: JDK 17, Android SDK 35, build-tools 35.0.0, NDK 27.2.12479018, CMake 3.22.1, Gradle 8.10.2.

```powershell
powershell -ExecutionPolicy Bypass -File scripts\setup_android_toolchain.ps1
powershell -ExecutionPolicy Bypass -File scripts\build_android.ps1 -Task assembleRelease
powershell -ExecutionPolicy Bypass -File scripts\build_android.ps1 -Task assembleDebug
```

По умолчанию собираются **3 ABI**: `arm64-v8a`, `armeabi-v7a` и `x86_64`; нативные библиотеки сжаты (`useLegacyPackaging=true`). В сборку входят `libwinai.so` (llama.cpp + libmtmd) и `libwinimage.so` (stable-diffusion.cpp). Флаги: `-Pwinai.includeArm32=false`, `-Pwinai.includeX86_64=false`, `-Pwinai.vulkan=true` (экспериментально), `-Pwinai.githubRepo=VixoStudio/WinAi`, `-Pwinai.catalogUrl=…`, `-Pwinai.catalogMirror=…`. Release подписывается ключом из `keystore.properties` (корень проекта или `D:/runtime/winai-toolchain/keys/keystore.properties`); без него APK остаётся неподписанным.

Финальный подписанный release WinAi **2.1.0** (3 ABI, versionCode 20100): **31 585 382 Б** (≈30,1 МБ), SHA-256 `73ea981fbc1c06b40956ac092c491c2bf3868e1896e0631a6f0ccfd22f54e3f8`, файл `dist/WinAi-2.1.0-universal-release-signed.apk`. Подпись проверена `apksigner verify --print-certs`: APK Signature Scheme v2, signer `CN=VixoStudio, OU=WinAi, O=VixoStudio, L=WinAi, C=RU`, SHA-256 сертификата `1cb5c259b226f4379f9d7f26ac00408c5aa1038a37508eab2855fe809d80356e`. В APK входят `libwinai.so` и `libwinimage.so` для arm64-v8a / armeabi-v7a / x86_64 и `assets/models.json` на 5 локальных моделей (побайтово совпадает с корневым каталогом). Предыдущие `WinAi-2.0.0`, `1.3.0`, `1.2.0`, `1.1.0` и `1.0.0` оставлены в `dist/` как архив.

## Автообновление, каталог моделей и подпись

**Проверка и баннер.** При запуске приложение сразу проверяет GitHub Releases (`autoCheckUpdates(force = true)`), а при возврате в приложение — в `MainActivity.onResume()` → `onAppForeground()` не чаще раза в 5 минут (`UpdateConfig.AUTO_CHECK_INTERVAL_MS`). Неудачная проверка (нет сети) не записывает время последней проверки, поэтому следующий возврат в приложение попробует снова. Когда доступна версия новее текущей, в чате показывается постоянный баннер «Доступно обновление X» с кнопкой **Обновить** и крестиком «Скрыть»; тот же апдейт доступен в «Настройки → Обновления». Одно нажатие запускает `AppUpdateDownloader.download` (прогресс в процентах, проверка размера и SHA-256 из релиза), после успеха автоматически вызывается `installAppUpdate()` и открывается системный установщик Android. Если Android ещё не разрешил установку из этого источника, открывается соответствующий экран настроек, а баннер подсказывает нажать «Установить» ещё раз. Блокирующий диалог обновления удалён.

**Источники.** `UpdateConfig` берёт значения из BuildConfig (`winai.githubRepo` = `VixoStudio/WinAi`, `winai.catalogUrl` = `https://github.com/VixoStudio/WinAi/releases/latest/download/models.json`, `winai.catalogMirror` = raw-файл в `main`). Используются только GitHub Releases. APK-ассеты со словом `unsigned` игнорируются, предпочитается `universal-signed`. Установка — через `FileProvider` (`${applicationId}.fileprovider`, `res/xml/file_paths.xml`); Android требует подтверждения установки, а при смене ключа подписи откажет в обновлении поверх.

**Публикация релиза.** `python scripts/publish_update.py --apk dist/WinAi-2.1.0-universal-release-signed.apk --version 2.1.0 --notes "…" --yes` (по умолчанию dry-run). Скрипт сам находит вход в GitHub: переменная `GITHUB_TOKEN`, `gh auth token` или сохранённые учётные данные Git Credential Manager (`git credential fill`); токен не печатается. Он создаёт релиз `v2.1.0` и загружает подписанный APK и `models.json`. Oпубликованный релиз: [VixoStudio/WinAi v2.1.0](https://github.com/VixoStudio/WinAi/releases/tag/v2.1.0); предыдущие — [v2.0.0](https://github.com/VixoStudio/WinAi/releases/tag/v2.0.0), [v1.3.0](https://github.com/VixoStudio/WinAi/releases/tag/v1.3.0), [v1.2.0](https://github.com/VixoStudio/WinAi/releases/tag/v1.2.0) и [v1.1.0](https://github.com/VixoStudio/WinAi/releases/tag/v1.1.0).

**Политика поколений моделей.** `ModelUpdatePlanner` (чистый Kotlin, покрыт тестами): линейка определяется по id без суффикса версии (`winllm-spark-2.0` → `winllm-spark`); принимается только следующий минор (`2.0 → 2.1`, `2.1 → 2.2`); если удалённый каталог содержит только `2.2` при текущей `2.0`, выводится «Пропущено … сначала нужна 2.1»; мажорный скачок (`3.0`) не ставится автоматически; новые линейки — только `1.0`. После «Обновить каталог» принятые модели заменяются на месте и сохраняются в `filesDir/models_remote.json`. В 2.1.0 добавлен `catalogLineupVersion = 2`: при первом запуске обновлённого приложения старый объединённый каталог сбрасывается, а файлы удалённых моделей вычищаются.

**Ключ подписи.** `D:\runtime\winai-toolchain\keys\winai-release.jks` (PKCS12, alias `winai`, RSA 4096, действует до 2054-05-17) и `keystore.properties` лежат вне репозитория; `app/build.gradle.kts` ищет `keystore.properties` в корне проекта или в `D:/runtime/winai-toolchain/keys/`. Сертификат: `CN=VixoStudio, OU=WinAi, O=VixoStudio, L=WinAi, C=RU`, SHA-256 `1cb5c259b226f4379f9d7f26ac00408c5aa1038a37508eab2855fe809d80356e`. Храните копию ключа: обновления поверх установленного приложения возможны только с той же подписью.

## Инструмент предпросмотра UI (`preview/`)

Поднимает эмулятор Android 15 (x86_64, WHPX) в `D:\runtime\winai-toolchain\avd`, ставит APK, проходит по экранам и собирает галерею `preview/latest/index.html`.

```powershell
powershell -ExecutionPolicy Bypass -File scripts\setup_preview_emulator.ps1   # разово
preview\watch-inbox.bat                                                        # watcher: положить .apk в preview\inbox
preview\preview-apk.bat dist\WinAi-2.1.0-universal-release-signed.apk          # разово
```

Для WinAi скрипт снимает чат, «Модели», «Настройки» (через `--es winai_screen models|settings`). Скрытые экраны `--es winai_screen demo_math` и `demo_crossword` открывают проверку формул/схем и кроссворда. Подробности — `preview/README.md`.

## Модели и категории

Каталог `models.json` (и его копия в `assets`) — 5 локальных моделей; онлайн-модель WinLLM Orbit встроена в приложение. Автор линеек — VixoStudio.

| Категория | Модель | База | Квант | Размер | ОЗУ | Контекст | Лицензия | HF |
|---|---|---|---|---:|---|---|---|---|
| Текст | **WinLLM Spark 2.1** | `huihui-ai/Huihui-Qwen3-1.7B-abliterated-v2` | Q4_K_M | 1 107 410 720 Б | 4 ГБ ОЗУ | 2048–4096 | Apache-2.0 | `VixoStudio/WinLLM-Spark-2.1-GGUF` |
| Текст | **WinLLM Pulse 2.1** | `huihui-ai/Qwen2.5-3B-Instruct-abliterated-SFT` | Q4_K_M | 1 929 911 008 Б | 6–8 ГБ ОЗУ | 4096–4096 | Apache-2.0 | `VixoStudio/WinLLM-Pulse-2.1-GGUF` |
| Фото и видео | **WinVLM Glint 1.0** | `HuggingFaceTB/SmolVLM-500M-Instruct` | Q4_K_M + mmproj Q8_0 | 303 252 160 Б + 108 783 360 Б | 2 ГБ ОЗУ | 2048–4096 | Apache-2.0 | `VixoStudio/WinVLM-Glint-1.0-GGUF` |
| Фото и видео | **WinVLM Lumen 1.1** | `HuggingFaceTB/SmolVLM2-2.2B-Instruct`, LoRA VixoStudio | Q4_K_M + mmproj Q8_0 | 1 112 603 616 Б + 592 523 200 Б | 6 ГБ ОЗУ | 2048–4096 | Apache-2.0 | `VixoStudio/WinVLM-Lumen-1.1-GGUF` |
| Рисунок | **WinFoto Mini 1.0** | `Lykon/dreamshaper-8-lcm` | Q4_0 | 1 625 373 856 Б | 3 ГБ ОЗУ | 512–512 | CreativeML OpenRAIL-M | `VixoStudio/WinFoto-Mini-1.0` |
| Онлайн | **WinLLM Orbit** | открытые облачные сервисы (Pollinations classic → FLM → ApiAiFree) | без загрузки | — | интернет | до 4096 | условия сервисов | — |

- Поля записи: `id`, `name`, `version`, `params`, `family`, `quant`, `fileName`, `sizeBytes`, `sha256`, `url`, `mirrors`, `minTotalRamMb`, `ramLabel`, `contextDefault`, `contextMax`, `mmapRequired`, `promptFormat`, `baseModel`, `license`, `status`, `releaseNotes`, `creator`, `role`; у VLM-слоёв — объект `vision` (`mmprojFile`, `mmprojUrl`, `mmprojSha256`, `mmprojSizeBytes`, `dtype`).
- Роли: `llm` (основной чат и Play), `vision` (слой зрения для фото и видео), `image` (WinFoto Mini); онлайн-модель — виртуальная роль `online` (`data/OnlineModels.kt`), в автоподборе по ОЗУ не участвует и скачать её нельзя.
- В 2.1.0 из линейки выведены слабые, дублирующие и слишком тяжёлые модели; их файлы, репозитории HF и упоминания в каталоге/приложении удалены.

### WinLLM 2.1: дообучение на задачах с пошаговыми решениями

Локальный набор 2.1: **3300 примеров** (2400 задач с пошаговыми решениями + 900 примеров живого диалога), **96 проверочных**; формат `messages`, системный промпт WinAi с требованием LaTeX. Источники и лицензии — в локальных материалах `dataset/` (в APK и GitHub не входят). Обучение — QLoRA 4-bit NF4 на тренере `training/train_winllm_local.py`, финализация — `finalize_slot_v4.py` (`outputs-v4/<slot>/`, GGUF в `dist/gguf-v4/`).

| Слот | Статус | Шаги / эпохи | seq / batch × accum | LoRA | train_loss | eval_loss | Время | Пик VRAM | GGUF |
|---|---|---|---:|---|---:|---:|---:|---:|---|
| Spark 2.1 | done | 180 / 0,873 | 512 / 2 × 8 | r16 α32 | 0,9175 | 0,7211 | 21,0 мин | 4,57 ГиБ | WinLLM-Spark-2.1-Q4_K_M.gguf, 1 107 410 720 Б, sha `ff12dc0f…` |
| Pulse 2.1 | done | 140 / 0,339 | 512 / 1 × 8 | r32 α64 | 0,8690 | 0,6853 | 19,1 мин | 4,65 ГиБ | WinLLM-Pulse-2.1-Q4_K_M.gguf, 1 929 911 008 Б, sha `a8295c5f…` |

**Качество 2.1 (честно).**
- **Spark 2.1** — лучший баланс: на 11 проверочных задачах **все 11 ответов верны** (линейное уравнение `x = 5`, дроби `5/6`, проценты `680`, теорема Пифагора `10 см`, площадь/периметр `60/34`, вероятность `5/8`, текстовая задача `21`, третий угол `70°`, квадратное уравнение `x = 2` или `3`, упрощение `−2a + 6`, объяснение дождя); ответы краткие и чистые. `eval_loss` 0,7211.
- **Pulse 2.1** — `eval_loss` 0,6853; верно решает уравнения, дроби, проценты, площадь/периметр, вероятность, углы и упрощение выражений. В задаче на теорему Пифагора **без системного промпта** ошиблась, а формулировки местами шероховаты. С системным промптом WinAi (явно задаёт `c² = a² + b²` и `c = √(a² + b²)`) ответ проверен на Q4_K_M: гипотенуза `10 см`, шаги верные. Рекомендуется режим «По шагам» и системный промпт приложения.
- Eval-сэмплы: `outputs-v4/spark/eval_samples.txt`, `outputs-v4/pulse/eval_samples.txt`; карточки HF — в `training/`-артефактах. История: WinLLM 2.0 (5474 примера) и прежние слоты остались локальными артефактами `outputs-v2/`, в линейке 2.1.0 их нет.

## Онлайн-модель WinLLM Orbit (без регистрации и ключей)

- **Что это.** Облачная модель без загрузки на телефон, аккаунта и API-ключей. Каталог провайдеров — `OnlineProtocol.PROVIDERS`: **Pollinations classic** (`https://text.pollinations.ai/openai`, модель `openai`), **FLM** (`https://flm.stonech.at/v1/chat/completions`, модель `auto`) и **ApiAiFree** (`https://api.apiaifree.com/v1/chat/completions`, модель `free-ai`). Все три — OpenAI-совместимые, стримящие SSE; поля `Authorization` и ключи не отправляются и не хранятся. Если провайдер вернул ошибку/таймаут, `OnlineClient` переходит к следующему; отмена запроса разрывает соединение.
- **Возможности.** Стриминг `content`, учёт `reasoning`/`reasoning_content`, скорость «Быстро / Вдумчиво» (`low` / `high` в системном промпте и лимите токенов), атрибуция источников. Фото и видео онлайн-модель **не принимает** — прикрепить снимок можно с локальной Spark/Pulse и слоем WinVLM (Glint/Lumen).
- **Веб-поиск.** `WebSearch.needsSearch` определяет запросы, которым нужен свежий контекст; `WebSearch.search` спрашивает FreeSerp (`https://freeserp.ai/api.php?index=web&q=…`) и при сбое разбирает DuckDuckGo Lite; `fetchPageText` выкачивает и очищает текст топ-2 страниц. Выдержки и заголовки попадают в системное сообщение, а ссылки — в блок «Источники» ответа (`OnlineProtocol.formatSources`).
- **Настройки.** «Настройки → Онлайн-модель»: переключатель «Искать в интернете и открывать сайты» и сегменты скорости «Быстро / Вдумчиво». Полей ключа, регистрации и аккаунта нет.
- **Проверка.** Модульные тесты собирают тело запроса для каждого провайдера (без ключей), разбирают SSE `content`/`reasoning_content`/`reasoning`/`sources`, проверяют ошибки 429/5xx, `OnlineEffort`, парсеры FreeSerp и DuckDuckGo Lite, очистку HTML. Живой зонд 30.12.2026: все три провайдера ответили HTTP 200 и стримили текст.

## Голосовой режим «Разговор»

- Вкладка «Разговор» (или кнопка микрофона в композере) открывает полноэкранный режим: `SpeechRecognizer` (ru-RU, частичные результаты) → `WinAiViewModel.sendMessageText` → стриминг ответа → `TextToSpeech` (русский голос, при отсутствии — предупреждение и ссылка на настройки речи) → автоматическое прослушивание снова. Кнопки «Я закончил(а)», «Прервать и сказать», «Говорить», статусы «Слушаю / Думаю / Говорю», подсказки при ошибках и ссылки на настройки голосового ввода/синтеза речи.
- Разрешение `RECORD_AUDIO` запрашивается при входе; в manifest добавлены `<queries>` для `RecognitionService` и `TTS_SERVICE`. Озвучка и распознавание — системные сервисы Android (на Android 12+ с офлайн-пакетом могут работать без сети); отдельная модель в APK не нужна.
- `SpeechText` очищает Markdown/LaTeX/ссылки/блок «Источники» перед озвучкой (покрыто тестами). В headless-эмуляторе нет микрофона и русского TTS: проверены сборка, логика и экран режима, полный голосовой цикл — на устройстве.

## WinVLM: слои для фото и видео

| Слой | Назначение | База | Файлы | ОЗУ | Лицензия | HF |
|---|---|---|---|---|---|---|
| **WinVLM Glint 1.0** | Фото (слабые телефоны) | `HuggingFaceTB/SmolVLM-500M-Instruct` (0,51B) | Q4_K_M 303 252 160 Б + mmproj Q8_0 108 783 360 Б | 2 ГБ | Apache-2.0 | `VixoStudio/WinVLM-Glint-1.0-GGUF` |
| **WinVLM Lumen 1.1** | Фото и видео (средние/сильные) | `HuggingFaceTB/SmolVLM2-2.2B-Instruct`, LoRA VixoStudio (2,25B) | Q4_K_M 1 112 603 616 Б + mmproj Q8_0 592 523 200 Б | 6 ГБ | Apache-2.0 | `VixoStudio/WinVLM-Lumen-1.1-GGUF` |

- **Lumen 1.1** — QLoRA 4-bit 240 шагов на 68 изображениях / 237 примерах (15,1 мин, пик VRAM 3,60 ГБ, loss 0,0088); лучше идентичность WinVLM Lumen и OCR чеков (итог 839.50, НДС 139.92, цены 58.00 / 94.50 / 288.00, «ПИВО 24»), но свободные описания сцен и мелкий текст слабые. **Glint** — простые сцены 10–25 с, на русских текстовых промптах может повторяться.
- **Фото-цепочка в чате.** `preparePhotoLayer` → `VisionAdvisor.pick` → `ensureVisionLayerLoadedLocked` → VLM-слой описывает снимок и переписывает текст → `withVisionCaption` + `languageHint` → основная LLM отвечает; пользователь видит блок «WinVLM увидел · может ошибаться». Основная LLM выгружается перед VLM-слоем и перезагружается после.
- **Видео.** Выбранный слой (Lumen или Glint) получает коллаж 2×2 из 4 кадров (10/37/63/90%) и анализируется тем же VLM-путём — отдельная видеомодель больше не нужна. Lumen 1.1 на ПК распознал 4 кадра с надписями по порядку, движение мяча определил, плотный текст слабо.

## WinFoto Mini — генерация изображений

Генерация полностью локальная: ПК-сервер не нужен, интернет после скачивания модели не требуется. Движок **stable-diffusion.cpp** (`5498cc0d`, ggml `2d3876d5`) собран отдельной библиотекой `libwinimage.so` (JNI `ImageBridge`, экспорт скрыт `winimage.map`); в движок добавлен патч отмены между шагами.

| Параметр | Значение |
|---|---|
| Модель | **WinFoto Mini 1.0** — DreamShaper 8 LCM (SD 1.5 + LCM LoRA), UNet ~0,86 млрд, CLIP ViT-L, VAE |
| Файл | `WinFoto-Mini-1.0-Q4_0.gguf`, 1 625 373 856 Б (≈1,51 ГиБ), SHA-256 `a59b0154…78866` |
| HF | [VixoStudio/WinFoto-Mini-1.0](https://huggingface.co/VixoStudio/WinFoto-Mini-1.0) (GGUF, README, LICENSE, manifest) |
| Лицензия | CreativeML OpenRAIL-M |
| Настройки | 512×512 (на слабом устройстве 384×384), 4 шага (2–6), CFG 1.5, сэмплер LCM, негатив `blurry, low quality, watermark`; промпт на английском |
| Стили | Авто, Фото, Рисунок, Аниме, Кино, Минимализм, Карандаш (`ImageStyle`; суффикс и негатив добавляются к промпту) |
| Память | на CPU пик ~1,7–2,0 ГБ (веса 1,55 ГБ + буферы), на устройстве закладывать ~2,0–2,5 ГБ |
| Резерв | WinFoto Nano 1.0 (Tiny-SD, Q4_K, 739 МБ, 20 шагов, CFG 7.0, Euler a) — только локально, на HF не выгружалась |

**Как это работает.** `ImageRequestDetector` распознаёт «сгенерируй фото…», «нарисуй…», «создай картинку…», «generate an image…» и извлекает сцену, не срабатывая на технические схемы/чертежи (слова `треугольник`, `окружность`, `круг`, `схема`, `чертёж`, `график` исключены — они уходят в `diagram`). Режим **«Картинки»** открывает студию WinFoto: подсказки-идеи и строка стилей всегда под рукой, отправка идёт через `WinAiViewModel.sendImageMessage` (LLM составляет английский промпт, WinFoto Mini рисует PNG с прогрессом и сохраняет в `filesDir/chat_images/gen-<id>.png`). В чате стили появляются автоматически, когда черновик — запрос картинки. В сообщении есть кнопка «Сохранить» в Галерею.

**Проверено на хосте:** CPU 512×512/4 шага — 116,2 с, пик RAM 1928 МБ; 384×384 — 66,2 с; GPU Vulkan RTX 5060 — 89,5 с; сборка `libwinimage.so` для всех ABI, R8 сохраняет `ImageBridge`. **Не проверено:** рендер на реальном Android; Vulkan-бэкенд `libwinimage.so` под Android не собран, OpenCL в NDK отсутствует — работает CPU.

## Play и личное пространство

- **Вход.** 4-значный PIN; при первом входе на экране «Настройка Play» задаются два PIN (`PlayPins` — соль + SHA-256). Основной открывает реальные Play-чаты, второй — пустое пространство; смена PIN — по текущему PIN и двум новым.
- **Хранение.** `play_real.json` / `play_decoy.json` раздельно, в обычную историю не попадают; меню «Чаты Play» — выбрать, переименовать, удалить один/все с подтверждением. При уходе в фон пространство блокируется, а окно скрывается от скриншотов (`FLAG_SECURE`).
- **Сцена и модель.** «Кто она», «Кто я», «Сцена» → `PromptBuilder.playSystemPrompt`. Play работает на уже скачанных локальных моделях чата (Spark 2.1 или Pulse 2.1): `PlayAdvisor` выбирает лучшую подходящую по ОЗУ, `playEngine` переиспользует движок и выгружает основную LLM — дублирующих весов и отдельной Play-модели нет.
- **Интерфейс.** Верхняя панель с названием, карточка сцены, вкладки чатов с подчёркиванием (не пилюли), спокойное пустое состояние со знаком WinAi и композер в стиле основного чата.

## Данные для дообучения

- Локальный набор 2.1: 3300 примеров (2400 задач с пошаговыми решениями + 900 общего диалога), 96 проверочных; источники — в локальных материалах `dataset/`.
- Более ранний основной датасет `data/processed/` (v2): 5643 примера (5474 train / 169 val), ~3,14 млн токенов, формат `messages`; план и лицензии — `dataset/PLAN.md`.

## Дообучение WinLLM

Метод: QLoRA 4-bit NF4 double-quant (`transformers 5.27.1 + peft 0.22.0 + bitsandbytes 0.51.0`, `torch 2.11.0+cu128`, нативный Windows-тренер `training/train_winllm_local.py`), assistant-only лосс, `paged_adamw_8bit`, cosine LR, gradient checkpointing; merge в 16-bit HF, конвертация GGUF, квантизация llama.cpp; eval через `llama-cli`/`llama-completion`.

Актуальные слоты — Spark 2.1 и Pulse 2.1 (таблица выше). Прежние артефакты (`outputs-v2/`, `outputs-v3/`) остаются локальной историей и в линейку 2.1.0 не входят. Eval-сэмплы и статусы — `outputs-v4/<slot>/STATUS.json`, `eval_samples.txt`.

## Публикация на Hugging Face

После очистки 2.1.0 на Hugging Face остались только **5 активных репозиториев** (остальные 19 архивных и выведенных из линейки удалены через API; `GET /api/models?author=VixoStudio` возвращает 5). Токен для загрузки и очистки создавался через веб-интерфейс, хранился только в локальном временном файле вне репозитория, не печатался и удалён после работ; все токены VixoStudio отозваны. В файлах и документации секретов нет.

**WinLLM (модели, GGUF):**
- [VixoStudio/WinLLM-Spark-2.1-GGUF](https://huggingface.co/VixoStudio/WinLLM-Spark-2.1-GGUF) — `WinLLM-Spark-2.1-Q4_K_M.gguf`, 1 107 410 720 Б, LFS `ff12dc0fd8e3…`, README + eval_samples.
- [VixoStudio/WinLLM-Pulse-2.1-GGUF](https://huggingface.co/VixoStudio/WinLLM-Pulse-2.1-GGUF) — `WinLLM-Pulse-2.1-Q4_K_M.gguf`, 1 929 911 008 Б, LFS `a8295c5f681e…`, README + eval_samples.

**WinVLM (слои зрения, GGUF):**
- [VixoStudio/WinVLM-Glint-1.0-GGUF](https://huggingface.co/VixoStudio/WinVLM-Glint-1.0-GGUF) — `WinVLM-Glint-1.0-Q4_K_M.gguf` (303 252 160 Б) + `WinVLM-Glint-1.0-mmproj-Q8_0.gguf` (108 783 360 Б).
- [VixoStudio/WinVLM-Lumen-1.1-GGUF](https://huggingface.co/VixoStudio/WinVLM-Lumen-1.1-GGUF) — `WinVLM-Lumen-1.1-Q4_K_M.gguf` (1 112 603 616 Б, LFS `91405630…`) + `WinVLM-Lumen-1.1-mmproj-Q8_0.gguf` (592 523 200 Б).

**WinFoto:**
- [VixoStudio/WinFoto-Mini-1.0](https://huggingface.co/VixoStudio/WinFoto-Mini-1.0) — `WinFoto-Mini-1.0-Q4_0.gguf`, 1 625 373 856 Б, LFS `a59b01541f14…`, CreativeML OpenRAIL-M.

## Проверено / не проверено

| Проверено | Результат |
|---|---|
| JVM-тесты приложения | **121 OK**, 0 ошибок (`FeatureV2Test`: keyless-протокол всех провайдеров, SSE `content`/`reasoning`/`sources`, `WebSearch` FreeSerp/DDG/очистка HTML, `TokenBudget`, кроссворды, `DiagramSpec`, LaTeX, стили рисования, `SpeechText`; `ModelRolesTest`, `PlayTest` с `PlayAdvisor` на текстовых моделях, обновления и др.) |
| `assembleDebug` и `assembleRelease` (R8 + shrinkResources) | OK, 3 ABI; release 2.1.0 **подписан** ключом VixoStudio, `apksigner verify --print-certs` — Verifies (v2), сертификат SHA-256 `1cb5c259…0356e`; в APK `libwinai.so` и `libwinimage.so` для arm64-v8a / armeabi-v7a / x86_64, `assets/models.json` побайтово совпадает с корневым каталогом (5 моделей, 9286 Б) |
| `validate_catalog.py --check-hf` | OK: 5 моделей, размеры, SHA-256 и URL подтверждены HF; `models.json` = `assets/models.json` |
| HF API | 5 публичных репозиториев VixoStudio (Spark 2.1, Pulse 2.1, Glint 1.0, Lumen 1.1, WinFoto Mini 1.0): файлы и размеры совпадают, LFS SHA-256 совпадают; 19 старых репозиториев удалены; токены отозваны, `.hf_token` удалён |
| Живой зонд keyless-онлайн | Pollinations classic, FLM, ApiAiFree — HTTP 200, SSE-стриминг; FreeSerp и DuckDuckGo Lite вернули результаты (30.12.2026) |
| GitHub Releases | Репозиторий [VixoStudio/WinAi](https://github.com/VixoStudio/WinAi) (public, ветка main): релиз [v2.1.0](https://github.com/VixoStudio/WinAi/releases/tag/v2.1.0) — `WinAi-2.1.0-universal-release-signed.apk` (31 585 382 Б, digest `sha256:73ea981f…`) и `models.json` (9286 Б, digest `sha256:8bed3549…`); в `main` — README, `models.json` и 12 скриншотов `preview/showcase/` + `preview/icon-512.png`; релиз `v2.0.0` и более ранние сохранены |
| training / dataset `unittest` | 33 OK / 13 OK |
| `check_positioning.py` / скан запрещённых слов | 0 нарушений / 0 (кроме списка-стража `UiTextGuardTest`) |
| Реальное обучение WinLLM 2.1 | Spark 2.1 (180 шагов, eval_loss 0,7211, 11/11), Pulse 2.1 (140 шагов, eval_loss 0,6853); QLoRA 4-bit, HF-загрузка подтверждена |
| WinFoto Mini на хосте | CPU 512×512 — 116,2 с, 1928 МБ; 384×384 — 66,2 с; GPU Vulkan — 89,5 с; стили проверены unit-тестом |
| Эмулятор Android 15 x86_64 (WinAi 2.1.0) | Установка подписанного APK, первый запуск с подбором, чат с Spark 2.1, режимы Чат/Картинки/Разговор/Play, студия «Картинки», голосовой экран, Play (настройка PIN + вход в комнату), «Модели» (4 плитки: Чат/Онлайн/Фото/Рисунок), «Настройки» (онлайн без ключей, обновления), демо-экраны формул/схем и кроссворда; сняты 12 PNG 1080×2400; эмулятор остановлен |

| Не проверено | Причина |
|---|---|
| Полный онлайн-ответ в эмуляторе | живой зонд провайдеров и `WebSearch` проверен отдельно; в эмуляторе снимались только каталог и настройки |
| Установка обновления поверх 2.0.0 в эмуляторе | проверены логика, баннер и загрузка; системный установщик требует ручного подтверждения и разрешения «неизвестные источники» |
| Голосовой цикл целиком | в headless-эмуляторе нет микрофона и русского TTS; проверены сборка, экран и `SpeechText` |
| Реальное ARM-устройство | нет физического устройства |
| Рендер WinFoto Mini и Vulkan на Android | проверены сборка всех ABI, JNI, R8 и хост; host C++ тулчейна для Vulkan-shaders нет |
| Полное обучение WinLLM 2.1 | ограничено VRAM/временем: 0,34–0,87 эпохи, честные ограничения выше |

## Ограничения и риски

- **WinLLM 2.1.** Обучение 2.1 — 140–180 шагов на 3300 примерах (0,34–0,87 эпохи): **Pulse 2.1** без системного промпта ошибается в теореме Пифагора и местами шероховат в формулировках (с системным промптом WinAi ответ верный); **Spark 2.1** — 11/11 проверочных задач, рекомендуется как основной слот. **Lumen 1.1** — лучше OCR чеков и идентичность, но свободные описания сцен и мелкий текст слабые; Glint — базовые веса для простых сцен.
- **Онлайн-модель.** Зависит от доступности открытых сервисов (Pollinations classic, FLM, ApiAiFree) и их лимитов: аккаунт и ключи не нужны, но качество и скорость ответов различаются, а при одновременной недоступности всех трёх приложение покажет понятную ошибку. Текст запроса и поисковые выдержки уходят на серверы этих сервисов. Фото и видео онлайн-модель не принимает.
- **Голос.** Качество и доступность распознавания/озвучки зависят от системных сервисов Android и установленного русского голоса TTS; в офлайн-режиме нужен скачанный языковой пакет. Это не локальная Whisper-модель.
- **WinFoto Mini.** На реальном Android рендер не проверялся; Vulkan/OpenCL не собраны, работает CPU; Nano (Tiny-SD) локальна и на HF не выгружена; при нехватке памяти генерация останавливается с понятной ошибкой. «Нарисуй треугольник/окружность/схему» рисует векторную схему, а не картинку WinFoto — для картинки используйте «нарисуй фото/картину/рисунок …».
- **Кроссворды и схемы.** Качество зависит от того, следует ли модель JSON-инструкции; при неполном JSON блок показывает «Собираю…» до закрытия fences, а при ошибке парсинга кроссворда используется запасной разбор «СЛОВО — подсказка». Схема поддерживает треугольник, окружности/пересечение и прямоугольник; произвольные геометрические построения не поддерживаются.
- **Play.** PIN ограничивает вход, но не шифрует `play_real.json`/`play_decoy.json`; сброса забытого PIN нет; после 5 неверных PIN пауза 15 с сбрасывается выходом с экрана. Модель чата выгружается на время работы Play и переиспользуется.
- **Автообновление.** Только GitHub Releases; ключ подписи и пароли — в `D:\runtime\winai-toolchain\keys`, без резервной копии обновления поверх установленного приложения невозможны. Android требует подтвердить установку и при первой смене источника — разрешить установку неизвестных приложений. Онлайн-модель приходит с APK, в `models.json` её нет.
- **Лицензии.** WinLLM/WinVLM — Apache-2.0; WinFoto Mini — CreativeML OpenRAIL-M; голос — системные сервисы Android; онлайн-сервисы — по условиям самих сервисов. Датасет 2.0: 17/19 источников, есть NC-лицензии (`camel-ai/*`, `allenai/sciq`) — для коммерческого использования заменить (`dataset/PLAN.md`).
- **Размеры баз** отличаются от целевых меток: Spark 1,7B, Pulse 3,1B, Glint 0,5B, Lumen 2,2B, WinFoto Mini — UNet ~0,86B.

## Лицензии и благодарности

- [llama.cpp / ggml / libmtmd](https://github.com/ggml-org/llama.cpp) — MIT; вендоренная копия v1.2.0 (`7b923e60af99239b876f33c192b736623ab573cf`).
- [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp) — MIT, ревизия `5498cc0d67b0f95b4ef6004890b18cdbe3678175`; ggml `2d3876d554551d35c06dccc5852be50d5fd2a275`.
- Шрифты [Source Serif 4](https://github.com/adobe-fonts/source-serif), [Manrope](https://github.com/sharanda/manrope), [JetBrains Mono](https://github.com/JetBrains/JetBrainsMono) — SIL Open Font License 1.1.
- Базовые модели WinLLM и WinVLM: Apache-2.0 (Qwen2.5/Qwen3, SmolVLM-500M, SmolVLM2-2.2B). WinFoto Mini: DreamShaper 8 LCM (SD 1.5 + LCM LoRA), лицензия CreativeML OpenRAIL-M.
- Онлайн-модель WinLLM Orbit использует публичные OpenAI-совместимые endpoints Pollinations classic, FLM и ApiAiFree; условия использования — на стороне сервисов.
- Датасеты — по лицензиям отдельных источников (MIT, Apache-2.0, CC-BY-4.0, CC-BY-SA-3.0, ODC-BY, CC-BY-NC-4.0, CC-BY-NC-3.0); перечень — в локальных материалах `dataset/`.
