<div align="center">

<img src="icon.png" width="120" alt="VoxDeck logo">

# VoxDeck

**Free soundpad with a built-in virtual mic mixer. No subscriptions, no ads.**

[English](#english) · [Русский](#русский)

</div>

---

## English

VoxDeck mixes your microphone with sound effects and sends the result to a virtual
microphone, so people in Discord, games, or OBS hear both your voice and your sounds.

### Features

- 🎵 Add files or whole folders (drag & drop supported)
- 🎙 Microphone selection and mixing with sounds
- 🔊 Separate volume for the virtual mic, headphones, and microphone, plus per-sound volume
- ⌨️ Global hotkeys for every sound and for "Stop all" — work in fullscreen games
- 🖱 Mouse buttons (middle, Mouse 4, Mouse 5) can be used as hotkeys
- 🛡 Administrator mode: "Restart as administrator" button + "Always start as administrator" option
- 🎧 Headphone monitoring, so you hear what you play
- 🔍 Search through your sounds
- 🌐 English / Russian interface (switch on the fly)
- 💾 Settings are saved automatically
- Formats: WAV, MP3, OGG, FLAC, AIFF, OPUS

### Screenshot

<!-- Add a screenshot: drag the image into the GitHub editor, or put it in the repo -->
![VoxDeck](screenshot.png)

### Installation

**Option 1: ready-made exe (Windows)**
Download `VoxDeck.exe` from the [Releases](../../releases) page and run it.

**Option 2: from source**
```bash
git clone https://github.com/GeRDoLu/VoxDeck.git
cd VoxDeck
pip install -r requirements.txt
python voxdeck.py
```

Requirements: Windows 10/11, Python 3.10+

### Setup

A program cannot create a real microphone device by itself (that needs a signed kernel driver),
so VoxDeck outputs to a virtual audio cable:

1. Install the free [VB-Cable](https://vb-audio.com/Cable/) and reboot.
2. In VoxDeck choose:
   - **Microphone**: your real mic
   - **Virtual microphone (output)**: `CABLE Input`
   - **Headphones**: your headphones or speakers
3. In Discord / game / OBS choose **`CABLE Output`** as the microphone.

**Without a driver:** choose your headphones as the output and use Windows **Stereo Mix**
as the microphone (it must be enabled in `mmsys.cpl` → Recording). Not all sound cards support it.

### Hotkeys in games

VoxDeck 1.1.0 uses key polling without hooks, so hotkeys work in fullscreen games like GTA 5 RP / RAGE MP.

1. If the game or launcher runs as administrator, run VoxDeck as administrator too.
   Use the button in the app or enable "Always start as administrator".
2. Don't bind bare letters like `A`, `S`, `1` — they will trigger while you type in game chat.
   Use F-keys, Numpad, `Ctrl` / `Alt` combos, or mouse side buttons.
3. When VoxDeck runs as administrator, drag & drop from Explorer doesn't work (Windows limitation).
   Use the "Files" and "Folder" buttons instead.
4. If the hotkey triggers but nobody hears it in game, check that the game uses `CABLE Output` as microphone.

### Build an exe

```bash
pip install pyinstaller
pyinstaller --noconsole --onefile --name VoxDeck --icon icon.ico --collect-all sounddevice --collect-all soundfile --add-data "icon.ico;." voxdeck.py
```

The result will be in `dist/VoxDeck.exe`.

### Notes

- Settings are stored in `~/.voxdeck/config.json`.
- No `keyboard` library is used. Hotkeys work via `GetAsyncKeyState` polling.
- If a game runs as administrator, VoxDeck must also run as administrator to see its keys.
- Antivirus software may flag PyInstaller exes. This is a false positive; you can always run from source.

### License

GPL-3.0. See [LICENSE](LICENSE).

---

## Русский

VoxDeck смешивает ваш микрофон со звуковыми эффектами и отправляет результат
в виртуальный микрофон. Собеседники в Discord, играх и OBS слышат и ваш голос, и ваши звуки.

### Возможности

- 🎵 Добавление файлов и папок (поддерживается перетаскивание)
- 🎙 Выбор микрофона и смешивание со звуками
- 🔊 Отдельная громкость для виртуального микрофона, наушников и микрофона, а также для каждого звука
- ⌨️ Глобальные горячие клавиши для каждого звука и для «Стоп» — работают в полноэкранных играх
- 🖱 В качестве биндов можно использовать кнопки мыши (средняя, Mouse 4, Mouse 5)
- 🛡 Режим администратора: кнопка «Перезапустить от администратора» + галочка «Всегда запускать от администратора»
- 🎧 Прослушивание в наушниках
- 🔍 Поиск по звукам
- 🌐 Интерфейс на русском и английском (переключение на лету)
- 💾 Автосохранение настроек
- Форматы: WAV, MP3, OGG, FLAC, AIFF, OPUS

### Скриншот

<!-- Добавь скриншот: перетащи картинку в редактор GitHub или положи в репозиторий -->
![VoxDeck](screenshot.png)

### Установка

**Вариант 1: готовый exe (Windows).** Скачайте `VoxDeck.exe` на странице [Releases](../../releases) и запустите.

**Вариант 2: из исходников**
```bash
git clone https://github.com/GeRDoLu/VoxDeck.git
cd VoxDeck
pip install -r requirements.txt
python voxdeck.py
```

Требования: Windows 10/11, Python 3.10+

### Настройка

Программа не может создать настоящее устройство «микрофон» (для этого нужен подписанный драйвер),
поэтому VoxDeck выводит звук в виртуальный аудиокабель:

1. Установите бесплатный [VB-Cable](https://vb-audio.com/Cable/) и перезагрузите ПК.
2. В VoxDeck выберите:
   - **Микрофон**: ваш реальный микрофон
   - **Виртуальный микрофон (выход)**: `CABLE Input`
   - **Наушники**: ваши наушники или колонки
3. В Discord, игре или OBS выберите микрофоном **`CABLE Output`**.

**Без драйвера:** выберите свои наушники как выход и используйте **Стерео микшер** Windows
как микрофон (включается в `mmsys.cpl` → Запись). Он есть не на всех звуковых картах.

### Горячие клавиши в играх

В версии 1.1.0 бинды работают через опрос клавиш без хуков, поэтому работают в полноэкранных играх типа GTA 5 RP / RAGE MP.

1. Если игра или лаунчер запущены от администратора, запускайте VoxDeck тоже от администратора.
   Для этого есть кнопка в программе и галочка «Всегда запускать от администратора».
2. Не ставьте на бинды голые буквы типа `A`, `S`, `1` — они будут срабатывать, когда пишете в чат игры.
   Используйте F-клавиши, Numpad, сочетания с `Ctrl` / `Alt` или боковые кнопки мыши.
3. Когда VoxDeck запущен от администратора, перетаскивание файлов из Проводника не работает (ограничение Windows).
   Используйте кнопки «Файлы» и «Папка».
4. Если бинд срабатывает, но в игре никто не слышит, проверьте, что в игре выбран микрофон `CABLE Output`.

### Сборка exe

```bash
pip install pyinstaller
pyinstaller --noconsole --onefile --name VoxDeck --icon icon.ico --collect-all sounddevice --collect-all soundfile --add-data "icon.ico;." voxdeck.py
```

Результат будет в `dist/VoxDeck.exe`.

### Заметки

- Настройки хранятся в `~/.voxdeck/config.json`.
- Библиотека `keyboard` больше не используется. Бинды работают через опрос `GetAsyncKeyState`.
- Если игра запущена от администратора, VoxDeck тоже должен быть запущен от администратора, чтобы видеть клавиши.
- Антивирус может ругаться на exe от PyInstaller. Это ложное срабатывание, запуск из исходников всегда доступен.

### Лицензия

GPL-3.0. См. [LICENSE](LICENSE).
