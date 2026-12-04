# Runbook: локальный запуск client-app

Поднять `projects/client-app` на своей машине и увидеть рабочее окно. Время — зависит от того, есть ли уже развёрнутая рабочая среда (прайсы и ресурсы); её нет в git.

## 0. Предусловия

- **Windows.** Клиент пишет настройки в реестр (`java.util.prefs`, узел `koreanika_designer`), а релизная цепочка собрана под Windows. На Linux/macOS запуск не проверялся.
- **JDK 17.** В `pom.xml` стоит `maven.compiler.version = 17`, `release = 17`; JavaFX 20.0.2.
- **Maven 3.8+.** Если `mvn` не в PATH, подходит поставка из IntelliJ, например:
  `"C:\Program Files\JetBrains\IntelliJ IDEA 2026.2.3\plugins\maven-plugin\lib\maven3\bin\mvn.cmd"`.
- **Git с submodule'ами.**

## 1. Клонировать workspace

Команды — из корня `agent-root-project`, а не из папки проекта: агент и сборка рассчитывают на общую структуру.

```bash
git clone <remote корня> agent-root-project
cd agent-root-project
git submodule update --init --recursive
```

Проверка: `projects/client-app/pom.xml` и `docs/architecture/client-app.md` существуют и непустые.

## 2. Развернуть рабочую среду

Приложение читает из **текущей рабочей директории** (это корень `projects/client-app`) файлы, которых нет в git:

| Что | Зачем | Что будет, если нет |
|---|---|---|
| `updater.properties` | адрес портала, коэффициенты цен, автосохранение | старт прерывается сразу: `log.error("NO updater.properties FILE!!!")` и `System.exit(1)` |
| `materials_1_2004.xls` | прайс-лист материалов | бросается `ParseXLSFileException`; ошибка показывается алертом после авторизации |
| `material_analogs.xls` | аналоги материалов | аналогов нет, окна выбора показывают пусто |
| `version` | версия приложения | версия считается `*dev version`, и клиент всегда видит «доступно обновление» |
| `materials_resources/` (в т. ч. `image_index.csv.zip`) | картинки материалов | картинок нет, `ImageIndex` = `null` |
| `depths_resources/`, `borders_resources/`, `edges_resources/`, `features_resources/` | каталоги толщин, бордюров, кромок, фич | соответствующие списки пустые |
| `resources/fonts/` | шрифты PDF (`MinionPro-Regular`, `OpenSans-Regular`, `OpenSans-Bold`) | текст в документах подменяется системным шрифтом |

Где взять: скопировать из каталога установленного приложения на машине, где клиент уже работает, либо попросить у владельца прайс-листа. Это тот же набор, который ставит InnoSetup-пакет.

Минимальный `updater.properties` можно создать пустым — приложение само допишет значения по умолчанию при старте:

```powershell
cd projects\client-app
New-Item -ItemType File -Name updater.properties
```

После первого запуска проверьте `server.host` (по умолчанию `portal.koreanika.ru`). Логин и пароль в файл вписывать не нужно: текущий код их оттуда не читает, учётные данные вводятся в окне входа и обмениваются на токены.

## 3. Собрать

```bash
mvn clean package     # uber-jar → out/artifacts/KoreanikaProductDesigner_jar/
```

Быстрая проверка, что код компилируется: `mvn compile`.

> Не запускайте `mvn test` без разбора. `src/test` — это операционные скрипты сопровождения: `AssembleImagesRemoteFileTest` при включённых гейторах реально загружает или удаляет файлы на сервере. Перед любым прогоном убедитесь, что в `src/test/resources/config.properties` стоит `config.upload.test.enable=false` и `config.deleting-img.test.enable=false`.

## 4. Запустить

### Вариант А — из IDE (обычный путь разработки)

1. Run Configuration типа Application.
2. Main class: `ru.koreanika.utils.Main`.
3. Working directory: **`projects/client-app`** — от неё зависят все файлы из шага 2.
4. Опционально Program arguments: полный путь к `.kproj` — проект откроется сразу после входа (в dev-среде так проверяют конкретный файл).
5. JDK: 17, с JavaFX на module path (зависимости `javafx-*` подтягиваются Maven'ом).

### Вариант Б — из собранного jar

```powershell
cd projects\client-app
java -jar out\artifacts\KoreanikaProductDesigner_jar\KoreanikaProductDesigner-1.0-SNAPSHOT.jar
```

В jar главный класс — `ru.koreanika.utils.MainJFX17`, тонкая обёртка над `Main`. Рабочая директория всё равно должна быть корнем проекта.

## 5. Проверить, что запустилось

Ожидаемый порядок событий:

1. Появилось окно 1350×800 без системного заголовка (оболочка рисует сама).
2. `~/.koreanika/logs/<дата>/koreanika-<час>.log` пополняется; в dev-режиме применяется `log4j2-dev.xml` (проверка — наличие `target/classes`).
3. Показалось окно входа. Ввелись корректно — окно закрылось, в оболочке видно `<login>/<код бренда>`.
4. Если портал недоступен, окно входа остаётся, а через секунду появляется повторно.
5. Создайте или откройте проект, сохраните — должно быть сообщение «Проект сохранен», файл `.kproj` появляется по выбранному пути.

## 6. Типовые сбои

| Симптом | Причина | Что делать |
|---|---|---|
| Приложение закрылось без окна | нет `updater.properties` в CWD | шаг 2, создать файл |
| Алерт с текстом про материалы после входа | битый или несовместимый `materials_1_2004.xls` | взять актуальный прайс; смотреть stack trace в логе, колонки разбираются `ProjectHandler.fillMaterialsList` |
| «Неизвестный тип файла!!!» | открывают файл не `.kproj`/`.krnkproj` | проверить расширение; конверсия `.krnkproj` в текущем коде не работает |
| «Проект поврежден!» | в `mainInfo.json` нет ожидаемого поля | открыть резервную копию; не править схему без ADR |
| Нет картинок материалов | нет `materials_resources/image_index.csv.zip` или не отвечает `server.host:8080` | проверить индекс и доступность портала |
| Не открывается логин | портал недоступен: `GET /` и `/api/pingAlive` падают 3 раза подряд | проверить `server.host`, сеть, часы (токены — JWT с `exp`) |
| Настройка не сохранилась после перезапуска | `Main.saveProperties()` перезаписывает весь файл сразу | правьте `updater.properties` при закрытом приложении или через окно настроек |

## 7. Откатить изменения

Локальный запуск ничего не пишет вне:

- `projects/client-app/` — `target/`, `out/` (в `.gitignore`), `updater.properties` (в git с тестовыми значениями — не коммить свои правки);
- `%APPDATA%`-профиль реестра: узел `koreanika_designer` (токены, бренд, адрес компании);
- `~/.koreanika/` — конфиг и логи.

Полностью убрать следы: удалить `target/` и `out/`, очистить узел реестра `koreanika_designer`, удалить `~/.koreanika/`.

## 8. Что дальше

- Архитектура и границы: [../architecture/overview.md](../architecture/overview.md), [../architecture/client-app.md](../architecture/client-app.md).
- Поведение формата `.kproj` и цен: `../../openspec/specs/client-app/`.
- Сборка установщика и выкладка обновления: `projects/client-app/README.md` (runbook `release.md` ещё не написан).
