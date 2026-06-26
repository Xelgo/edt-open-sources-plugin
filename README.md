# EDT Open Sources

Plugin for 1C:EDT 2025.2 that adds the **Открыть исходники** command to the EDT configuration navigator context menu.

The command resolves the selected EDT model object to an Eclipse workspace resource through `IResourceLookup`, then reveals the source folder in Project Explorer. For metadata object forms, it opens the specific form folder, for example `src/Documents/Document/Forms/ObjectForm`.

## Target Platform

- Tested with: `1C:EDT 2025.2.6.4`
- EDT target platform repository: `https://edt.1c.ru/downloads/releases/ruby/2025.2/`
- Eclipse base repository: `https://download.eclipse.org/releases/2023-12/`
- Target definition: `targets/default/default.target`

## Projects

- `bundles/ru.xelgo.edt.opensources.ui` - UI plugin with the context menu command.
- `features/ru.xelgo.edt.opensources.feature` - installable feature.
- `repositories/ru.xelgo.edt.opensources.repository` - p2 update site.
- `targets/default/default.target` - target platform for EDT 2025.2.

## Build

Requirements:

- JDK 17
- Maven 3.9.4+

Build the p2 update site:

```powershell
mvn package -DskipTests
```

The installable update site archive is created at:

```text
repositories/ru.xelgo.edt.opensources.repository/target/ru.xelgo.edt.opensources.repository.zip
```

## Install

In 1C:EDT:

1. Open `Help -> Install New Software...`.
2. Click `Add...`.
3. Use this update site URL:

   ```text
   https://xelgo.github.io/edt-open-sources-plugin/
   ```

4. Install `EDT Open Sources`.
5. Restart EDT.

The command appears in the configuration navigator context menu and can also be assigned a keyboard shortcut in `Window -> Preferences -> General -> Keys`.

You can also install from the generated ZIP archive:

```text
repositories/ru.xelgo.edt.opensources.repository/target/ru.xelgo.edt.opensources.repository.zip
```

## Публикация на Infostart

[![Infostart](https://infostart.ru/bitrix/templates/sandbox_empty/assets/tpl/abo/img/logo.svg)](https://infostart.ru/1c/articles/2724058/)

- Статья: [EDT Extension Tweaks: плагины, контекст расширений и гибкая доработка 1C:EDT](https://infostart.ru/1c/articles/2724058/)
