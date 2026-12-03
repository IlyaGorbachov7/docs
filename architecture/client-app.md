# client-app — архитектура

Desktop-клиент «Koreanika» (KoreanikaProductDesigner): JavaFX-приложение для проектирования изделий из искусственного камня — спецификации и сметы (табличный конструктор), эскизы с геометрией (эскизный конструктор) и раскрой листов. Клиент авторизуется и синхронизируется с порталом `portal.koreanika.ru` (обновления, новости, обращения, аналитика).

Репозиторий: `projects/client-app/` (submodule корня, remote `github.com:Koreanika/client-app`, ветка `main`).

## Технологии

| Слой | Технология |
|------|-----------|
| Язык / рантайм | Java 17 |
| UI | JavaFX 20.0.2 (controls, fxml, swing-мост) + ~100 FXML-представлений, CSS-темы бренда |
| Сборка | Maven (`pom.xml`), `maven-shade-plugin` → uber-jar в `out/artifacts/KoreanikaProductDesigner_jar/` |
| JSON | json-simple (формат файла проекта) |
| Excel | Apache POI 5.2.3 (прайс-листы материалов, экспорт расценок) |
| HTTP | Apache httpclient5 5.2.1 (+fluent) — портал |
| PDF | OpenPDF 2.0.3 + PDFBox 2.0.24 (смета/спецификация) |
| Логи | SLF4J 2.0.7 → Log4j2 2.24.0, программная инициализация |
| Прочее | Lombok; `lib-utils` (jitpack, обёртки свойств/файлов); Guice 7.0.0 объявлен, **не используется** |

## Точка входа и старт

- `ru.koreanika.utils.MainJFX17` — формальный main-class uber-jar (3 строки, делегирует `Main`): мейн-класс jar не должен наследовать `javafx.application.Application`.
- `ru.koreanika.utils.Main` (`src/main/java/ru/koreanika/utils/Main.java`, ~590 строк) — реальный `Application`. Порядок:

1. `static {}`: загрузка `inner.configuration.properties` (пути конфигурации приложения и логов, sysprops `PATH_CONF_APP`/`PATH_LOGS`) → инициализация логгера `LoggerSlf4JConfiguration` → чтение **внешнего** `updater.properties` из рабочей директории (нет файла — `System.exit(1)`).
2. `start(Stage)`: глобальный `UncaughtExceptionHandler` (лог + алерт + отправка claim на портал) → `ProjectHandler.projectHandlerInit()` (загрузка XLS прайса материалов) → чтение версии из файла `./version` рядом с jar → загрузка шрифтов из внешней папки `resources/fonts/` → `MainWindow` + `MainWindowDecorator`, сцена 1350×800, `StageStyle.TRANSPARENT` → monitoring портала (`PortalStatus`, шаг 10 с) → авторизация (`Authorization` / `LoginWindow`) → после допуска: `UpdateService` (проверка обновления), `BankCurrency` (курс ЦБ), открытие проекта из аргументов/DnD, показ новостей.

Приложение завязано на **текущую рабочую директорию**: `updater.properties`, `version`, `materials_1_2004.xls`, `material_analogs.xls`, `materials_resources/`, `depths_resources/`, `borders_resources/`, `edges_resources/`, `features_resources/` читаются относительными путями от CWD и лежат вне git (в `.gitignore`). Рабочая среда разворачивается установщиком (см. README проекта, раздел «Обновление приложения»).

## Пакеты `ru.koreanika`

