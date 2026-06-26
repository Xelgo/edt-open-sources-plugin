# EDT Open Sources

Плагин для 1C:EDT, который добавляет команду **Открыть исходники** в контекстное меню
навигатора конфигурации EDT.

Команда помогает быстро перейти от объекта метаданных в навигаторе конфигурации к его файлам в
обычном **Project Explorer**. Это удобно, когда нужно посмотреть физическую структуру проекта,
открыть соседние файлы объекта, найти XML-исходники формы или быстро перейти к папке объекта без
ручного поиска по дереву `src`.

## Что делает плагин

- Добавляет команду **Открыть исходники** в контекстное меню объектов навигатора конфигурации EDT.
- По выбранному объекту EDT ищет соответствующий ресурс Eclipse workspace через `IResourceLookup`.
- Открывает **Project Explorer** и выделяет найденную папку или файл исходников.
- Если выбран файл объекта метаданных, показывает его родительскую папку, чтобы сразу были видны
  связанные файлы объекта.
- Для форм метаданных старается открыть именно папку конкретной формы, например
  `src/Documents/Document/Forms/ObjectForm`, а не только общий файл или папку владельца.
- Если для выбранного элемента исходники найти не удалось, показывает информационное сообщение.

## Целевая платформа

- Проверено с `1C:EDT 2025.2.6.4`
- Репозиторий целевой платформы EDT: `https://edt.1c.ru/downloads/releases/ruby/2025.2/`
- Базовый репозиторий Eclipse: `https://download.eclipse.org/releases/2023-12/`
- Target definition: `targets/default/default.target`

## Проекты

- `bundles/ru.xelgo.edt.opensources.ui` - UI-плагин с командой контекстного меню.
- `features/ru.xelgo.edt.opensources.feature` - устанавливаемая feature.
- `repositories/ru.xelgo.edt.opensources.repository` - p2 update site.
- `targets/default/default.target` - target platform для EDT 2025.2.

## Сборка

Требования:

- JDK 17
- Maven 3.9.4+

Собрать p2 update site:

```powershell
mvn package -DskipTests
```

Архив update site будет создан здесь:

```text
repositories/ru.xelgo.edt.opensources.repository/target/ru.xelgo.edt.opensources.repository.zip
```

## Установка

В 1C:EDT:

1. Откройте `Help -> Install New Software...`.
2. Нажмите `Add...`.
3. Укажите update site:

   ```text
   https://xelgo.github.io/edt-open-sources-plugin/
   ```

4. Установите `EDT Open Sources`.
5. Перезапустите EDT.

Команда появится в контекстном меню навигатора конфигурации. Ей также можно назначить горячую
клавишу в `Window -> Preferences -> General -> Keys`.

Также можно установить плагин из ZIP-архива после сборки проекта:

```text
repositories/ru.xelgo.edt.opensources.repository/target/ru.xelgo.edt.opensources.repository.zip
```

## Публикация на Infostart

[![Infostart](https://infostart.ru/bitrix/templates/sandbox_empty/assets/tpl/abo/img/logo.svg)](https://infostart.ru/1c/articles/2724058/)

- Статья: [EDT Extension Tweaks: плагины, контекст расширений и гибкая доработка 1C:EDT](https://infostart.ru/1c/articles/2724058/)
