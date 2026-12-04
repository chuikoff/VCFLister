# VCFLister

[Русский](#русский) · [English](#english)

[![Release](https://img.shields.io/github/v/release/chuikoff/VCFLister)](https://github.com/chuikoff/VCFLister/releases)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE.txt)
[![Total Commander](https://img.shields.io/badge/Total%20Commander-WLX-green.svg)](https://www.ghisler.com/)
[![Windows](https://img.shields.io/badge/Windows-x86%20%7C%20x64-lightgrey.svg)](#)

Плагин просмотра (WLX) для Total Commander: контакты из файлов VCF/vCard списком и карточкой с фото.  
Lister (WLX) plugin for Total Commander: VCF/vCard contacts as a list and a card with a photo.

---

## Русский

**VCFLister** — плагин Lister (WLX) для [Total Commander](https://www.ghisler.com/): удобный просмотр контактов из файлов **VCF/vCard**. Список контактов слева, карточка выделенного контакта справа.

### Возможности

- Поддержка **vCard 3.0** (в т.ч. `itemN.TEL`, `itemN.EMAIL`); разбор vCard 2.1 (`QUOTED-PRINTABLE`, `BASE64`).
- Список контактов (слева) и подробная информация по выделенному контакту (справа).
- Фото (через GDI+), автоматическое масштабирование, DPI-aware.
- Все основные поля:
  - имя (FN, N);
  - телефоны (с типами HOME/WORK/MOBILE и т.д.);
  - email-адреса;
  - организация (ORG), должность (TITLE);
  - дата рождения (BDAY);
  - адреса (ADR);
  - примечания (NOTE);
  - ссылки (URL).
- Поиск по всем полям карточки (Ctrl+F / F3 / Shift+F3), в т.ч. NICKNAME/IMPP/X-*; Match case / whole word.
- Сложные vCard (Apple, OPPO и др.): X-ABLABEL, социальные профили, связанные имена, альтернативные даты, Android Custom Events и т.д. Метки приклеиваются к полям, без сырого «Label: _$!<...>!$_».
- Все контакты показываются, включая пустые (отмечены «(пустая карточка)»).
- Кодировки: UTF-8 с BOM и без, Windows-1251, символы по `CHARSET` в quoted-printable.
- Стабильное переключение плагинов и режимов просмотра, даже после клика в данные.
- Очистка полей (N, ADR без лишних `;`), надёжная работа с фото и фокусом.

### Требования

- Total Commander **32- или 64-бит** (в архиве `VCFLister.wlx` и `VCFLister.wlx64`).
- Windows.

### Установка

1. Скачайте архив `VCFLister-<версия>.zip` со страницы [Releases](https://github.com/chuikoff/VCFLister/releases).
2. Откройте архив в Total Commander (Enter). Он подхватит `pluginst.inf` и предложит установить плагин. Подтвердите установку.
3. После установки или обновления полностью перезапустите Total Commander.
4. Откройте любой `.vcf` файл по F3.

Вручную: скопируйте `VCFLister.wlx64` (64-бит TC) или `VCFLister.wlx` (32-бит TC) в `Plugins\Wlx` Total Commander (или любую подпапку) и добавьте плагин в *Конфигурация → Настройка → Плагины → Lister-плагины (.WLX)*.

### Использование

- **Фильтр** над списком — мгновенный поиск по полям контакта.
- **📷 фото** — показать только контакты с фото.
- **Разделитель** списка и карточки — перетаскивается мышью (ширина сохраняется в ini TC).
- **ПКМ** по списку: копировать имя / телефон / email / карточку.
- **ПКМ** по тексту: копировать выделение / значение строки / всё.
- **Ctrl+C** — копировать выделение, значение строки или имя контакта.
- **Поиск** (Ctrl+F / F3): совпадения подсвечиваются в списке, в статусбаре — «Найдено: N (p/N)» (счётчик следует за выбором).
- Наведение на длинное имя — tooltip с полным именем.
- **Один скролл** правой карточки прокручивает текст и фото.
- Порядок карточки: **фото сверху**, затем поля (превью с лимитом размера).
- В карточке **значения полей жирным** (подписи обычным), блок **NOTE** отделён.
- Тёмная тема следует **режиму TC** (`cm_SwitchDarkMode`), а не теме Windows.

### Настройки

Плагин считывает настройки секции `[VCFLister]` в следующем порядке приоритета:

1. `VCFLister.ini` в каталоге самого плагина (рядом с `VCFLister.wlx` / `VCFLister.wlx64`).
2. `wincmd.ini` (путь, переданный Total Commander в `ListSetDefaultParams`).

Цвета Total Commander (`[Lister] BackColor`) и язык интерфейса (`LanguageIni` / `LanguageDll`) читаются из ini, который загрузил сам TC: переменная `COMMANDER_INI` (в том числе `/i=` и портативный TC), затем путь из `ListSetDefaultParams`, затем `%APPDATA%\GHISLER\wincmd.ini`. Это работает и когда `[ReplaceIniLocation]` подменяет ini плагина. Если каталог плагина только для чтения, `ListWidth` записывается в ini TC.

| Ключ | Значение | По умолчанию |
|------|----------|--------------|
| `ListWidth` | ширина списка (логич. px @96dpi) | 300 |
| `LoadPhotoUrl` | 1 — загружать PHOTO по http(s) | 0 (выкл.) |
| `Dark` | 0 светлая / 1 тёмная / 2 как в TC | 2 |
| `Language` | язык интерфейса: auto (как в TC), RUS, ENG | auto |
| `SaveToPluginDir` | 1 — создать VCFLister.ini в папке плагина при сохранении разделителя | 0 |

### Ограничения

- Фото по ссылке http(s) не загружаются, пока не включён `LoadPhotoUrl=1`.

### Сборка

Откройте `VCFLister.sln` в Visual Studio (Release, платформы x86 и x64) или соберите из Developer Command Prompt:

```bat
msbuild VCFLister.sln /p:Configuration=Release /p:Platform="x64"
```

Подробности — в `compile_instructions.txt`. Архив для установки собирает `package.ps1`.

### Лицензия

Apache License 2.0 — см. [LICENSE.txt](LICENSE.txt).

---

## English

**VCFLister** is a Lister (WLX) plugin for [Total Commander](https://www.ghisler.com/) for comfortable viewing of contacts in **VCF/vCard** files. The contact list is on the left, the card of the selected contact on the right.

### Features

- **vCard 3.0** support (including `itemN.TEL`, `itemN.EMAIL`); vCard 2.1 parsing (`QUOTED-PRINTABLE`, `BASE64`).
- Contact list (left) and details of the selected contact (right).
- Photos (via GDI+), automatic scaling, DPI-aware.
- All main fields:
  - name (FN, N);
  - phones (with HOME/WORK/MOBILE types, etc.);
  - email addresses;
  - organization (ORG), job title (TITLE);
  - birthday (BDAY);
  - addresses (ADR);
  - notes (NOTE);
  - links (URL).
- Search across all card fields (Ctrl+F / F3 / Shift+F3), including NICKNAME/IMPP/X-*; Match case / whole word.
- Complex vCards (Apple, OPPO, etc.): X-ABLABEL, social profiles, related names, alternate dates, Android Custom Events, etc. Labels are attached to the fields, without the raw "Label: _$!<...>!$_".
- All contacts are shown, including empty ones (marked "(пустая карточка)").
- Encodings: UTF-8 with and without BOM, Windows-1251, `CHARSET`-aware quoted-printable.
- Stable switching between plugins and view modes, even after a click in the data.
- Field cleanup (N, ADR without extra `;`), reliable work with photos and focus.

### Requirements

- **32- or 64-bit** Total Commander (the archive contains `VCFLister.wlx` and `VCFLister.wlx64`).
- Windows.

### Install

1. Download `VCFLister-<version>.zip` from [Releases](https://github.com/chuikoff/VCFLister/releases).
2. Open the archive in Total Commander (Enter). It picks up `pluginst.inf` and offers to install the plugin. Confirm.
3. After install or update, restart Total Commander completely.
4. Open any `.vcf` file with F3.

Manually: copy `VCFLister.wlx64` (64-bit TC) or `VCFLister.wlx` (32-bit TC) to Total Commander's `Plugins\Wlx` (or any subfolder) and add it in *Configuration → Options → Plugins → Lister plugins (.WLX)*.

### Usage

- **Filter** above the list — instant search across contact fields.
- **📷 photo** — show only contacts with a photo.
- **Splitter** between list and card — drag with the mouse (the width is saved in the TC ini).
- **Right click** on the list: copy name / phone / email / card.
- **Right click** on the text: copy selection / row value / everything.
- **Ctrl+C** — copy the selection, row value, or contact name.
- **Search** (Ctrl+F / F3): matches are highlighted in the list; the status bar shows "Найдено: N (p/N)" (the counter follows the selection).
- Hover over a long name — tooltip with the full name.
- **One scroll** of the right card scrolls both text and photo.
- Card order: **photo on top**, then the fields (preview with a size limit).
- In the card **field values are bold** (labels regular), the **NOTE** block is separated.
- The dark theme follows **TC's mode** (`cm_SwitchDarkMode`), not the Windows theme.

### Settings

The plugin reads the `[VCFLister]` section in this order of priority:

1. `VCFLister.ini` in the plugin directory (next to `VCFLister.wlx` / `VCFLister.wlx64`).
2. `wincmd.ini` (the path Total Commander passes in `ListSetDefaultParams`).

Total Commander colors (`[Lister] BackColor`) and UI language (`LanguageIni` / `LanguageDll`) are read from the ini that TC itself loaded: the `COMMANDER_INI` variable (including `/i=` and portable TC), then the path from `ListSetDefaultParams`, then `%APPDATA%\GHISLER\wincmd.ini`. This works even when `[ReplaceIniLocation]` relocates the plugin ini. If the plugin directory is read-only, `ListWidth` is saved to the TC ini.

| Key | Value | Default |
|-----|-------|---------|
| `ListWidth` | list width (logical px @96dpi) | 300 |
| `LoadPhotoUrl` | 1 — load PHOTO over http(s) | 0 (off) |
| `Dark` | 0 light / 1 dark / 2 follow TC | 2 |
| `Language` | UI language: auto (follow TC), RUS, ENG | auto |
| `SaveToPluginDir` | 1 — create VCFLister.ini in the plugin folder when the splitter is saved | 0 |

### Limitations

- Photos given by an http(s) link are not loaded unless `LoadPhotoUrl=1` is set.

### Build

Open `VCFLister.sln` in Visual Studio (Release, x86 and x64 platforms) or build from a Developer Command Prompt:

```bat
msbuild VCFLister.sln /p:Configuration=Release /p:Platform="x64"
```

See `compile_instructions.txt` for details. `package.ps1` builds the install archive.

### License

Apache License 2.0 — see [LICENSE.txt](LICENSE.txt).

---

## Support / Поддержка

Если модуль помог — можно поддержать автора на Boosty.  
If this module helped you, you can support the author on Boosty:

**[Поддержать на Boosty / Support on Boosty](https://boosty.to/chuikoff)**