| Пакет | Роль |
|-------|------|
| `Common` | Доменные примитивы: `CommonShape` (базовая рисуемая фигура), точки соединения `ConnectPoints`, `RepresentToJson` (контракт сериализации), `Material/` (карточка материала, `Material.java` — крупнейший класс, ~2800 строк; загрузка картинок `CachingImageLoader`), `PlumbingElementForSale/` (чтение XLS прайла сантехники), `MyMath`. |
| `tableDesigner` | **Табличный конструктор** — смета/спецификация без геометрии. `TableDesigner` (UI, ~2100 строк), `Items/` — ~28 типов позиций (бордюр, мойка, подрозетник, поддон, доставка, скидка, пазы, штанги и т.д.), каждый со своим FXML-рядом и окном настроек. |
| `sketchDesigner` | **Эскизный конструктор** — холст с фигурами: `Shapes/` (прямоугольник, круг, ромб, трапеция, треугольник, объединение, столешница), `Features/` (врезки/пазы/штанги/мойки), `Edge/` (кромки, торцевание, `EdgeManager`), `Dimensions/` (размеры), `ShapeManager/` (палитра моделей изделий). |
| `cutDesigner` | **Раскрой листов**: `CutDesigner` (сцена раскладки `CutShape` на листах `Material.MaterialSheet`), `AutoCutter` + `SheetPacker`/`CutShapesPacking` — перебор стратегий упаковки с выбором лучшей (5 компараторов). |
| `PortalClient` | HTTP-клиент портала: `Authorization` (OAuth-подобные токены, `LoginWindow`), `Status` (пинг + pingAlive), `Update` (последняя версия, скачивание архива), `Maintenance` (claim при необработанном исключении), `UserEventHandler` (аналитика действий). |
| `Preferences` | `UserPreferences` — узел `koreanika_designer` в реестре Windows (`java.util.prefs`): accessToken/refreshToken/selectedApp/companyAddress. |
| `service` | Инфраструктура: `ServiceLocator`/`InitialContext` (ручной service locator на строковых ключах), собственный `eventbus/` (шина событий) и `event/`. |
| `utils` | Оболочка окна (`Main`, `MainWindow`, `MainWindowDecorator`, диалоги), персистентность проекта (`ProjectHandler`, `ProjectType`), конфигурация (`InnerConfiguration`, `AppConstants`, `LoggerSlf4JConfiguration`), `MainSettings/`, `MaterialSelectionWindow/`, `currency/`, `News/`, `PrinterHandler/`, `Updater/`, `receipt/` (~97 классов: генерация смет/спецификаций, PDF, зарплата/расценки с XLS-экспортом; шаблоны клиентов Koreanika/Zetta/Promebel). |
| `Exceptions` | Исключения разбора XLS (`ParseXLSFileException`, `ParseRowXLSException`). |

## Сервисы и DI

Фактической DI-системы нет: Guice в `pom.xml` объявлен, но в `src/` не используется (ни одного `createInjector`/`@Inject`). Вместо него:

- `service/ServiceLocator` + `InitialContext` — статический реестр `Map<String,Object>` с 4 сервисами: `EventBus`, `ImageIndex`, `ImageLoader` (`CachingImageLoader`), `ExecutorService` (single-thread).
- ~16 singleton'ов на ручном `getInstance()` (`Authorization`, `PortalStatus`, `UpdateService`, `UserPreferences`, `CutDesigner`, `BankCurrency`, …).
- Ключевые «сервисы» — статические классы с глобальным изменяемым состоянием: `ProjectHandler` (весь текущий проект в `private static JSONObject userProject`), `MainWindow`, `TableDesigner`, `Main`.

## Файл проекта (`.kproj`)

Формат: **ZIP-контейнер с «шифрованием» сдвигом байта** (`+76` при записи, `−76` при чтении, `ProjectHandler` — комментарии `ADD CUSTOM ENCRYPT/DECRYPT`), внутри — entry `mainInfo.json` (+ опционально PNG-снапшот эскиза `receiptManagerSketchImage.png`).

Схема `mainInfo.json` (json-simple, контракт `Common/RepresentToJson`): корневые `info` (даты, имя, геометрия окна), `ProjectSettings` (тип проекта, коэффициенты цен, списки материалов `materialsNewList`, `defaultMaterial`), далее `TableDesigner` **или** `SketchDesigner{elements, unions, dimensions}` + `cutDesigner` — по enum `ProjectType` (`TABLE_TYPE` по умолчанию, `SKETCH_TYPE`).

Открытие (`ProjectHandler.openProject`) — эвристика: обычный ZIP → читать entry; иначе побайтовый decode → ZIP; не ZIP → считать plain JSON («OLD TEXT type»). После парсинга — миграции данных (переименование устаревших названий материалов).

Историческое расширение `.krnkproj` должно конвертироваться в `.kproj`; в `setCurProjectPath` есть подтверждённый баг (условие дописывает `.krnkproj` вместо замены; `replace("\\.krnkproj", …)` ищет литеральные бэкслэши и никогда не срабатывает) — файлы `.krnkproj` корректно не конвертируются.

Прайс-листы материалов (`materials_1_2004.xls`, `material_analogs.xls`) читаются POI при старте; картинки материалов — индекс `materials_resources/image_index.csv.zip` (CSV: `materialId, путьНаСервере, файл`), локальный кеш `materials_resources/cache/`, догрузка с `server.host + ":8080" + /content/...`.

## Конфигурация (три слоя)

1. **`inner.configuration.properties`** (в jar, read-only): каталоги — `~/.koreanika` (конфиг приложения) и `~/.koreanika/logs`.
2. **`updater.properties`** (внешний, в CWD, создаётся/дополняется приложением): `server.host`, коэффициенты цен, `companyAddress`, флаги автосохранения и «больше не спрашивать», параметры обновлений (`appName`, `appPath`, `updateZipFile*`). **Содержит закоммиченные открытые креды портала (`username`/`password`) — см. «Риски».**
3. **`src/test/resources/config.properties`**: только для скриптов сопровождения (заливка/удаление картинок материалов), см. README проекта.

