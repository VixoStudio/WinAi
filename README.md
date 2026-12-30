# WinAi

WinAi — приложение на Android: локальный приватный ИИ-ассистент с чатом, историей диалогов, светлой и тёмной темой, пониманием фото через VLM-слой **WinVLM**, генерацией изображений прямо в чате моделью **WinFoto Mini** и облачной онлайн-моделью **WinLLM Orbit** (GLM-5.3-Flash от z.ai). Автор и создатель линеек **WinLLM**, **WinVLM**, **WinFoto** и приложения — **VixoStudio**. Стек: Kotlin + Jetpack Compose; вендоренные llama.cpp **v1.2.0** с **libmtmd** (чат и VLM) и stable-diffusion.cpp `5498cc0d` + ggml (отдельная библиотека `libwinimage.so`); package `com.winai.app`, версия **2.0.0** (versionCode 20000), `minSdk 26`, `compileSdk`/`targetSdk` 35.

Веса не входят в APK: после загрузки моделей интернет не требуется (кроме онлайн-режима), история чатов и файлы моделей хранятся на устройстве (`allowBackup=false`). В каталоге **13 локальных моделей**: **Текст** — WinLLM Ember 2.1, Spark 2.1, Pulse 2.1, Flare 2.0, Beam 2.0, Zenith 2.1; **Фото** — WinVLM Glint 1.0, Vela 1.0, Lumen 1.1; **Видео** — WinVLM Motion 1.0; **Аудио** — WinVLM Hear 1.0; **Рисунок** — WinFoto Mini 1.0; **Play** — WinLLM Muse 3B 1.0. Плюс встроенная онлайн-модель **WinLLM Orbit** (вкладка «Онлайн») — без загрузки, требует интернет и ключ z.ai.

## Что нового (30 декабря 2026, обновление 6 — WinAi 2.0.0)

