# idea-themes

Темы для IntelliJ IDEA и других IDE на платформе IntelliJ. Каждая тема — отдельный Gradle-сабмодуль и отдельный плагин.

Сейчас в репозитории одна тема:

- [`celestial-islands`](celestial-islands) — Celestial Islands, тёмный reskin Islands Dark

Каталог [`orig/`](orig/) хранит исходную тему Celestial и в сборку не входит.

## Требования

- JDK 17 или новее
- IDE 2025.3 или новее (`since-build` 253): темы наследуются от Islands Dark
- Для локальной сборки Gradle ставить не нужно: в корне есть wrapper

## Сборка

Из корня репозитория:

```bash
./gradlew :celestial-islands:buildPlugin
```

Готовый архив появится здесь:

```text
celestial-islands/build/distributions/*.zip
```

Собрать все темы сразу:

```bash
./gradlew buildPlugin
```

## Запуск в песочнице

```bash
./gradlew :celestial-islands:runIde
```

Откроется отдельная IDE с уже подключённым плагином. Тему можно выбрать в Settings | Appearance & Behavior | Appearance.

## Установка в свою IDE

1. Соберите ZIP командой выше.
2. Откройте Settings | Plugins.
3. Нажмите шестерёнку и выберите Install Plugin from Disk...
4. Укажите ZIP из `celestial-islands/build/distributions/`.
5. Перезапустите IDE и включите тему в Settings | Appearance & Behavior | Appearance.

## Как добавить ещё одну тему

1. Создайте каталог сабмодуля, например `my-theme/`.
2. Положите ресурсы в `my-theme/src/main/resources/`:
   - `META-INF/plugin.xml`
   - `META-INF/pluginIcon.svg`
   - `theme/*.theme.json`
   - editor scheme `*.xml`, если он нужен
3. Скопируйте [`celestial-islands/build.gradle.kts`](celestial-islands/build.gradle.kts) в новый сабмодуль.
4. Добавьте модуль в [`settings.gradle.kts`](settings.gradle.kts):

```kotlin
include("celestial-islands")
include("my-theme")
```

5. Соберите плагин:

```bash
./gradlew :my-theme:buildPlugin
```

Общие версии платформы и `since-build` задаются в [`gradle.properties`](gradle.properties).
