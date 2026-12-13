# CatchUp 🍅

**Всплывающий словарь для игр и любых окон Windows.** Наведите курсор на слово на изучаемом языке и нажмите **Alt+Q**: CatchUp распознает текст на экране, найдёт слово и покажет перевод из словарей, а с бесплатным ключом Gemini — ещё и перевод именно в этом предложении. Понравившиеся слова сохраняются в «Мои слова» и отправляются карточками в Anki.

*A pop-up dictionary for games and any Windows window: point at a word, press Alt+Q, get the translation. English description below.*

**[⬇ Скачать последнюю версию](https://github.com/Lskate/CatchUp/releases/latest)**

## Что умеет

- **Работает поверх игр**: видит DirectX/Vulkan-игры в оконном режиме без рамки, ничего не внедряет в игру и не читает её память.
- **Стоп-кадр для игр (Alt+Shift+R)**: для игр, где не видно курсора и субтитры быстро уходят (Ghost of Tsushima, GTA). Программа снимает кадр, ставит игру на паузу и показывает кадр поверх. Наведите курсор на слово и нажмите Alt+Q или кликните по слову. Esc возвращает в игру.
- **Языки текста**: английский, немецкий, французский, испанский, итальянский, португальский, польский, русский, украинский, японский, сербский (бета, латиница и кириллица).
- **Словари офлайн**: Викисловарь и другие свободные словари, дополнительные скачиваются прямо из программы («Словари» → «Скачать словарь…»).
- **Перевод в контексте** через Gemini API (по желанию, нужен свой бесплатный ключ): значение слова именно в этом предложении, начальная форма, перевод фразы.
- **Фразы**: удерживайте Alt и ведите курсор по словам, чтобы перевести несколько слов сразу.
- **«Мои слова» и Anki**: сохранение с примером и скриншотом, карточки по языкам, озвучка голосом Windows.

## Установка

Скачайте со страницы [Releases](https://github.com/Lskate/CatchUp/releases/latest) один из файлов:

| Файл | Что это |
|---|---|
| `CatchUp-<версия>-Setup.exe` | Установщик. Права администратора не нужны, ставится в `%LOCALAPPDATA%\Programs\CatchUp`. Удаление — «Параметры» → «Приложения» → CatchUp. |
| `CatchUp-<версия>-portable.zip` | Портативная версия: распакуйте куда угодно и запустите `CatchUp.exe`. |

Нужна Windows 10 или 11, 64 бит. .NET и другие компоненты ставить не нужно, всё внутри. При первом запуске откроется мастер настройки: выбор языка, проверка горячей клавиши, ключ Gemini и Anki (по желанию).

Windows SmartScreen может предупредить о «неизвестном издателе», потому что у программы нет платной цифровой подписи. Нажмите «Подробнее» → «Выполнить в любом случае».

## Советы для игр

- Ставьте в игре режим **«оконный без рамки» (borderless)**: в настоящем полноэкранном режиме снимок может быть чёрным.
- Если курсора в игре не видно, используйте **стоп-кадр (Alt+Shift+R)**. Клавишу паузы (Esc, P или без паузы, для онлайн-игр) можно выбрать в «Настройки» → «Горячая клавиша».
- Закрытие окна не выключает CatchUp: программа ждёт в трее у часов.

## Ваши данные

Слова, настройки и ключ Gemini хранятся только у вас на компьютере в `%LOCALAPPDATA%\CatchUp`. Ключ зашифрован средствами Windows (DPAPI). Текст отправляется в Gemini только по вашему Alt+Q и только если вы задали ключ.

## Сторонние компоненты

PaddleOCR (модели распознавания), ONNX Runtime, Windows App SDK, словари Викисловаря (через kaikki.org / wiktextract), JMdict и другие. Лицензии и источники — в файле `THIRD-PARTY-NOTICES.txt` внутри программы и в окне «О программе».

---

## English

**CatchUp** is a pop-up dictionary for games and any window on Windows. Point at a word in the language you are learning and press **Alt+Q**: CatchUp reads the text on screen, finds the word and shows dictionary entries, and with a free Gemini key also the meaning in that exact sentence. Save words to "My words" and send them to Anki as cards.

- Works over games in borderless windowed mode; nothing is injected into the game.
- **Freeze frame (Alt+Shift+R)** for games with a hidden cursor and fast subtitles: grabs the frame, pauses the game and shows the frame on top. Point at a word, press Alt+Q or click; Esc returns to the game.
- Text languages: English, German, French, Spanish, Italian, Portuguese, Polish, Russian, Ukrainian, Japanese, Serbian (beta).
- The interface is available in Russian and English.

**Install:** download `CatchUp-<version>-Setup.exe` (no admin rights needed) or the portable zip from [Releases](https://github.com/Lskate/CatchUp/releases/latest). Windows 10 / 11, 64-bit.

© 2026 Lskate
