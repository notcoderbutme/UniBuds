# UniBuds

A Windows tray player with Bluetooth battery alerts. Click the tray icon to see what’s playing, skip a track or check both earbuds.

## [Download UniBuds.exe · Windows 11 x64](https://github.com/notcoderbutme/UniBuds/releases/latest/download/UniBuds.exe)

[Скачать для Windows](https://github.com/notcoderbutme/UniBuds/releases/latest/download/UniBuds.exe) · [Release notes](https://github.com/notcoderbutme/UniBuds/releases/latest) · [Инструкция на русском](#быстрый-запуск)

Open **UniBuds.exe** to start. No installer is required. The executable is unsigned.

## Mini player

<img src="preview.png" width="380" alt="Playing a demo track with separate left and right earbud battery levels"> <img src="screenshots/volume.png" width="380" alt="Volume overlay on the cover while scrolling over the player">

| Control | Action |
| --- | --- |
| Click the tray icon | Open the player in the bottom-right corner |
| Click the small button on the cover | Choose a music service |
| Click the cover | Open the selected service in your default browser |
| Drag or click the timeline | Seek within the track |
| Scroll over the player | Adjust Windows output volume |
| Click the language button | Choose English, Русский, Deutsch, Español or Français |
| Right-click the tray icon | Manage battery alerts, game mode and start at sign-in |

Artwork, playback buttons and seeking depend on the active Windows media session.

## Music services

<img src="screenshots/services.png" width="245" alt="Music service menu with automatic detection, seven services and a custom link">

**Automatic** follows the playing Windows media session. In a supported browser, UniBuds can recognize a service from a visible window title. If a background tab hides the service name, UniBuds keeps the last match. The initial fallback is YouTube Music.

Click the small button on the cover or right-click the tray icon and choose **Music service**. Pick YouTube Music, Spotify, Yandex Music, Apple Music, VK Music, SoundCloud, Deezer or a custom HTTPS link. A manual choice stays selected until you change it. Playback buttons still control the active player.

The app keeps your service preference, last match and any selected custom link locally. It does not store song titles or window captions. Use a public link without credentials or access tokens.

## Battery alerts

<img src="screenshots/connected.png" width="252" alt="Connected with left at 90% and right at 100%"> <img src="screenshots/low.png" width="252" alt="Low battery warning at 20%"> <img src="screenshots/disconnected.png" width="252" alt="Last known readings after disconnecting">

UniBuds follows your active Bluetooth audio output. Notifications close after five seconds, or immediately when you click **OK**. Game mode hides automatic alerts during detected full-screen games.

Separate earbud and case readings depend on the headset. When available, the case level appears in the tray menu. Some models provide a single Windows reading or no battery information. Screenshots use demo data.

## Быстрый запуск

<img src="screenshots/player-ru.png" width="380" alt="Мини-плеер UniBuds на русском с перемоткой и зарядом обоих наушников">

1. Скачай и открой **UniBuds.exe**. Для обновления сначала закрой старую версию через меню значка в трее и замени файл.
2. Подключи наушники по Bluetooth. Если подключено несколько комплектов, выбери нужный для вывода звука в Windows.
3. Нажми на значок UniBuds рядом с часами. Если его не видно, раскрой скрытые значки. В правом верхнем углу плеера выбери **RU**.

Нажми маленькую кнопку в углу обложки или выбери **Музыкальный сервис** в меню значка в трее. Нажатие на саму обложку откроет выбранный сервис в браузере по умолчанию. Чтобы перемотать трек, нажми на шкалу или перетащи ползунок. Колесо мыши над плеером меняет громкость Windows.

<img src="screenshots/services-ru.png" width="245" alt="Выбор музыкального сервиса и автоматическое определение">

В режиме **Автоматически** UniBuds использует данные плеера Windows и заголовок видимого окна браузера. Если сервис распознать не удалось, сохраняется последний найденный вариант. До первого распознавания открывается YouTube Music. Выбор вручную остаётся в силе до следующего изменения. Кнопки воспроизведения продолжают управлять активным плеером.

Настройки и своя HTTPS-ссылка сохраняются на этом компьютере. Используй публичную ссылку без паролей и ключей доступа. Названия треков и заголовки окон в файл не записываются.

Раздельный заряд наушников и заряд кейса доступны, если устройство их передаёт. Процент кейса можно посмотреть в меню значка. После отключения остаются последние известные показания. На снимках показаны демонстрационные данные.

Для автозапуска сначала положи файл в постоянную папку, затем нажми правой кнопкой на значок и выбери **Запускать при входе в Windows**.
