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
- ⌨️ Global hotkeys for every sound and for "Stop all"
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
git clone https://github.com/<your-username>/VoxDeck.git
cd VoxDeck
pip install -r requirements.txt
python voxdeck.py
```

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

### Build an exe

```bash
pip install pyinstaller
pyinstaller --noconsole --onefile --name VoxDeck --icon icon.ico --collect-all sounddevice --collect-all soundfile --add-data "icon.ico;." voxdeck.py
```

The result will be in `dist/VoxDeck.exe`.

### Notes

- Settings are stored in `~/.voxdeck/config.json`.
- Global hotkeys use the `keyboard` library. If a game runs as administrator, run VoxDeck as administrator too.
- Antivirus software may flag PyInstaller exes that use keyboard hooks. This is a false positive; you can always run from source.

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
- ⌨️ Глобальные горячие клавиши для каждого звука и для «Стоп»
- 🎧 Прослушивание в наушниках
- 🔍 Поиск по звукам
- 🌐 Интерфейс на русском и английском (переключение на лету)
- 💾 Автосохранение настроек
- Форматы: WAV, MP3, OGG, FLAC, AIFF, OPUS

### Установка

**Вариант 1: готовый exe (Windows).** Скачайте `VoxDeck.exe` на странице [Releases](../../releases) и запустите.

**Вариант 2: из исходников**
```bash
git clone https://github.com/<ваш-ник>/VoxDeck.git
cd VoxDeck
pip install -r requirements.txt
python voxdeck.py
```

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

### Сборка exe

```bash
pip install pyinstaller
pyinstaller --noconsole --onefile --name VoxDeck --icon icon.ico --collect-all sounddevice --collect-all soundfile --add-data "icon.ico;." voxdeck.py
```

Результат будет в `dist/VoxDeck.exe`.

### Заметки

- Настройки хранятся в `~/.voxdeck/config.json`.
- Глобальные клавиши работают через библиотеку `keyboard`. Если игра запущена от администратора, запускайте VoxDeck тоже от администратора.
- Антивирус может ругаться на exe от PyInstaller с перехватом клавиш. Это ложное срабатывание, а запуск из исходников всегда доступен.

### Лицензия

GPL-3.0. См. [LICENSE](LICENSE).
