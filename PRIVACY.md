# Политика конфиденциальности Nemesis / Nemesis Privacy Policy

Действует с 04.10.2026, обновлено 01.12.2026 /
Effective date: October 4, 2026, updated December 1, 2026

## Русский

Nemesis — локальный музыкальный плеер. Мы не собираем персональные данные.

**Что мы НЕ делаем:** нет аккаунтов и регистрации; нет аналитики и телеметрии;
нет рекламы; нет загрузки отчётов о сбоях на серверы; данные не продаются
и не передаются третьим лицам.

**Локальные данные.** Библиотека, настройки, обложки, волновые формы, кэш
текстов песен и лицензия хранятся только на вашем компьютере: в папке
`~/.nemesis` (на Windows — `%USERPROFILE%\.nemesis`). Эти данные не покидают
устройство. Удаление приложения данные не затрагивает.

**Файлы пользователя.** Приложение читает музыкальные файлы только из
папок, которые вы сами добавили в библиотеку, и пишет только в свою папку
данных и в папки, куда вы явно сохраняете (плейлисты, экспорт).

**Сетевые запросы** выполняются только для функций, которые вы вызвали:

- **Загрузка текстов песен** — запрос к публичному сервису LRCLIB
  (lrclib.net). Передаются только имя исполнителя и название трека.
  Никаких личных данных с запросом не уходит.
- **Проверка обновлений** — в обычной сборке это запрос к GitHub API
  проекта, передаётся только номер вашей текущей версии. Проверка
  выполняется вручную или по включённому тумблеру. В Flatpak-сборке
  приложение само GitHub не опрашивает — наличие обновлений проверяет
  система через портал обновлений Flatpak.

**Дети.** Приложение для общей аудитории и сознательно не собирает данные
ни от кого, включая детей до 13 лет.

**Изменения.** Актуальная редакция всегда находится на этой странице.

**Связаться:** vahonin.ae@mail.ru

---

## English

Nemesis is a local music player. We do not collect personal data.

**What we do NOT do:** no accounts or sign-up; no analytics or telemetry;
no ads; no crash reports uploaded to servers; no selling or sharing of
data with third parties.

**Local data.** Your library, settings, cover art, waveforms, lyrics cache
and license are stored only on your computer: in the `~/.nemesis` folder
(`%USERPROFILE%\.nemesis` on Windows). This data never leaves your device.
Uninstalling the app does not delete it.

**Your files.** The app reads music files only from folders you have added
to the library, and writes only to its own data folder and to the
destinations you explicitly choose (playlists, export).

**Network requests** happen only for features you trigger:

- **Lyrics download** — a request to the public LRCLIB service
  (lrclib.net). Only the artist name and track title are sent; no personal
  information is included.
- **Update check** — in the regular build this is a request to the
  project's GitHub API carrying only your current version number. It runs
  manually or when the update toggle is enabled. In the Flatpak build the
  app itself does not contact GitHub — update availability is checked by
  the system through the Flatpak update portal.

**Children.** The app is intended for a general audience and does not
knowingly collect data from anyone, including children under 13.

**Changes.** The current version of this policy is always available on
this page.

**Contact:** vahonin.ae@mail.ru
