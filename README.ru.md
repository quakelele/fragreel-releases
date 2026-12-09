<p align="center"><a href="https://github.com/quakelele/fragreel-releases"><img src="media/fragreel-hero.webp" alt="FragReel by Quakelele" width="1200"></a></p>

<p align="center"><a href="README.md">English</a> · <a href="README.ru.md">Русский</a></p>

<h1 align="center">PLAY. CAPTURE. CREATE.</h1>

<p align="center">Студия для хайлайтов CS2, записи экрана и монтажа клипов на Windows.</p>

<p align="center">
  <a href="https://github.com/quakelele/fragreel-releases/releases/latest/download/FragReel-Setup.exe"><img src="media/download-windows.webp" alt="Download for Windows" width="240"></a>
</p>

<p align="center">
  <a href="https://github.com/quakelele/fragreel-releases/releases/latest"><img src="https://img.shields.io/github/v/release/quakelele/fragreel-releases?label=Release&amp;color=FF8A24" alt="Latest release"></a>
  <a href="https://github.com/quakelele/fragreel-releases/releases"><img src="https://img.shields.io/github/downloads/quakelele/fragreel-releases/total?label=Downloads&amp;color=FF8A24" alt="GitHub release downloads"></a>
  <img src="https://img.shields.io/badge/Windows-x64-34373B" alt="Windows x64">
</p>

<p align="center"><img src="media/highlight-studio.webp" alt="Обработка демо в FragReel" width="1200"></p>

## Возможности

- **Highlight Studio** — Находите серии убийств в локальных демозаписях CS2, выбирайте игрока и записывайте выбранные моменты в MP4.
- **Screen Recorder** — Записывайте игру, окно или монитор со звуком источника и микрофоном по выбору.
- **Video Editor** — Обрезайте и расставляйте клипы, настраивайте кадрирование, цвет и звук, затем экспортируйте в MP4.
- **Movie Maker Studio · Premium** — Выбирайте ракурсы камеры, меняйте ник игрока в киллфиде и экспортируйте пакеты с отдельными проходами HLAE.
- **Instant Replay · Premium** — Сохраняйте последние секунды видео со звуком глобальной горячей клавишей. После сохранения буфер продолжает работать.

## Галерея

| Запись экрана | Видеоредактор |
| --- | --- |
| [<img src="media/screen-recorder.webp" alt="Запись экрана и Instant Replay" width="580">](media/screen-recorder.webp) | [<img src="media/video-editor.webp" alt="Таймлайн видеоредактора" width="580">](media/video-editor.webp) |

<p align="center"><a href="media/movie-maker.webp"><img src="media/movie-maker.webp" alt="Movie Maker Studio" width="1000"></a></p>

## Free / Premium

В FragReel Free можно найти или записать момент, смонтировать клип и сохранить готовый MP4.

| Возможность | Free | Premium |
| --- | :---: | :---: |
| Найти хайлайты в локальной демозаписи CS2 и выбрать игрока | ✓ | ✓ |
| Записать выбранные хайлайты или все убийства в MP4 | ✓ | ✓ |
| Настроить разрешение, FPS, FOV и длительность киллфида при экспорте демо | ✓ | ✓ |
| Записать окно или монитор со звуком и микрофоном по выбору | ✓ | ✓ |
| Обрезать по времени, разрезать и переставлять клипы на таймлайне | ✓ | ✓ |
| Обрезать края кадра мышью | ✓ | ✓ |
| Настроить цвет и громкость клипа | ✓ | ✓ |
| Экспортировать MP4 с одним из трёх режимов сжатия | ✓ | ✓ |
| Расширенный экспорт демо (ракурсы, ослабление флешки и объединение клипов) | — | ✓ |
| Movie Maker Studio и проходы HLAE | — | ✓ |
| Instant Replay | — | ✓ |

## Быстрый старт

1. Скачайте и запустите `FragReel-Setup.exe`.
2. Откройте локальную запись CS2 `.dem` в разделе «Обработка демо» или выберите источник в разделе «Запись экрана».
3. Добавьте клипы в видеоредактор и экспортируйте готовый монтаж в MP4.

## Системные требования

- 64-разрядная Windows. Для записи экрана нужна поддержка Windows Graphics Capture.
- Для записи хайлайтов из демо установите Counter-Strike 2 и войдите в Steam.
- Доступность аппаратных энкодеров зависит от видеокарты и драйвера. FragReel показывает энкодеры, прошедшие локальную проверку.

## Активация лицензии

Откройте **«Лицензия и активация»**, скопируйте ID устройства для получения лицензии и импортируйте выданный файл `.lic` в том же окне. Доступные функции зависят от лицензии.

## Обновления и проверка SHA-256

Откройте **«О приложении» → «Проверить обновления»**, чтобы загрузить и установить свежую версию из FragReel.

Для проверки скачанного вручную установщика откройте PowerShell в папке загрузок:

```powershell
Get-FileHash .\FragReel-Setup.exe -Algorithm SHA256
```

Сверьте результат с файлом `SHA256SUMS.txt` из того же релиза.

## Релизы и поддержка

[История релизов](https://github.com/quakelele/fragreel-releases/releases) · [Сообщить о проблеме](https://github.com/quakelele/fragreel-releases/issues)

---

<p align="center"><img src="media/fragreel-mark.webp" alt="FragReel" width="46"><br><strong>FragReel by Quakelele</strong></p>
