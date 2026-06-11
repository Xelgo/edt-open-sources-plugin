# EDT Open Sources

Plugin for 1C:EDT 2025.2 that adds the **Открыть исходники** command to the EDT configuration navigator context menu.

The command resolves the selected EDT model object to an Eclipse workspace resource through `IResourceLookup`, then reveals the resource folder inside the EDT navigator.

## Local Environment

- Tested API classpath: `1C:EDT 2025.2.6.4`
- EDT installation: `C:/Users/Xelgo/AppData/Local/1C/1cedtstart/installations/1C_EDT 2025.2/1cedt`
- EDT bundle pool: `C:/Users/Xelgo/.p2/pool`
- Development IDE: `Eclipse для разработки плагинов 1C_EDT 2023-12`

## Projects

- `bundles/ru.xelgo.edt.opensources.ui` - UI plugin with the context menu command.
- `features/ru.xelgo.edt.opensources.feature` - installable feature.
- `repositories/ru.xelgo.edt.opensources.repository` - p2 update site.
- `targets/default/default.target` - target platform for EDT 2025.2.

## First Check

The Java sources compile against the installed EDT 2025.2.6.4 `bundles.info` classpath.

Full Tycho build still requires Maven 3.9.4+ to be installed or added to PATH.
