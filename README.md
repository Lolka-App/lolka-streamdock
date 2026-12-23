# Lolka X для Stream Dock

Плагин выводит управление Lolka X на кнопки и регуляторы Stream Dock от Ajazz и Mirabox: микрофон, звук, рация, камера,
трансляция, голосовые и текстовые каналы, звуковая панель, статус, громкость и режим голоса. Нужно приложение Stream Dock
3.10.191 и новее, Windows или macOS.

## Установка

1. Скачай файл [`com.lolka.streamdock.lolkax.sdPlugin`](https://github.com/Lolka-App/lolka-streamdock/releases/latest/download/com.lolka.streamdock.lolkax.sdPlugin).
2. Дважды щёлкни по нему и подтверди установку в приложении Stream Dock.
3. Если приложение не открывает файл, установи вручную. Это ZIP-архив: переименуй файл так, чтобы он оканчивался на
   `.zip`, и распакуй. Папку `com.lolka.streamdock.lolkax.sdPlugin` (в ней сразу лежит `manifest.json`) положи в
   папку плагинов и перезапусти приложение Stream Dock:
   - Windows: `%APPDATA%\HotSpot\StreamDock\plugins\`;
   - macOS: `~/Library/Application Support/HotSpot/StreamDock/plugins/`.
4. Найди категорию «Lolka X» в списке действий и перетащи нужные действия на кнопки и регуляторы.
5. Запусти Lolka X и нажми «Разрешить» в окне, которое появится.

Если кнопки серые, открой настройки действия: сверху написано, что не так (Lolka X не запущена, нужно разрешение,
нужно обновить Lolka X или плагин), и есть кнопки «Запустить Lolka X» и «Попробовать снова».

## Исходники

Плагины для Stream Dock и Stream Deck собираются из одного кода:
[Lolka-App/lolka-streamdeck](https://github.com/Lolka-App/lolka-streamdeck). Там же лицензия (MIT) и уведомления о
сторонних компонентах. Логотип и название Lolka под лицензию не попадают.