## Портал

Базовый URL — из `updater.properties` (`server.host`), склейка конкатенацией, относительные пути partly в `PortalClient/PortalURI.java`, partly захардкожены. Стили HTTP смешанные: async-клиент (создаётся на каждый запрос, фактически блокируется на `future.get()`; не переиспользуется и не закрывается) и fluent. Сценарии: авторизация (`/auth`, `/me`, `/token`, `/api/refreshToken`), статус (`/api/pingAlive`), обновления (`/api/updatefiles/*`), обращения (`/api/claims/saveClaim`), аналитика (`/api/app/saveCalcActivity`), контент картинок (`:8080/content/...`).

## UI и ресурсы

`src/main/resources/fxmls/` — ~100 FXML (корневые окна + `TableDesigner/TableItems/` ~50 строк/настроек позиций + `CutDesigner/`, `Authorization/`, `MainSettings/`, `MaterialManager/`, `News/`, `ShapeManager/`, `Receipt/`). `fx:controller` используется не везде — контроллеры часто сами делают `FXMLLoader.load(...)` (`getClass().getResource("/fxmls/...")`). Темы бренда — CSS `styles/colors{Koreanika,Zetta,Promebel}.css`; смена бренда зависит от `AppType` (`z|k|km|kmt|pm`, ключ `owner`/`selectedApp`). Шрифты грузятся из внешней папки `resources/fonts/`, не из jar.

## Логирование

SLF4J (`@Slf4j` Lombok) → Log4j2, инициализация **программная** (`LoggerSlf4JConfiguration` вызывается из `static`-блока `Main` до JavaFX-старта): dev-режим (существует `target/classes`) → `log4j2-dev.xml`, иначе `log4j2.xml` из ресурсов. Файловые логи: rolling `${PATH_LOGS}/<дата>/koreanika-<час>.log`, 10 MB; отдельный appender с `TriggerOnDeleteLogFiles` чистит старые логи (2 ч / 2 сут). Root-уровень `warn`, `ru.koreanika` — `info`, шумные пакеты портала/картинок приглушены.

## Сборка и релиз

```bash
mvn clean package          # uber-jar → out/artifacts/KoreanikaProductDesigner_jar/
mvn javafx:jlink           # runtime-образ koreanikaDesignerRuntime (javafx-maven-plugin)
```

Дальше вручную: Launch4j (jar → `koreanika.exe`, манифест на запуск от администратора) → InnoSetup (установщик и пакет обновления) → ZIP `KPD_<version>.zip` → загрузка на `portal.koreanika.ru/appUpdates`. Пошагово — в `projects/client-app/README.md`. Релиз-скрипт подготовки конфигов под пользователя — `src/test/java/ru/koreanika/basic/updateapp/UpdateAppConfigurator.java` (`main()`).

## Тесты

`src/test` — 19 файлов, это преимущественно **операционные скрипты**, а не unit-тесты: заливающая/удаляющая картинки `AssembleImagesRemoteFileTest` (управляется гейторами `config.*.enable=false` — иначе реальная запись на сервер), `UpdateAppConfigurator`, ручные PDF-проверки. Единственный близкий к unit — `ImageIndexTest`, но он падает в чистой копии (зависит от gitignore-нуемого `materials_resources/image_index.csv.zip`). Полноценного тестового покрытия нет.

## Риски и известные проблемы (для будущих правок)

1. **Открытые креды в git**: `updater.properties` содержит `username=admin` и `password=…` от портала. Нужна ротация пароля и удаление ключей из файла и истории.
2. **Дешифровка поверх исходника**: при открытии зашифрованного проекта `openProject` перезаписывает исходный файл уже расшифрованным — открытие необратимо меняет файл на диске.
3. **Глобальное mutable состояние** (`ProjectHandler.userProject`, статические дизайнеры) — любой код зависит от «текущего проекта»; тестирование и параллельные правки затруднены.
4. **Баг расширения `.krnkproj`** (`ProjectHandler.setCurProjectPath`) — см. выше.
5. **Склейка URL портала**: картинкозагрузчик приклеивает `:8080` к `server.host`, уже содержащему схему → `http://host:8080:8080`-подобные битые адреса возможны при изменении формата `server.host`; легаси-ключ `host=` (голый IP:порт) всё ещё в конфиге.
6. **HTTP-клиент на каждый запрос**, без `close()` — утечка соединений при длительной работе.
7. Мёртвый код: `KoreanikaAppLocalConfiguration`, `UpdaterConfiguration` (нет ссылок), зависимость Guice, переменная `logback.version`.
8. `config-logger-dev.xml` в корне репо — артефакт старого имени; актуально `log4j2-dev.xml` в ресурсах (сам `config-logger-dev.xml` в `.gitignore`).
