<p align="center">
  <img src="assets/banner.png" alt="NoRT Launcher" width="100%">
</p>

<p align="center">
  <a href="https://github.com/GraZZLok/nort-launcher/releases/latest/download/NoRT_Launcher_Setup.exe"><img src="assets/download_en.png" alt="Download NoRT Launcher" width="300"></a>
  &nbsp;
  <a href="https://github.com/GraZZLok/nort-launcher/releases/latest/download/NoRT_Launcher_Setup.exe"><img src="assets/download_ru.png" alt="Скачать NoRT Launcher" width="300"></a>
</p>

<p align="center">
  <a href="https://github.com/GraZZLok/nort-launcher/releases/latest"><img src="https://img.shields.io/github/v/release/GraZZLok/nort-launcher?label=version&color=c43a1c" alt="version"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2d2420" alt="Windows 10/11">
  <img src="https://img.shields.io/badge/GPU-GTX%2010xx%20%2F%2016xx-d6783c" alt="GPU">
  <a href="https://github.com/GraZZLok/nort-launcher/releases"><img src="https://img.shields.io/github/downloads/GraZZLok/nort-launcher/total?color=2d2420" alt="downloads"></a>
</p>

<p align="center">
  <img src="assets/screenshot_en.png" alt="NoRT Launcher window" width="310">
  &nbsp;
  <img src="assets/screenshot_ru.png" alt="Окно NoRT Launcher" width="310">
</p>

<p align="center"><a href="#english">English</a> · <a href="#русский">Русский</a></p>

---

## English

**NoRT Launcher** starts **DOOM: The Dark Ages** on graphics cards that have no hardware ray tracing, such as the GTX 1050 Ti, GTX 1060/1070/1080 and GTX 16xx. The game normally refuses to run on them.


### What it does
- **Emulates ray tracing** on regular compute shaders through its own Vulkan layer, or turns RT off entirely for more fps.
- **Emulates FP16** math on cards without fast half precision.
- **Saves video memory** on 4 GB cards: smaller texture cache, lower render resolution, a list of programs that eat VRAM.
- **Fixes FSR frame generation**: the game shows copies of frames instead of generated ones; the launcher corrects this. Works on older game versions with the `amd-ffx` folder; support for the latest version is in progress.
- **Reports and updates**: optional reports to the developer; the Update button downloads the new version and checks its checksums.
- **Two languages**: English and Russian, switched in the window.

### Results
GTX 1050 Ti 4 GB + i5-9400, low settings:
- around **35–40 fps** in gameplay;
- around **60 fps** with FSR frame generation turned on in the game menu.

### Install
1. Click **Download** above and run `NoRT_Launcher_Setup.exe`. Administrator rights are not needed.
2. If Windows SmartScreen warns about an unknown publisher, click **More info → Run anyway**. The installer is not code-signed.
3. Start **NoRT Launcher**, check the game folder and press **PLAY**.

**Do not run the launcher or the game as administrator**: Windows then ignores the Vulkan layer.

### Tips
- For more fps, open the game menu: **Settings → Video → Upscaling: FSR, FSR Balanced, FSR Frame Generation: On**.
- Close Discord, browsers and overlays before playing. They take video memory that a 4 GB card needs.
- Something wrong? Tick **Send a report to the developer after playing** (off by default) and play once more. Logs, game settings and PC info, with no personal files, reach the developer automatically. A copy of the zip stays in the `reports` folder: you can also attach it to an [issue](https://github.com/GraZZLok/nort-launcher/issues).

---

## Русский

**NoRT Launcher** запускает **DOOM: The Dark Ages** на видеокартах без аппаратной трассировки лучей: GTX 1050 Ti, GTX 1060/1070/1080, GTX 16xx. Обычно игра на них не запускается.


### Что умеет
- **Эмулирует трассировку лучей** на обычных вычислительных шейдерах через собственный Vulkan-слой. Или полностью отключает RT ради fps.
- **Эмулирует FP16** на картах без быстрых вычислений половинной точности.
- **Экономит видеопамять** на картах с 4 ГБ: меньше кэш текстур, ниже разрешение рендера, показывает программы, которые занимают видеопамять.
- **Исправляет генерацию кадров FSR**: игра вместо промежуточных кадров показывает копии, лаунчер это чинит. Работает на старых версиях игры с папкой `amd-ffx`, поддержка свежей версии в работе.
- **Отчёты и обновления**: отчёт разработчику по желанию; кнопка «Обновить» скачивает новую версию и проверяет контрольные суммы.
- **Два языка**: русский и английский, переключаются в окне.

### Результаты
GTX 1050 Ti 4 ГБ + i5-9400, низкие настройки:
- около **35–40 fps** в геймплее;
- около **60 fps** с генерацией кадров FSR, включённой в меню игры.

### Установка
1. Нажмите **Скачать** вверху и запустите `NoRT_Launcher_Setup.exe`. Права администратора не нужны.
2. Если Windows SmartScreen предупредит о неизвестном издателе, нажмите **Подробнее → Выполнить в любом случае**. У установщика нет цифровой подписи.
3. Запустите **NoRT Launcher**, проверьте папку игры и нажмите **ИГРАТЬ**.

**Не запускайте лаунчер и игру от имени администратора**: тогда Windows не подключает Vulkan-слой.

### Советы
- Для прибавки fps в меню игры: **Параметры → Изображение → Метод масштабирования: FSR, FSR Баланс, Создание кадров FSR: Вкл**.
- Перед игрой закройте Discord, браузеры и оверлеи. Они занимают видеопамять, которой на 4 ГБ и так мало.
- Что-то не так? Поставьте галочку **«Отправлять отчёт разработчику после игры»** (по умолчанию выключена) и поиграйте ещё раз. Логи, настройки игры и сведения о ПК без личных файлов дойдут до разработчика сами. Копия zip остаётся в папке `reports`, её можно приложить и к [обращению](https://github.com/GraZZLok/nort-launcher/issues).

---

<sub>Author: **GraZZLok** · © 2026. Unofficial tool, not affiliated with id Software, Bethesda or ZeniMax Media. DOOM is a trademark of ZeniMax Media. You need your own copy of the game.</sub>