- **Онлайн-модель WinLLM Orbit (GLM-5.3-Flash от z.ai).** Вкладка «Онлайн» в каталоге и pill в шапке чата: модель всегда думает перед ответом (`thinking: enabled`, `reasoning_effort: low/high`), умеет искать в интернете (`tools: web_search`, поиск `search-prime`), добавляет ссылки на источники и понимает фото (base64 `image_url`). Ключ z.ai вводится в «Настройки → Онлайн-модель» и хранится только в приватных настройках приложения; там же переключатели «Искать в интернете» и «Скорость ответа: Быстро / Вдумчиво». Клиент — `data/OnlineClient.kt` + `data/OnlineProtocol.kt`, SSE-стриминг, отмена запроса разрывом соединения, понятные ошибки 401/402/429. Без ключа приложение подсказывает, где его указать.
- **Новый выбор моделей и понятные названия.** Экран «Модели» переделан: вкладки **Чат / Онлайн / Фото / Видео / Аудио / Рисунок / Play**, у каждой модели — человеческое имя уровня («Лёгкая», «Средняя», «Умная», «Сильная», «Мощная», «Максимальная»; «Быстрый взгляд», «Средний взгляд», «Точное зрение»), краткое назначение, размер, требуемая ОЗУ и одно основное действие. Технические имена (`WinLLM Pulse 2.1`) остались тихим подзаголовком; убраны номера, `mmproj`-жаргон из заголовков и «стена» из 13 строк. Пустое состояние чата получило 4 понятных сценария: «Объяснить тему», «Решить задачу», «Кроссворд», «Нарисовать схему».
- **Режим «Разговор».** Кнопка микрофона в строке ввода открывает полноэкранный голосовой режим: распознавание речи (Android `SpeechRecognizer`, `ru-RU`, частичные результаты), отправка фразы выбранной модели, озвучка ответа (`TextToSpeech`, русский голос) и автоматическое продолжение диалога после ответа. Есть статусы «Слушаю / Думаю / Говорю», прерывание ответа, понятные ошибки и ссылки на настройки голосового ввода/синтеза речи. Разрешение `RECORD_AUDIO` запрашивается при первом входе. Используются системные речевые сервисы Android — отдельная тяжёлая модель в APK не требуется; `WinVLM Hear 1.0` остаётся «скоро».
- **Авто-подбор токенов и оптимизация.** `inference/TokenBudget.kt` выбирает лимит ответа по смыслу запроса: короткий ответ — 384, обычный — 768, объяснение/код/математика/схема — 1024–1280, кроссворд — 1792 (онлайн: 1536–4096 с учётом reasoning), и всегда ограничивает свободным местом контекста. В настройках есть переключатель «Авто-подбор токенов» (вкл. по умолчанию), ручной слайдер остался в «Тонкой настройке». Стриминг UI обновляется не чаще ~16 раз в секунду, чтобы длинные ответы не перерисовывали Markdown на каждый токен.
- **Точные формулы, теорема Пифагора и специальные символы.** Системный промпт явно фиксирует: квадрат гипотенузы равен сумме квадратов катетов `c² = a² + b²`, гипотенуза `c = √(a² + b²)` и не является катетом; запрещены формулировки вроде «квадрат площади катета». LaTeX-движок получил `\boxed{...}`, `\binom`, `\textcolor`; дроби, степени, корни, индексы и греческие буквы рендерятся нативно (`$$...$$`) и в Unicode (`$...$`). Для типовых задач это подкреплено дообучением WinLLM 2.1.
- **Кроссворды.** Запрос «Составь кроссворд…» получает скрытую инструкцию на JSON в блоке ```` ```crossword ````; `CrosswordBuilder` сам размещает слова пересечениями (несколько порядков, лучший результат), нумерует клетки и рисует интерактивную сетку: подсказки по горизонтали/вертикали, открытие ответа по слову/клетке, кнопка «Показать ответы». Есть запасной разбор списка «СЛОВО — подсказка».
- **Схемы и чертежи.** Запрос «Нарисуй треугольник/окружности…» получает инструкцию на JSON в блоке ```` ```diagram ````; приложение рисует векторную схему на Compose Canvas: треугольник в масштабе с вершинами A/B/C, сторонами a/b/c, длинами и отметкой прямого угла; две окружности с радиусами, расстоянием между центрами и точками пересечения C/D; прямоугольник. «Нарисуй треугольник» больше не уходит в WinFoto. Добавлен скрытый экран проверки `winai_screen=demo_math|demo_crossword`.
- **Режимы рисования WinFoto.** Когда черновик — запрос на картинку, над строкой ввода появляются стили: **Авто / Фото / Рисунок / Аниме / Кино / Минимализм / Карандаш**. Выбор сохраняется в настройках; стилевой английский суффикс и негатив добавляются к промпту планировщика и запросу WinFoto Mini.
- **WinLLM 2.1: дообучение на 3300 задачах с пошаговыми решениями.** **Pulse 2.1**, **Spark 2.1** и **Ember 2.1** обучены QLoRA 4-bit на общем наборе (2400 задач с пошаговыми решениями + 900 примеров живого диалога, 96 проверочных), опубликованы на HF (`VixoStudio/WinLLM-{Pulse,Spark,Ember}-2.1-GGUF`) и встроены в каталог вместо 2.0. Spark 2.1 на наборе из 11 задач отвечает верно на все 11 (включая теорему Пифагора, дроби, проценты, квадратное уравнение). Pulse 2.1 решает те же типы задач; без системного промпта в Пифагоре ошибается, с системным промптом WinAi отвечает верно (10 см), формулировки местами шероховаты — ограничение описано в карточке. Каталог обновляется по шагам `2.0 → 2.1`.
- **Новая иконка и анимация ожидания.** Векторная адаптивная иконка: тёплый терракотовый фон и плавная кремовая буква W (`ic_launcher_foreground.xml`, `preview/icon-512.png`). В приложении тот же знак `WinAiMark` заменяет точки ожидания: во время загрузки модели и генерации ответа по контуру W бежит светящийся сегмент (как спокойный аналог «искры» Claude). Обновлены палитра (Accent #B95432 в светлой теме), пустой чат, композер, настройки.

## Скриншоты

Сняты в `preview/latest/` и скопированы в `preview/showcase/` на эмуляторе Android 15 (headless) с подписанным release APK **WinAi 2.0.0**; после съёмки эмулятор остановлен.

| | | |
|---|---|---|
| ![Первый запуск](preview/showcase/01-first-run.png)<br>Первый запуск: подбор модели по памяти | ![Чат](preview/showcase/02-chat-empty.png)<br>Чат: подсказки, микрофон и композер | ![Формулы и схемы](preview/showcase/03-demo-math.png)<br>Формулы, теорема Пифагора, треугольник и окружности |
| ![Модели](preview/showcase/04-models.png)<br>«Модели»: вкладки и понятные уровни | ![Онлайн](preview/showcase/05-models-online.png)<br>Онлайн-модель WinLLM Orbit (z.ai) | ![Настройки](preview/showcase/06-settings.png)<br>Настройки: авто-токены и онлайн-модель |
| ![Обновления](preview/showcase/07-settings-updates.png)<br>«Обновления»: приложение и модели ИИ | ![Кроссворд](preview/showcase/08-demo-crossword.png)<br>Кроссворд: сетка, подсказки и ответы | ![Иконка](preview/icon-512.png)<br>Иконка WinAi (вектор) |

## Возможности приложения

- Светлая и тёмная тема (системная/ручная), интерфейс на Jetpack Compose; чат, каталог моделей, настройки; стриминг токенов, остановка генерации, анимированный знак WinAi во время ожидания.
- **Чат:** пустой экран с 4 сценариями, пресеты «Кратко / По шагам / Обычный чат», история с поиском и группами по датам, переименование/удаление, копирование ответа; фото и подписи WinVLM сохраняются в сообщениях.
- **Онлайн-режим:** WinLLM Orbit (GLM-5.3-Flash, z.ai) — thinking, веб-поиск, ссылки-источники, фото через `image_url`; выбор скорости «Быстро / Вдумчиво», ключ и переключатель поиска в настройках. Работает только с интернетом.
- **Голосовой режим «Разговор»:** распознавание речи Android, отправка, озвучка TTS и цикл «слушаю → думаю → говорю»; прерывание, ошибки, ссылки на настройки речи; системные сервисы можно докачать в Android.
- **Модели:** 13 локальных + онлайн; вкладки Чат / Онлайн / Фото / Видео / Аудио / Рисунок / Play; понятные уровни, размер и ОЗУ, предупреждение о нехватке памяти, одно основное действие; загрузка с HF и зеркал, докачка `.part`, проверка SHA-256, foreground-сервис, удаление.
- **Текст и формулы:** рендерер Markdown + LaTeX (`$$...$$` — нативная вёрстка дробей/корней/степеней, `\boxed`, `\binom`; `$...$` — Unicode), таблицы, списки, цитаты, код; системный промпт требует LaTeX и точных определений.
- **Кроссворды и схемы:** интерактивные кроссворды и векторные чертежи из блоков `crossword`/`diagram` (см. выше), с безопасным запасным отображением во время стриминга.
- **Фото/видео:** WinVLM-слои (Glint / Lumen 1.1 / Vela) описывают снимок и передают текст основной LLM; WinVLM Motion разбирает видео по 4 кадрам-коллажу.
- **WinFoto Mini:** генерация изображений в чате, 7 стилей (Авто/Фото/Рисунок/Аниме/Кино/Минимализм/Карандаш), прогресс, отмена, сохранение в Галерею.
- **Play:** отдельный экран входа по PIN, два PIN (реальное и пустое пространство), сценарий, отдельная история, отдельный движок и модель WinLLM Muse 3B 1.0; смена PIN и управление чатами.
- **Память и оптимизация:** `mmap` включён, `mlock` выключен; оценка весов + KV-кэша + `mmproj`; ступенчатое снижение контекста, авто-потоки CPU, один активный контекст llama.cpp, реакция на нехватку памяти и `onTrimMemory`; авто-бюджет токенов и троттлинг обновления UI при стриминге.
- **Настройки:** авто-подбор токенов, контекст, «Тонкая настройка» (температура, top-p, потоки CPU, GPU-ускорение), тема, онлайн-ключ/поиск/скорость, сведения об устройстве, обновления, лицензии.

## Структура репозитория

| Путь | Содержание |
|---|---|
| `models.json` | Каталог из 13 локальных моделей: размеры, SHA-256, URL, `role` (`llm`/`vision`/`video`/`audio`/`image`/`play`), `vision`/`mmproj`, ОЗУ, контекст, лицензии, `creator: "VixoStudio"`; онлайн-модель встроена в код (`OnlineModels`) и в каталог не входит |
| `app/src/main/java/com/winai/app/` | Kotlin-исходники: UI (`ui/`, `ui/models/`, `ui/settings/`, `ui/voice/`, `ui/markdown/`), ViewModel, загрузка, инференс (`inference/`: `TokenBudget`, `PromptBuilder`), онлайн-клиент (`data/OnlineClient.kt`, `OnlineProtocol.kt`), генерация изображений (`imagegen/`), обновления (`update/`), данные и настройки (`data/`) |
| `app/src/main/cpp/` | JNI-мосты `llama_jni.cpp` и `image_jni.cpp`, CMake, вендоренные llama.cpp v1.2.0 + libmtmd и `sdcpp/` (stable-diffusion.cpp + ggml) |
| `app/src/main/assets/models.json` | Копия каталога внутри APK (совпадает с корневым) |
| `app/src/main/res/font/` | Source Serif 4, Manrope, JetBrains Mono (SIL OFL 1.1) |
| `app/src/main/res/drawable/ic_launcher_foreground.xml` | Новая векторная иконка WinAi (W на терракотовом фоне) |
| `app/src/test/` | JVM-тесты: каталог, роли и категории, `VisionAdvisor`, `Play`, `ImageRequestDetector`, `UiTextGuardTest`, `ChatHistory`, `ThemeMode`, промпты, Markdown/LaTeX, обновления (`SemVer`, `ModelUpdatePlanner`, `AppUpdateChecker`), новые `FeatureV2Test` (кроссворды, схемы, онлайн-протокол, `TokenBudget`, `SpeechText`, LaTeX `\boxed`/`\binom`, стили рисования) |
| `preview/` | Эмулятор для предпросмотра UI, watcher inbox, галерея и эталонные скриншоты (`preview/showcase/`), `preview/icon-512.png` |
| `research/` | Исследование баз, VLM-пар, датасет и прогоны WinVLM Lumen, референс UI Claude |
| `dataset/` | План, источники, фильтры и сборщик данных для дообучения; локальные материалы набора 2.1 (не входят в поставку) |
| `training/` | Конфиги QLoRA, локальный тренер, финализация слотов, eval, merge, GGUF-конвейер, локальные скрипты подготовки набора 2.1 и финализации, публикация на HF |
| `scripts/` | Тулчейн, сборка APK, preview-эмулятор, проверка каталога (с HF-токеном опционально), GGUF-метаданных и позиционирования, публикация обновлений `publish_update.py` (GitHub Releases) |
| `dist/` | `WinAi-2.0.0-universal-release-signed.apk` (3 ABI, подписан ключом VixoStudio); `WinAi-1.3.0`, `1.2.0`, `1.1.0`, `1.0.0` — архивы; `dist/gguf/` (v1 + Vela/Glint), `dist/gguf-v2/` (WinLLM 2.0), `dist/gguf-v3/` (Flare/Beam/Zenith), `dist/gguf-v4/` (Pulse/Spark/Ember 2.1) |

Локальные журналы `Errors.md` и `NewsObnovlenie.md` ведутся только на машине и не публикуются. Старая ПК-студия WinFoto (SDXL, сервер на ПК) вынесена за пределы репозитория в `D:\runtime\winai-toolchain\winfoto-legacy\` и в поставку не входит.

## Быстрый старт и сборка APK

Требования: JDK 17, Android SDK 35, build-tools 35.0.0, NDK 27.2.12479018, CMake 3.22.1, Gradle 8.10.2.

```powershell
powershell -ExecutionPolicy Bypass -File scripts\setup_android_toolchain.ps1
powershell -ExecutionPolicy Bypass -File scripts\build_android.ps1 -Task assembleRelease
powershell -ExecutionPolicy Bypass -File scripts\build_android.ps1 -Task assembleDebug
```

По умолчанию собираются **3 ABI**: `arm64-v8a`, `armeabi-v7a` и `x86_64`; нативные библиотеки сжаты (`useLegacyPackaging=true`). В сборку входят `libwinai.so` (llama.cpp + libmtmd) и `libwinimage.so` (stable-diffusion.cpp). Флаги: `-Pwinai.includeArm32=false`, `-Pwinai.includeX86_64=false`, `-Pwinai.vulkan=true` (экспериментально), `-Pwinai.githubRepo=VixoStudio/WinAi`, `-Pwinai.catalogUrl=…`, `-Pwinai.catalogMirror=…`. Release подписывается ключом из `keystore.properties` (корень проекта или `D:/runtime/winai-toolchain/keys/keystore.properties`); без него APK остаётся неподписанным.

Финальный подписанный release WinAi **2.0.0** (3 ABI, versionCode 20000): **31 587 742 Б** (≈30.12 МБ), SHA-256 `9794f268a5a345021dee2e21b786a6f8f285b315203bf9d62ca53c8ff0d40c39`, файл `dist/WinAi-2.0.0-universal-release-signed.apk`. Подпись проверена `apksigner verify --print-certs`: APK Signature Scheme v2, signer `CN=VixoStudio, OU=WinAi, O=VixoStudio, L=WinAi, C=RU`, SHA-256 сертификата `1cb5c259b226f4379f9d7f26ac00408c5aa1038a37508eab2855fe809d80356e`. В APK входят `libwinai.so` и `libwinimage.so` для arm64-v8a / armeabi-v7a / x86_64 и `assets/models.json` на 13 локальных моделей (Pulse/Spark/Ember 2.1, Zenith 2.1, Lumen 1.1). Предыдущие `WinAi-1.3.0`, `1.2.0`, `1.1.0` и `1.0.0` оставлены в `dist/` как архив.

## Автообновление, каталог моделей и подпись

**Источники обновлений приложения.** `UpdateConfig` берёт значения из BuildConfig (`winai.githubRepo` = `VixoStudio/WinAi`, `winai.catalogUrl`, `winai.catalogMirror`). Проверка идёт только по GitHub `releases/latest`; выбирается версия новее текущей по `SemVer` (`1.3.0` → versionCode 10300). APK-ассеты со словом `unsigned` игнорируются, предпочитается `universal-signed`. Скачанный APK кладётся в `filesDir/updates/`; если в релизе указан SHA-256 (GitHub `digest` или строка `SHA256: …` в описании), он проверяется. Установка — через `FileProvider` (`${applicationId}.fileprovider`, `res/xml/file_paths.xml`) и системный установщик; Android требует подтверждения установки, а при смене ключа подписи откажет в обновлении поверх.

**Публикация релиза.** `python scripts/publish_update.py --apk dist/WinAi-2.0.0-universal-release-signed.apk --version 2.0.0 --notes "…" --yes` (по умолчанию dry-run). Скрипт сам находит вход в GitHub: переменная `GITHUB_TOKEN`, команда `gh auth token` или сохранённые учётные данные Git Credential Manager (`git credential fill`); пароль/токен не печатается. Он создаёт репозиторий `VixoStudio/WinAi` (если его нет), кладёт `README.md`, `models.json`, `.gitignore`, создаёт GitHub Release `v2.0.0` и загружает подписанный APK и `models.json` (каталог доступен по `releases/latest/download/models.json`). Обновления идут только через GitHub. Опубликованный релиз: [VixoStudio/WinAi v2.0.0](https://github.com/VixoStudio/WinAi/releases/tag/v2.0.0) (предыдущие — [v1.3.0](https://github.com/VixoStudio/WinAi/releases/tag/v1.3.0), [v1.2.0](https://github.com/VixoStudio/WinAi/releases/tag/v1.2.0) и [v1.1.0](https://github.com/VixoStudio/WinAi/releases/tag/v1.1.0)).

**Политика поколений моделей.** `ModelUpdatePlanner` (чистый Kotlin, покрыт тестами): линейка определяется по id без суффикса версии (`winllm-spark-2.0` → `winllm-spark`); принимается только следующий минор (`2.0 → 2.1`, `2.1 → 2.2`); если удалённый каталог содержит только `2.2` при текущей `2.0`, выводится «Пропущено … сначала нужна 2.1»; мажорный скачок (`3.0`) не ставится автоматически; новые линейки — только `1.0`. После «Обновить каталог» принятые модели заменяются на месте и сохраняются в `filesDir/models_remote.json`; следующая проверка увидит `2.1` и предложит `2.2`. Установленная 1.3.0 (каталог с 2.0) увидит шаги `2.0 → 2.1` для Ember, Spark, Pulse; онлайн-модель приходит с APK 2.0.0.

**Ключ подписи.** `D:\runtime\winai-toolchain\keys\winai-release.jks` (PKCS12, alias `winai`, RSA 4096, действует до 2054-05-17) и `keystore.properties` лежат вне репозитория; `app/build.gradle.kts` ищет `keystore.properties` в корне проекта или в `D:/runtime/winai-toolchain/keys/`. Сертификат: `CN=VixoStudio, OU=WinAi, O=VixoStudio, L=WinAi, C=RU`, SHA-256 `1cb5c259b226f4379f9d7f26ac00408c5aa1038a37508eab2855fe809d80356e`. Храните копию ключа: обновления поверх установленного приложения возможны только с той же подписью.

## Инструмент предпросмотра UI (`preview/`)

Поднимает эмулятор Android 15 (x86_64, WHPX) в `D:\runtime\winai-toolchain\avd`, ставит APK, проходит по экранам и собирает галерею `preview/latest/index.html`.

```powershell
powershell -ExecutionPolicy Bypass -File scripts\setup_preview_emulator.ps1   # разово
preview\watch-inbox.bat                                                        # watcher: положить .apk в preview\inbox
preview\preview-apk.bat dist\WinAi-2.0.0-universal-release-signed.apk         # разово
```

Для WinAi скрипт снимает чат, «Модели», «Настройки» (через `--es winai_screen models|settings`). Скрытые экраны `--es winai_screen demo_math` и `demo_crossword` открывают проверку формул/схем и кроссворда. Подробности — `preview/README.md`.

## Модели и категории

Каталог `models.json` (и его копия в `assets`) — 13 локальных моделей; онлайн-модель WinLLM Orbit встроена в приложение. Автор линеек — VixoStudio.

| Категория | Модель | База | Квант | Размер | ОЗУ | Контекст | Лицензия | HF |
|---|---|---|---|---:|---|---|---|---|
| Текст | **WinLLM Ember 2.1** | `huihui-ai/Qwen2.5-0.5B-Instruct-abliterated-v3` | Q4_K_M | 397 813 024 Б | 2–3 ГБ ОЗУ | 1024–2048 | Apache-2.0 | `VixoStudio/WinLLM-Ember-2.1-GGUF` |
| Текст | **WinLLM Spark 2.1** | `huihui-ai/Huihui-Qwen3-1.7B-abliterated-v2` | Q4_K_M | 1 107 410 720 Б | 4 ГБ ОЗУ | 2048–4096 | Apache-2.0 | `VixoStudio/WinLLM-Spark-2.1-GGUF` |
| Текст | **WinLLM Pulse 2.1** | `huihui-ai/Qwen2.5-3B-Instruct-abliterated-SFT` | Q4_K_M | 1 929 911 008 Б | 6–8 ГБ ОЗУ | 4096–4096 | Apache-2.0 | `VixoStudio/WinLLM-Pulse-2.1-GGUF` |
| Текст | **WinLLM Flare 2.0** | `huihui-ai/Qwen2.5-7B-Instruct-abliterated-v2` | Q4_K_M | 4 683 080 192 Б | 12–16 ГБ ОЗУ | 4096–8192 | Apache-2.0 | `VixoStudio/WinLLM-Flare-2.0-GGUF` |
| Текст | **WinLLM Beam 2.0** | `huihui-ai/Huihui-Qwen3-8B-abliterated-v2` | Q4_K_M | 5 027 787 808 Б | 12–16 ГБ ОЗУ | 4096–8192 | Apache-2.0 | `VixoStudio/WinLLM-Beam-2.0-GGUF` |
| Текст | **WinLLM Zenith 2.1** | `IlyaGusev/gemma-2-9b-it-abliterated` | Q4_K_M | 5 761 067 520 Б | 12–16 ГБ ОЗУ | 4096–8192 | Gemma Terms of Use | `VixoStudio/WinLLM-Zenith-2.1-GGUF` |
| Play | **WinLLM Muse 3B 1.0** *(Play, веса Pulse 2.0)* | `huihui-ai/Qwen2.5-3B-Instruct-abliterated-SFT` | Q4_K_M | 1 929 911 008 Б | 6–8 ГБ ОЗУ | 4096–4096 | Apache-2.0 | `VixoStudio/WinLLM-Muse-3B-1.0-GGUF` |
| Фото | **WinVLM Glint 1.0** | `HuggingFaceTB/SmolVLM-500M-Instruct` | Q4_K_M+ mmproj Q8_0 | 303 252 160 Б + 108 783 360 Б | 2 ГБ ОЗУ | 2048–4096 | Apache-2.0 | `VixoStudio/WinVLM-Glint-1.0-GGUF` |
| Фото | **WinVLM Vela 1.0** | `mlabonne/gemma-3-4b-it-abliterated` | Q4_K_M+ mmproj F16 | 2 489 894 304 Б + 851 251 104 Б | 8 ГБ ОЗУ | 2048–4096 | Gemma Terms of Use | `VixoStudio/WinVLM-Vela-1.0-GGUF` |
| Фото | **WinVLM Lumen 1.1** | `HuggingFaceTB/SmolVLM2-2.2B-Instruct` | Q4_K_M+ mmproj Q8_0 | 1 112 603 616 Б + 592 523 200 Б | 6 ГБ ОЗУ | 2048–4096 | Apache-2.0 | `VixoStudio/WinVLM-Lumen-1.1-GGUF` |
| Видео | **WinVLM Motion 1.0** | `HuggingFaceTB/SmolVLM2-2.2B-Instruct` | Q4_K_M+ mmproj Q8_0 | 1 112 602 656 Б + 592 523 200 Б | 6 ГБ ОЗУ | 4096–8192 | Apache-2.0 | `VixoStudio/WinVLM-Motion-1.0-GGUF` |
| Аудио | **WinVLM Hear 1.0** *(скоро в приложении)* | `openai/whisper-large-v3-turbo` | Q5_0 | 574 041 195 Б | 2–3 ГБ ОЗУ | 448–448 | MIT | `VixoStudio/WinVLM-Hear-1.0` |
| Генерация фото | **WinFoto Mini 1.0** | `Lykon/dreamshaper-8-lcm` | Q4_0 | 1 625 373 856 Б | 3 ГБ ОЗУ | 512–512 | creativeml-openrail-m | `VixoStudio/WinFoto-Mini-1.0` |
| Онлайн | **WinLLM Orbit** *(GLM-5.3-Flash, z.ai)* | `облачная модель z.ai` | без загрузки | — | интернет + ключ z.ai | до 131 072 | условия z.ai | `—` |

- Поля записи: `id`, `name`, `version`, `params`, `targetParams`, `paramsBillions`, `family`, `quant`, `fileName`, `sizeBytes`, `sha256`, `url`, `mirrors`, `minTotalRamMb`, `ramLabel`, `contextDefault`, `contextMax`, `mmapRequired`, `promptFormat`, `baseModel`, `baseGgufRepo`, `baseGgufFile`, `license` (+ `licenseNote`/`licenseUrl` для Gemma), `status`, `releaseNotes`, `creator`, `role`; у VLM-слоёв — объект `vision`.
- Роли: `llm` (основной чат), `vision` (фото-слой WinVLM), `video`, `audio` (речь, ggml `.bin`), `image` (WinFoto Mini), `play` (WinLLM Muse 3B для Play); онлайн-модель — виртуальная роль `online` (`data/OnlineModels.kt`), в автоподборе по ОЗУ не участвует и скачать её нельзя.

### WinLLM 2.1: дообучение на задачах с пошаговыми решениями

Локальный набор задач 2.1: **3300 примеров** (2400 задач с пошаговыми решениями + 900 примеров общего диалога для сохранения разговорных навыков), **96 проверочных**; формат `messages`, системный промпт WinAi с требованием LaTeX. Источники и лицензии — в локальных материалах `dataset/` (в APK и GitHub не входят). Обучение — QLoRA 4-bit NF4 на том же тренере `training/train_winllm_local.py`, финализация — `finalize_slot_v4.py` (`outputs-v4/<slot>/`, GGUF в `dist/gguf-v4/`).

| Слот | Статус | Шаги / эпохи | seq / batch × accum | LoRA | train_loss | eval_loss | Время | Пик VRAM | GGUF |
|---|---|---|---:|---|---:|---:|---:|---:|---|
| Ember 2.1 | done | 220 / 1,063 | 512 / 2 × 8 | r16 α32 | 1,0461 | 0,8575 | 18,1 мин | 2,86 ГиБ | WinLLM-Ember-2.1-Q4_K_M.gguf, 397 813 024 Б, sha `b75292ff…` |
| Spark 2.1 | done | 180 / 0,873 | 512 / 2 × 8 | r16 α32 | 0,9175 | 0,7211 | 21,0 мин | 4,57 ГиБ | WinLLM-Spark-2.1-Q4_K_M.gguf, 1 107 410 720 Б, sha `ff12dc0f…` |
| Pulse 2.1 | done | 140 / 0,339 | 512 / 1 × 8 | r32 α64 | 0,8690 | 0,6853 | 19,1 мин | 4,65 ГиБ | WinLLM-Pulse-2.1-Q4_K_M.gguf, 1 929 911 008 Б, sha `a8295c5f…` |

**Качество 2.1 (честно).**
- **Spark 2.1** — лучший баланс: на 11 проверочных задачах **все 11 ответов верны** (линейное уравнение `x = 5`, дроби `5/6`, проценты `680`, теорема Пифагора `10 см`, площадь/периметр `60/34`, вероятность `5/8`, текстовая задача `21`, третий угол `70°`, квадратное уравнение `x = 2` или `3`, упрощение `−2a + 6`, объяснение дождя); ответы краткие и чистые. `eval_loss` 0,7211 против 0,9002 у Spark 2.0.
- **Pulse 2.1** — `eval_loss` 0,6853 против 0,8167 у Pulse 2.0; верно решает уравнения, дроби, проценты, площадь/периметр, вероятность, углы и упрощение выражений. В задаче на теорему Пифагора **без системного промпта** ошиблась, а формулировки местами шероховаты. С системным промптом WinAi (явно задаёт `c² = a² + b²` и `c = √(a² + b²)`) ответ проверен на Q4_K_M: гипотенуза `10 см`, шаги верные. Рекомендуется режим «По шагам» и системный промпт приложения.
- **Ember 2.1** — самая лёгкая (0,5B) для 2–3 ГБ ОЗУ; Eval-сэмплы Ember 2.1 — `outputs-v4/ember/eval_samples.txt`. Полностью верны 5 из 11 проверочных задач (дроби, проценты, третий угол, квадратное уравнение, алгебра; в Пифагоре верны формула и 10, но слова искажены); ошибки — линейное уравнение, периметр, вероятность и текстовая задача. 0,5B нестабильна; для задач выбирайте Spark или Pulse.
- Eval-сэмплы: `outputs-v4/pulse/eval_samples.txt`, `outputs-v4/spark/eval_samples.txt`, `outputs-v4/ember/eval_samples.txt`; карточки HF — в `training/`-артефактах. Старые 2.0 (`WinLLM-{Ember,Spark,Pulse}-2.0-GGUF`) остаются архивом.

### Остальные WinLLM

**WinLLM 2.0 (полный датасет 5474 примера, `outputs-v2/`, `dist/gguf-v2/`):**

| Слот | Шаги / эпохи | seq / eff.batch | LoRA | train_loss | eval_loss | Время | Пик VRAM | GGUF |
|---|---|---:|---|---:|---:|---:|---:|---|
| Ember 2.0 | 446 / 1,3 | 512 / 16 | r16 α32 | 1,1112 | 1,0428 | 24,4 мин | 2,86 ГиБ | Q4_0, 352 160 032 Б, sha `8e871ef1…` |
| Spark 2.0 | 429 / 1,25 | 512 / 16 | r16 α32 | 1,0080 | 0,9002 | 55,2 мин | 4,57 ГиБ | Q4_K_M, 1 107 410 720 Б, sha `f4d2d86f…` |
| Pulse 2.0 | 857 / 1,25 | 448 / 8 | r32 α64 | 0,8882 | 0,8167 | 110,4 мин | 4,51 ГиБ | Q4_K_M, 1 929 911 008 Б, sha `fef73a3f…` |

**Старшие слоты (QLoRA на 8 ГБ VRAM, `outputs-v3/`, `dist/gguf-v3/`):**

| Слот | База | Шаги / эпохи | seq / eff.batch | LoRA | train_loss | eval_loss | Время | Пик VRAM | GGUF Q4_K_M |
|---|---|---|---|---:|---:|---:|---:|---:|---|
| Flare 2.0 | `huihui-ai/Qwen2.5-7B-Instruct-abliterated-v2` (7,6B) | 80 / 0,625 | 192 / 8 | r8 α16 | 1,3527 | 1,0414 | 646,6 с | 8,69 ГиБ | 4 683 080 192 Б, sha `f7f84aef…` |
| Beam 2.0 | `huihui-ai/Huihui-Qwen3-8B-abliterated-v2` (8,2B) | 60 / 0,469 | 192 / 8 | r8 α16 | 1,7462 | 1,3383 | 651,5 с | 9,67 ГиБ | 5 027 787 808 Б, sha `59f1ea5e…` |
| Zenith 2.1 | `IlyaGusev/gemma-2-9b-it-abliterated` (Gemma 2 9,2B) | 60 / 0,117 | 128 / 2 | r8 α16 | 1,7290 | 1,4084 | 1806,9 с | 9,74 ГиБ | 5 761 067 520 Б, sha `627b0762…` |

- **Flare 2.0** — QLoRA 80 шагов, eval_loss 1,0414; **Beam 2.0** — 60 шагов, eval_loss 1,3383, склонна уходить в блок рассуждений Qwen3 (ответы обрываются на 128 токенах); **Zenith 2.1** — 60 шагов, eval_loss 1,4084 против 2,7556 у 6-шаговой 2.0; в eval Q4_K_M верно решает `3x + 7 = 22`, объясняет Rayleigh scattering и дождь без обрыва; обучение всё ещё короткое (0,117 эпохи), полное требует GPU ≥24 ГБ. **WinLLM Muse 3B 1.0** — веса Pulse 2.0 для Play (`role: play`), отдельный репозиторий; в Play используется `playEngine`, основная LLM выгружается.
- Адаптеры и merged-чекпоинты лежат локально (`outputs-v2/`, `outputs-v3/`, `outputs-v4/`), на HF выгружаются только GGUF, `README.md` и `eval_samples.txt`.

## Онлайн-модель WinLLM Orbit (z.ai GLM-5.3-Flash)

- **Что это.** Облачная модель `glm-5.3-flash` через OpenAI-совместимый API z.ai (`https://api.z.ai/api/paas/v4/chat/completions`), без загрузки на телефон. В каталоге — вкладка «Онлайн», в шапке чата — pill «Онлайн».
- **Возможности.** Always-on thinking (`thinking.type = enabled`, `reasoning_effort = low|high`), встроенный веб-поиск (`tools: web_search`, `search_engine: search-prime`, `search_result: true`, 5 результатов) с добавлением блока «Источники» со ссылками, приём фото через `image_url` (base64 JPEG) — локальный WinVLM для онлайн-режима не нужен. Отправка фото с онлайн-моделью работает; видео — только с локальной моделью и WinVLM Motion.
- **Настройки.** «Настройки → Онлайн-модель»: поле ключа (маскированный ввод, хранится в приватных SharedPreferences, в логи не пишется), ссылка «Получить на z.ai», переключатель «Искать в интернете» (вкл.), скорость «Быстро / Вдумчиво»; при 401/402/429 показывается понятная подсказка. Ключ z.ai в репозиторий и APK не входит.
- **Проверка.** Модульные тесты проверяют сборку тела запроса, SSE-разбор `content`/`reasoning_content`/`web_search`, ошибки и форматирование источников; реальный сетевой вызов требует ключ пользователя и в автотестах не выполнялся.

## Голосовой режим «Разговор»

- Кнопка микрофона в композере открывает полноэкранный режим: `SpeechRecognizer` (ru-RU, частичные результаты) → `WinAiViewModel.sendMessageText` → стриминг ответа → `TextToSpeech` (русский голос, при отсутствии — предупреждение и ссылка на настройки речи) → автоматическое прослушивание снова. Кнопки «Я закончил(а)», «Прервать и сказать», «Говорить», статусы «Слушаю / Думаю / Говорю», подсказки при ошибках и ссылки на настройки голосового ввода/синтеза речи.
- Разрешение `RECORD_AUDIO` запрашивается при входе; в manifest добавлены `<queries>` для `RecognitionService` и `TTS_SERVICE`. Озвучка и распознавание — системные сервисы Android (на Android 12+ с офлайн-пакетом могут работать без сети); отдельная модель в APK не нужна, `WinVLM Hear 1.0` остаётся «скоро».
- `SpeechText` очищает Markdown/LaTeX/ссылки/блок «Источники» перед озвучкой (покрыто тестами). В эмуляторе без микрофона и русского TTS голосовой сценарий целиком не прогонялся — проверены сборка и логика.

## WinVLM: слои для фото, видео и аудио

| Слой | Категория | База | Файлы | ОЗУ | Лицензия | HF |
|---|---|---|---|---|---|---|
| **WinVLM Glint 1.0** | Фото (слабые телефоны) | `HuggingFaceTB/SmolVLM-500M-Instruct` (0,51B) | Q4_K_M 303 252 160 Б + mmproj Q8_0 108 783 360 Б | 2 ГБ | Apache-2.0 | `VixoStudio/WinVLM-Glint-1.0-GGUF` |
| **WinVLM Vela 1.0** | Фото (средние/сильные) | `mlabonne/gemma-3-4b-it-abliterated` (4,3B) | Q4_K_M 2 489 894 304 Б + mmproj F16 851 251 104 Б | 8 ГБ | Gemma Terms of Use | `VixoStudio/WinVLM-Vela-1.0-GGUF` |
| **WinVLM Lumen 1.1** | Фото (средние телефоны) | `HuggingFaceTB/SmolVLM2-2.2B-Instruct`, LoRA VixoStudio (2,25B) | Q4_K_M 1 112 603 616 Б + mmproj Q8_0 592 523 200 Б | 6 ГБ | Apache-2.0 | `VixoStudio/WinVLM-Lumen-1.1-GGUF` |
| **WinVLM Motion 1.0** | Видео / мультикадр | `HuggingFaceTB/SmolVLM2-2.2B-Instruct` (2,25B) | Q4_K_M 1 112 602 656 Б + mmproj Q8_0 592 523 200 Б | 6 ГБ | Apache-2.0 | `VixoStudio/WinVLM-Motion-1.0-GGUF` |
| **WinVLM Hear 1.0** | Аудио / речь | `openai/whisper-large-v3-turbo` (0,81B) | ggml Q5_0 `.bin` 574 041 195 Б | 2–3 ГБ | MIT | `VixoStudio/WinVLM-Hear-1.0` |

- **Lumen 1.1** — QLoRA 4-bit 240 шагов на 68 изображениях / 237 примерах (15,1 мин, пик VRAM 3,60 ГБ, loss 0,0088); лучше идентичность WinVLM Lumen и OCR чеков (итог 839.50, НДС 139.92, цены 58.00 / 94.50 / 288.00, «ПИВО 24»), но свободные описания сцен и мелкий текст слабые — для документов Vela. **Vela** на ПК: чек, объявления, газета — числа верны; 66–98 с/фото, пик ~3,4 ГБ. **Glint**: простые сцены 10–25 с, на русских текстовых промптах может повторяться. **Motion**: 4 кадра с надписями распознаны по порядку (114 с), движение мяча определено, плотный текст слабо. **Hear**: EN/RU WAV распознаны почти дословно (pywhispercpp), в приложении пока «скоро».
- **Фото-цепочка в чате.** `preparePhotoLayer` → `VisionAdvisor.pick` → `ensureVisionLayerLoadedLocked` → VLM-слой описывает снимок и переписывает текст → `withVisionCaption` + `languageHint` → основная LLM отвечает; пользователь видит блок «WinVLM увидел · может ошибаться». Основная LLM выгружается перед VLM-слоем и перезагружается после. Motion получает коллаж 2×2 из 4 кадров (10/37/63/90%) и анализируется тем же VLM-путём.

## WinFoto Mini — генерация изображений в чате

Генерация полностью локальная: ПК-сервер не нужен, интернет после скачивания модели не требуется. Движок **stable-diffusion.cpp** (`5498cc0d`, ggml `2d3876d5`) собран отдельной библиотекой `libwinimage.so` (JNI `ImageBridge`, экспорт скрыт `winimage.map`); в движок добавлен патч отмены между шагами.

| Параметр | Значение |
|---|---|
| Модель | **WinFoto Mini 1.0** — DreamShaper 8 LCM (SD 1.5 + LCM LoRA), UNet ~0,86 млрд, CLIP ViT-L, VAE |
| Файл | `WinFoto-Mini-1.0-Q4_0.gguf`, 1 625 373 856 Б (≈1,51 ГиБ), SHA-256 `a59b0154…78866` |
| HF | [VixoStudio/WinFoto-Mini-1.0](https://huggingface.co/VixoStudio/WinFoto-Mini-1.0) (GGUF, README, LICENSE, manifest) |
| Лицензия | CreativeML OpenRAIL-M |
| Настройки | 512×512 (на слабом устройстве 384×384), 4 шага (2–6), CFG 1.5, сэмплер LCM, негатив `blurry, low quality, watermark`; промпт на английском |
| Стили в чате | Авто, Фото, Рисунок, Аниме, Кино, Минимализм, Карандаш (`ImageStyle`; суффикс и негатив добавляются к промпту) |
| Память | на CPU пик ~1,7–2,0 ГБ (веса 1,55 ГБ + буферы), на устройстве закладывать ~2,0–2,5 ГБ |
| Резерв | WinFoto Nano 1.0 (Tiny-SD, Q4_K, 739 МБ, 20 шагов, CFG 7.0, Euler a) — только локально, на HF не выгружалась |

**Как это работает.** `ImageRequestDetector` распознаёт «сгенерируй фото…», «нарисуй…», «создай картинку…», «generate an image…» и извлекает сцену, не срабатывая на технические схемы/чертежи (слова `треугольник`, `окружность`, `круг`, `схема`, `чертёж`, `график` исключены — они уходят в `diagram`). Активная WinLLM (локальная; если выбрана онлайн-модель — берётся доступная локальная) составляет английский промпт через `IMAGE_PLANNER_SYSTEM_PROMPT`, затем `WinAiViewModel.startImageGeneration` выгружает LLM, загружает WinFoto Mini, рисует PNG с прогрессом «Рисую изображение… N%» и сохраняет в `filesDir/chat_images/gen-<id>.png`; в чате — кнопка «Сохранить» в Галерею. Выбранный стиль (`ChatUiState.imageStyle`) добавляет суффикс к промпту и негативные слова.

**Проверено на хосте:** CPU 512×512/4 шага — 116,2 с, пик RAM 1928 МБ; 384×384 — 66,2 с; GPU Vulkan RTX 5060 — 89,5 с; сборка `libwinimage.so` для всех ABI, R8 сохраняет `ImageBridge`. **Не проверено:** рендер на реальном Android; Vulkan-бэкенд `libwinimage.so` под Android не собран (нет host C++ тулчейна для `vulkan-shaders-gen`), OpenCL в NDK отсутствует — работает CPU.

## Play и WinLLM Muse 3B 1.0

- **Вход.** 4-значный PIN; при первом входе задаются два PIN (`PlayPins` — соль + SHA-256). Основной открывает реальные Play-чаты, второй — пустое пространство; смена PIN — по текущему PIN и двум новым.
- **Хранение.** `play_real.json` / `play_decoy.json` раздельно, в обычную историю не попадают; меню «Чаты Play» — выбрать, переименовать, удалить один/все с подтверждением. При уходе в фон окно Play закрывается и скрывается от скриншотов (`FLAG_SECURE`).
- **Сценарий и модель.** «Кто она», «Кто я», «Сценарий» → `PromptBuilder.playSystemPrompt`. **WinLLM Muse 3B 1.0** (`role: play`, 3,1B, Qwen 2.5 3B + QLoRA VixoStudio, Q4_K_M 1 929 911 008 Б) — отдельный HF-репозиторий, веса соответствуют Pulse 2.0; отдельный `playEngine`, основная LLM выгружается. `PlayAdvisor` выбирает скачанную модель по ОЗУ.

## Данные для дообучения

- Основной датасет `data/processed/{train.jsonl, val.jsonl, stats.json, READY}`: **5643 примера** (5474 train / 169 val), **3,14 млн токенов** (Qwen2.5-0.5B), доля русского ~13%, формат `messages`; 17 из 19 источников `data/sources_scout.json`; план и лицензии — `dataset/PLAN.md`.
- Локальный набор задач 2.1: 3300 примеров (2400 задач с пошаговыми решениями + 900 общего диалога), 96 проверочных; источники — в локальных материалах `dataset/`; дополнительный набор для проверки геометрии — в локальной папке `data/`.

## Дообучение WinLLM

Метод: QLoRA 4-bit NF4 double-quant (`transformers 5.27.1 + peft 0.22.0 + bitsandbytes 0.51.0`, `torch 2.11.0+cu128`, нативный Windows-тренер `training/train_winllm_local.py`), assistant-only лосс, `paged_adamw_8bit`, cosine LR, gradient checkpointing; merge в 16-bit HF (старшие слоты — потоковый `training/merge_lora_stream_v3.py`), конвертация GGUF, квантизация llama.cpp; eval через `llama-cli`/`llama-completion`.

Таблица метрик 2.1 — выше. Для 2.0 и старших слотов сохранены артефакты `outputs-v2/` и `outputs-v3/`; в приложении каталог заменяет 2.0 на 2.1 по политике последовательных шагов. Eval-сэмплы и статусы — `outputs-v4/<slot>/STATUS.json`, `eval_samples.txt`.

## Публикация на Hugging Face

Токен VixoStudio (write) хранился вне репозитория (`D:\runtime\winai-toolchain\.hf_token`) и удалён после загрузок; в файлах и документации секретов нет. Содержимое новых репозиториев, размеры и LFS SHA-256 проверены через HF API; карточки — без запрещённых слов.

**WinLLM (модели, GGUF):**
- [VixoStudio/WinLLM-Ember-2.1-GGUF](https://huggingface.co/VixoStudio/WinLLM-Ember-2.1-GGUF) — `WinLLM-Ember-2.1-Q4_0.gguf`, 397 813 024 Б, LFS `b75292ffe32b…`.
- [VixoStudio/WinLLM-Spark-2.1-GGUF](https://huggingface.co/VixoStudio/WinLLM-Spark-2.1-GGUF) — `WinLLM-Spark-2.1-Q4_K_M.gguf`, 1 107 410 720 Б, LFS `ff12dc0fd8e3…`.
- [VixoStudio/WinLLM-Pulse-2.1-GGUF](https://huggingface.co/VixoStudio/WinLLM-Pulse-2.1-GGUF) — `WinLLM-Pulse-2.1-Q4_K_M.gguf`, 1 929 911 008 Б, LFS `a8295c5f681e…`.
- [VixoStudio/WinLLM-Flare-2.0-GGUF](https://huggingface.co/VixoStudio/WinLLM-Flare-2.0-GGUF) — `WinLLM-Flare-2.0-Q4_K_M.gguf`, 4 683 080 192 Б, LFS `f7f84aef619a…`.
- [VixoStudio/WinLLM-Beam-2.0-GGUF](https://huggingface.co/VixoStudio/WinLLM-Beam-2.0-GGUF) — `WinLLM-Beam-2.0-Q4_K_M.gguf`, 5 027 787 808 Б, LFS `59f1ea5ea31c…`.
- [VixoStudio/WinLLM-Zenith-2.1-GGUF](https://huggingface.co/VixoStudio/WinLLM-Zenith-2.1-GGUF) — `WinLLM-Zenith-2.1-Q4_K_M.gguf`, 5 761 067 520 Б, LFS `627b07622893…` (QLoRA 60 шагов, eval_loss 1,4084).
- [VixoStudio/WinLLM-Muse-3B-1.0-GGUF](https://huggingface.co/VixoStudio/WinLLM-Muse-3B-1.0-GGUF) — `WinLLM-Muse-3B-1.0-Q4_K_M.gguf`, 1 929 911 008 Б, LFS `fef73a3f7b72…` (Play-модель).
- Архив: `WinLLM-Ember-2.0-GGUF`, `Spark-2.0-GGUF`, `Pulse-2.0-GGUF`, `Zenith-2.0-GGUF`, `WinLLM-{Ember,Spark,Pulse}-1.0-GGUF`.

**WinVLM (слои, GGUF / ggml):**
- [VixoStudio/WinVLM-Glint-1.0-GGUF](https://huggingface.co/VixoStudio/WinVLM-Glint-1.0-GGUF) — `WinVLM-Glint-1.0-Q4_K_M.gguf` + `WinVLM-Glint-1.0-mmproj-Q8_0.gguf`.
- [VixoStudio/WinVLM-Vela-1.0-GGUF](https://huggingface.co/VixoStudio/WinVLM-Vela-1.0-GGUF) — `WinVLM-Vela-1.0-Q4_K_M.gguf` + `WinVLM-Vela-1.0-mmproj-F16.gguf`.
- [VixoStudio/WinVLM-Lumen-1.1-GGUF](https://huggingface.co/VixoStudio/WinVLM-Lumen-1.1-GGUF) — `WinVLM-Lumen-1.1-Q4_K_M.gguf` (1 112 603 616 Б, LFS `91405630…`) + `WinVLM-Lumen-1.1-mmproj-Q8_0.gguf` (592 523 200 Б); `WinVLM-Lumen-1.0-GGUF` — архив.
- [VixoStudio/WinVLM-Motion-1.0-GGUF](https://huggingface.co/VixoStudio/WinVLM-Motion-1.0-GGUF) — `WinVLM-Motion-1.0-Q4_K_M.gguf` + `WinVLM-Motion-1.0-mmproj-Q8_0.gguf`.
- [VixoStudio/WinVLM-Hear-1.0](https://huggingface.co/VixoStudio/WinVLM-Hear-1.0) — `WinVLM-Hear-1.0-large-v3-turbo-q5_0.bin`.

**WinFoto:**
- [VixoStudio/WinFoto-Mini-1.0](https://huggingface.co/VixoStudio/WinFoto-Mini-1.0) — `WinFoto-Mini-1.0-Q4_0.gguf`, 1 625 373 856 Б, LFS `a59b01541f14…`, CreativeML OpenRAIL-M. Архивные SDXL-репозитории `WinFoto-{Ember,Pulse,Flare}-1.0` в приложении не используются.

## Проверено / не проверено

| Проверено | Результат |
|---|---|
| JVM-тесты приложения | **121 OK**, 0 ошибок (108 прежних + `FeatureV2Test`: `TaskModes`, `TokenBudget`, кроссворд и запасной парсер, `DiagramSpec`, `\boxed`/`\binom`, онлайн-запрос/SSE/ошибки/источники, стили рисования, `SpeechText`) |
| `assembleDebug` и `assembleRelease` (R8 + shrinkResources) | OK, 3 ABI; release 2.0.0 **подписан** ключом VixoStudio, `apksigner verify --print-certs` — Verifies (v2), сертификат SHA-256 `1cb5c259…0356e`; в APK `libwinai.so` и `libwinimage.so` для arm64-v8a / armeabi-v7a / x86_64, `assets/models.json` побайтово совпадает с корневым каталогом (13 моделей) |
| `validate_catalog.py --check-hf` | OK: 13 моделей, размеры, SHA-256 и URL подтверждены HF; `models.json` = `assets/models.json` |
| HF API | 24 публичных репозитория VixoStudio: новые `WinLLM-{Pulse,Spark,Ember}-2.1-GGUF` (README + GGUF + eval_samples, LFS SHA-256 совпадают), 21 прежний/архивный; карточки новых репозиториев без запрещённых слов |
| GitHub Releases | Репозиторий [VixoStudio/WinAi](https://github.com/VixoStudio/WinAi) (public, ветка main, автор коммитов VixoStudio); релиз [v2.0.0](https://github.com/VixoStudio/WinAi/releases/tag/v2.0.0): `WinAi-2.0.0-universal-release-signed.apk` (31 587 742 Б, digest `sha256:9794f268…`) и `models.json` (22 769 Б, `sha256:cedfe33e…`); каталог доступен по `releases/latest/download/models.json` и `raw.githubusercontent.com/VixoStudio/WinAi/main/models.json`; README и скриншоты `preview/showcase/`; релизы `v1.3.0`, `v1.2.0`, `v1.1.0` сохранены |
| training / dataset `unittest` | 33 OK / 13 OK |
| `check_positioning.py` / скан запрещённых слов | 0 нарушений / 0 (кроме списка-стража `UiTextGuardTest`) |
| Реальное обучение WinLLM 2.1 | Pulse 2.1 (140 шагов), Spark 2.1 (180), Ember 2.1 (220); QLoRA 4-bit, loss/eval_loss и артефакты — таблица выше; HF-загрузка подтверждена |
| WinVLM Lumen 1.1 / Motion / Hear | Lumen 1.1 — 240 шагов (905,5 с, 3,60 ГБ), HF подтверждён; Motion — 4 кадра/пейзаж/мяч на ПК; Hear — EN/RU WAV на ПК |
| WinFoto Mini на хосте | CPU 512×512 — 116,2 с, 1928 МБ; 384×384 — 66,2 с; GPU Vulkan — 89,5 с; Nano — 221 с; стили проверены unit-тестом |
| Эмулятор Android 15 x86_64 (headless, WinAi 2.0.0) | Установка подписанного APK, первый запуск с подбором, чат с подсказками, «Модели» (вкладки Чат/Онлайн/Фото/Видео/Аудио/Рисунок/Play, уровни и карточки), «Настройки» (авто-токены, онлайн-ключ, обновления), демо-экраны формул/схем и кроссворда; сняты 8 PNG 1080×2400; эмулятор остановлен. Реальные генерация фото, разговор с микрофоном, Play и установка обновления поверх в эмуляторе не прогонялись |

| Не проверено | Причина |
|---|---|
| Онлайн-вызов z.ai | нет ключа пользователя в тестовом окружении; проверены протокол и SSE unit-тестами |
| Голосовой режим целиком | в headless-эмуляторе нет микрофона и русского TTS; проверены сборка и `SpeechText` |
| Реальное ARM-устройство, Flare/Beam/Zenith в рантайме | нет физического устройства; нужен телефон с 12–16 ГБ ОЗУ |
| Рендер WinFoto Mini и Vulkan на Android | проверены сборка всех ABI, JNI, R8 и хост; host C++ тулчейна для Vulkan-shaders нет |
| Vela и Lumen на 8-ГБ телефонах | проверены на ПК; в 6-ГБ эмуляторе Vela не завершила изображение |
| Motion и Hear в приложении | Motion работает (4 кадра, без звука); Hear помечен `status: "soon"` — расшифровки аудио в чате нет |
| Полное обучение Zenith 2.1 и 2.1-слотов | ограничено VRAM/временем: Zenith 0,117 эпохи; 2.1 — 0,34–0,99 эпохи, см. честные ограничения |

## Ограничения и риски

- **WinLLM 2.1.** Обучение 2.1 — 140–220 шагов на 3300 примерах (0,34–1,06 эпохи): метрики заметно ниже 2.0, но **Pulse 2.1** без системного промпта ошибается в теореме Пифагора и местами шероховат в формулировках (с системным промптом WinAi ответ верный); **Spark 2.1** — 11/11 проверочных задач, рекомендуется как основной средний слот; **Ember 2.1** — 0,5B, ограничен в длинных рассуждениях. **Flare 2.0/Beam 2.0** — короткое QLoRA, Beam уходит в блок рассуждений; **Zenith 2.1** — 60 шагов (0,117 эпохи, eval_loss 1,4084 против 2,7556 у 2.0); полное обучение требует GPU ≥24 ГБ. **Lumen 1.1** — лучше OCR чеков и идентичность, но свободные описания сцен и мелкий текст слабые (для документов Vela). Glint, Vela, Motion — базовые веса.
- **Онлайн-модель.** Зависит от z.ai: нужны интернет, действующий ключ и баланс; ключ хранится в приватных SharedPreferences (не зашифрован отдельным ключом), не попадает в логи; запросы идут на серверы z.ai (передаются текст и, при наличии, фото). Без ключа приложение подсказывает настройки; реальный ответ сервера в автотестах не проверялся.
- **Голос.** Качество и доступность распознавания/озвучки зависят от системных сервисов Android и установленного русского голоса TTS; в офлайн-режиме нужен скачанный языковой пакет. Это не локальная Whisper-модель; `WinVLM Hear 1.0` пока не подключён.
- **WinFoto Mini.** На реальном Android рендер не проверялся; Vulkan/OpenCL не собраны, работает CPU; Nano (Tiny-SD) локальна и на HF не выгружена; при нехватке памяти генерация останавливается с понятной ошибкой. «Нарисуй треугольник/окружность/схему» теперь рисует векторную схему, а не картинку WinFoto — для картинки используйте «нарисуй фото/картину/рисунок …».
- **Кроссворды и схемы.** Качество зависит от того, следует ли модель JSON-инструкции; при неполном JSON блок показывает «Собираю…» до закрытия fences, а при ошибке парсинга кроссворда используется запасной разбор «СЛОВО — подсказка». Схема поддерживает треугольник, окружности/пересечение и прямоугольник; произвольные геометрические построения не поддерживаются.
- **Play.** PIN ограничивает вход, но не шифрует `play_real.json`/`play_decoy.json`; сброса забытого PIN нет; после 5 неверных PIN пауза 15 с сбрасывается выходом с экрана. Основная LLM выгружается; Muse 3B — веса Pulse 2.0.
- **Автообновление.** Только GitHub Releases; ключ подписи и пароли — в `D:\runtime\winai-toolchain\keys`, без резервной копии обновления поверх установленного приложения невозможны. Онлайн-модель приходит с APK, в `models.json` её нет.
- **Лицензии.** Vela и Zenith 2.1 (и архивная 2.0) — Gemma Terms of Use; остальные WinLLM/WinVLM — Apache-2.0 или MIT; WinFoto Mini — CreativeML OpenRAIL-M; WinLLM Orbit — условия z.ai (GLM-5.3-Flash); голос — системные сервисы Android. Датасет 2.0: 17/19 источников, есть NC-лицензии (`camel-ai/*`, `allenai/sciq`) — для коммерческого использования заменить (`dataset/PLAN.md`).
- **Размеры баз** отличаются от целевых меток: Spark 1,7B, Pulse 3,1B, Flare 7,6B, Beam 8,2B, Zenith 9,2B, Lumen 2,2B, Motion 2,2B, Hear 0,8B, WinFoto Mini — UNet ~0,86B.

## Лицензии и благодарности

- [llama.cpp / ggml / libmtmd](https://github.com/ggml-org/llama.cpp) — MIT; вендоренная копия v1.2.0 (`7b923e60af99239b876f33c192b736623ab573cf`).
- [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp) — MIT, ревизия `5498cc0d67b0f95b4ef6004890b18cdbe3678175`; ggml `2d3876d554551d35c06dccc5852be50d5fd2a275`.
- [whisper.cpp](https://github.com/ggerganov/whisper.cpp) — MIT (формат ggml для WinVLM Hear 1.0).
- Шрифты [Source Serif 4](https://github.com/adobe-fonts/source-serif), [Manrope](https://github.com/sharanda/manrope), [JetBrains Mono](https://github.com/JetBrains/JetBrainsMono) — SIL Open Font License 1.1.
- Базовые модели WinLLM и WinVLM: Apache-2.0 (Qwen2.5/Qwen3, SmolVLM-500M, SmolVLM2-2.2B), [Gemma Terms of Use](https://ai.google.dev/gemma/terms) (Gemma 2 9B, Gemma 3 4B), MIT (Whisper large-v3-turbo). WinLLM Orbit использует GLM-5.3-Flash по условиям z.ai.
- WinFoto Mini: DreamShaper 8 LCM (SD 1.5 + LCM LoRA), лицензия CreativeML OpenRAIL-M; архивные SDXL-версии WinFoto — CDLA-Permissive-2.0 и условия апстримов.
- Датасеты — по лицензиям отдельных источников (MIT, Apache-2.0, CC-BY-4.0, CC-BY-SA-3.0, ODC-BY, CC-BY-NC-4.0, CC-BY-NC-3.0); перечень — в локальных материалах `dataset/`.
