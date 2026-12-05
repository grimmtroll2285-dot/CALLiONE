<h1 align="center">🎮 CALLiONE 2.0.4 · Kstuff NG 1.04 + AMPR 0.5.2</h1>

[📥 Скачать CALLiONE 2.0.4](https://github.com/grimmtroll2285-dot/CALLiONE/releases/download/v2.0.4/CALLiONE-2.0.4.elf) · [Релиз, исходники и отчёт](https://github.com/grimmtroll2285-dot/CALLiONE/releases/tag/v2.0.4)

**PS5 с jailbreak · для Kstuff NG 1.04 Beta разработчиками заявлены прошивки 1.00–13.60.**

Обновлены официальный [Kstuff NG 1.04](https://github.com/EchoStretch/kstuff-ng/releases/tag/v1.04) и [AMPR 0.5.2](https://github.com/quer3q/ampr-emu-ng/releases/tag/v0.5.2). Из [Kraken 0.4.4](https://github.com/quer3q/kraken-mount/releases/tag/v0.4.4) адаптирована повторная попытка неудачной подготовки через 10 минут. CALLiONE остаётся собственной переработанной основой: файловый менеджер, новые правила сканирования и изменения shutdown/rest mode из Kraken 0.4.4 не перенесены. ShadowMountPlus 1.7beta12 и адаптированный PS4Mount 0.8.0 сохранены.

Сохранены обновления и уведомления. Проверены оба этапа ELF и точное встраивание компонентов; прошли 3 проверки повторных попыток, 14 проверок обновлений и 11 проверок интерфейса. **На PS5 эта сборка ещё не проверена.** Полностью перезагрузите консоль перед запуском. FPKG в AMPR остаётся экспериментальным; не используйте режим покоя с активным PS4Mount.

**Official Kstuff NG 1.04 and AMPR 0.5.2 bundled; selective Kraken 0.4.4 retry fix, not a full migration. Console testing pending.**

## 🔄 Обновления внутри CALLiONE

**CALLiONE 2.0.4 включает механизм обновлений. Семь предыдущих сборок пересобраны 3 декабря 2026 года с этим механизмом (`+updates.1`).** Скачайте новый ELF своей версии один раз. При появлении более новой стабильной версии кнопка обновлений пульсирует янтарным цветом, а внутри окна написано, какая версия вышла. Доступны загрузка и установка с проверкой SHA-256; после установки нужна полная перезагрузка PS5 и запуск сохранённого `/data/callione/callione.elf`.

В каждой сборке сохранён её прежний kstuff. Старые установленные ELF автоматически не меняются. Файлы `.original` в релизах — резервные исходные сборки. Новые пересборки на PS5 ещё не проверены; проверки на компьютере описаны в приложенных отчётах. Для 1.1 и 1.1.1 использована общая основа и интерфейс 1.1.2 с точными компонентами исходных ELF: отдельных архивов их исторических исходников не было.

**All seven release builds now include update checks, a pulsing amber update button and a new-version message. Download the rebuilt ELF once. Console acceptance testing is pending.**

---

<p align="center"><img src="assets/callione-banner-v2.png" alt="CALLiONE — Play no limit. Illustrated artwork with Kolyvan and a PS5." width="100%"></p>

<h1 align="center">🎮 CALLiONE</h1>
<p align="center"><b>One PS5. One dashboard. Your games.</b><br>PLAY NO LIMIT · by SirenaGoloviy</p>
<p align="center">✅ Tester-approved · 🌍 English / Русский · 🛠️ Built from TITAN</p>

CALLiONE brings system FPKGs, Kraken homebrew and ShadowMount images into one interface for a jailbroken PS5. Each format keeps its own launch path.

<table align="center">
<tr><td align="center">

### ❤️ Support CALLiONE · Поддержать Колывана

Thank you for supporting the project!  
Спасибо за поддержку проекта!

**Telegram · Сиреноголовый** [@wiwiwilka](https://t.me/wiwiwilka)

**💳 Card · Номер карты**

<code>2200 7009 4991 7206</code>

**💳 Support tester [ImN3k1t](https://github.com/ImN3k1t) · Поддержать тестировщика**

<code>2200 0406 4717 8417</code>

</td></tr>
</table>

[📥 Download CALLiONE 2.0.4](https://github.com/grimmtroll2285-dot/CALLiONE/releases/tag/v2.0.4) · [Try the web demo](https://grimmtroll2285-dot.github.io/CALLiONE/) · [Русский](#callione-ru)

### CALLiONE 2.0 — previous release / предыдущий релиз

⚙️ Bundles the owner-supplied **Kstuff NG 1.00**. Component information in the API and About page has been updated.

🎮 **Firmware 1.00–13.60 — verified by [ImN3k1t](https://github.com/ImN3k1t), as reported by the project owner.**

🖥️ Includes the compact Add games page, live RU/EN switching, a dedicated Backports icon and sequential PS4 USB mounting while the interface stays open. Close games before mounting. The checkbox resets when the page is reloaded.

📦 The release includes **CALLiONE-2.0.elf**, the full source archive, SHA-256 checksum and build verification report. Both ELF stages and the exact embedded kstuff were verified.

### ⚡ What it does

| Your games | How they run |
| --- | --- |
| 🎮 System-installed FPKGs | PS5 system + kstuff |
| 🐙 Compatible PKGs and game folders in `homebrew` | Kraken + AMPR |
| 💿 Supported images, including `.exfat` | ShadowMountPlus |
| 🎮 PS4 games on supported USB storage | PS4Mount with manual mount and unmount |

📦 System installation and homebrew copying are separate actions. CALLiONE also provides installation progress, storage tools, diagnostic logs and game-specific PlayGo / backport settings.

**✅ Tester-approved build:** testers report that the included features work as expected on their consoles. Compatibility still depends on the firmware, game version, package and backport. PS4Mount is integrated into this build with manual controls.

### 🆕 What changed in 1.1

- Adapted selected Kraken Mount 0.4.0 fixes for metadata, settings, cache recovery and game startup sound.
- Moved manual PS4Mount into the main dashboard under **PS4 USB**. Games are mounted only when selected.
- Updated the CALLiONE avatar. PlayGo selection and separate local backport folders remain available.

**Backports:** use `homebrew/kraken-backports/<TitleID>/` for Kraken and `homebrew/backports/<TitleID>/` for system-installed FPKGs and ShadowMount images.

### 🖥️ Inside CALLiONE

*Screenshots of the CALLiONE 2.0 web demo with demonstration data; no console connected. Banner above is generated artwork.*

![CALLiONE 2.0 home — English web demo](https://github.com/user-attachments/assets/5900f95b-2226-49a4-ae2f-4cb1046392bb)

<details>
<summary><b>📸 More screenshots — Library & Add games</b></summary>

![CALLiONE 2.0 library — English web demo](https://github.com/user-attachments/assets/8d3ee68f-aff8-4ae8-a136-c7660c1b6f02)

![CALLiONE 2.0 Add games — English web demo](https://github.com/user-attachments/assets/030a00cb-41ef-4736-930c-16026b36d764)

</details>

<details>
<summary><b>📖 Quick start</b></summary>

1. Fully restart the PS5, run your usual jailbreak and send the CALLiONE-2.0.elf through Payload Manager. Do not run separate copies of kstuff, Kraken, ShadowMountPlus or PS4Mount alongside it.
2. Open the CALLiONE tile or `http://PS5-IP:8098/`.
3. **Add games → Install to PS5:** select a compatible FPKG on USB or in `/data/pkg-install/`. The system chooses the destination; wait for installation to finish before disconnecting USB.
4. **Copy to homebrew:** prepares the Kraken library separately from system installation. Its roots are `/data/homebrew/` and `homebrew/` on supported external drives. Images use ShadowMountPlus.
5. **PS4 USB:** start PS4Mount from its page, select a game and press **Mount**. Close the game, then press **Unmount**. Do not use Rest Mode while PS4Mount is active.

**FTP:** upload to `/data/pkg-install/`, which Kraken does not scan. Finish the transfer before installing; `.part` → `.pkg` is an optional way to mark completion.

**Report a problem:** build + firmware, Title ID/version, format, internal/USB drive, steps, photo and `/data/callione/callione.log`. Compatibility may vary by firmware and game build. A backport catalog requires configured compatible sources. Testers report that the included functions work on their consoles; this does not guarantee every game will work.

</details>

<details>
<summary><b>❤️ Credits & testers</b></summary>

Built on [TITAN](https://github.com/grimmtroll2285-dot/TITAN) and the TITAN CORE foundation by **devchmod**; [Kraken Mount](https://github.com/quer3q/kraken-mount) and [ampr-emu-ng](https://github.com/quer3q/ampr-emu-ng) by **quer3q**; [Kstuff NG](https://github.com/EchoStretch/kstuff-ng), **EchoStretch** and contributors; [ShadowMountPlus](https://github.com/drakmor/ShadowMountPlus) by **drakmor**; [PS4Mount](https://github.com/gasb07/ps4mount) by **gasb07**; community PlayGo work and the [PS5 payload SDK](https://github.com/ps5-payload-dev/sdk).

Special thanks to **[ImN3k1t](https://github.com/ImN3k1t)** for testing on real consoles. [Telegram](https://t.me/ImN3k1t) 🤝

</details>

---

<a id="callione-ru"></a>
<details>
<summary><b>🇷🇺 Русский — нажмите, чтобы раскрыть</b></summary>

### CALLiONE 2.0 — previous release / предыдущий релиз

⚙️ Встроен предоставленный владельцем **Kstuff NG 1.00**. Обновлены сведения о компонентах в API и на странице «О программе».

🎮 **Прошивки 1.00–13.60 — проверено [ImN3k1t](https://github.com/ImN3k1t), по сообщению владельца проекта.**

🖥️ Компактная страница добавления игр, переключение RU/EN, отдельный значок бэкпортов и последовательное монтирование PS4 USB, пока открыт интерфейс. Перед монтированием закройте игры. При перезагрузке страницы галочка сбрасывается.

📦 В релизе доступны **CALLiONE-2.0.elf**, полный архив исходников, контрольная сумма SHA-256 и отчёт о проверке сборки. Проверены оба этапа ELF и точное встраивание нового kstuff.

[📥 Скачать CALLiONE 2.0](https://github.com/grimmtroll2285-dot/CALLiONE/releases/tag/v2.0)

### 🎮 Что такое CALLiONE

Единая надгрузка для взломанной PS5 на основе TITAN. Установленные FPKG, игры Kraken и образы ShadowMount доступны из одного интерфейса — у каждого формата свой способ запуска.

- 🎮 **Системные FPKG** — система PS5 и kstuff.
- 🐙 **Совместимые PKG и папки в homebrew** — Kraken / AMPR.
- 💿 **Поддерживаемые образы, включая .exfat** — ShadowMountPlus.
- 🛠️ Прогресс установки, хранилище, журналы, выбор игр для PlayGo и настройки бэкпортов. Каталогу бэкпортов нужны настроенные совместимые источники.

**✅ Сборка проверена тестерами:** по их сообщениям, основные функции работают на их консолях. Совместимость зависит от прошивки, версии игры, пакета и бэкпорта. PS4Mount включён в эту сборку и управляется вручную.

[Открыть интерактивное демо](https://grimmtroll2285-dot.github.io/CALLiONE/) · работает в браузере без подключения к PS5.

### 🆕 Что изменилось в 1.1

- Перенесены отдельные исправления Kraken Mount 0.4.0 для метаданных, настроек, восстановления кеша и звука запуска.
- PS4Mount теперь в основном интерфейсе, во вкладке **PS4 USB**. Игры монтируются вручную.
- Обновлена аватарка. Выбор PlayGo по играм и отдельные папки для бэкпортов сохранены.

**Бэкпорты:** `homebrew/kraken-backports/<TitleID>/` для Kraken и `homebrew/backports/<TitleID>/` для системных FPKG и образов ShadowMount.

### 📖 Быстрый запуск

1. Полностью перезагрузите PS5, выполните привычный jailbreak и запустите CALLiONE-2.0.elf через Payload Manager. Не запускайте отдельно kstuff, Kraken, ShadowMountPlus или PS4Mount поверх CALLiONE.
2. Откройте плитку CALLiONE или `http://IP-PS5:8098/`.
3. **Добавить игры → Установить в систему:** выберите совместимый FPKG на USB или в `/data/pkg-install/`. Место выбирает PS5. До завершения установки не отключайте накопитель.
4. **Скопировать в homebrew** — отдельный от системной установки режим для Kraken. Он использует `/data/homebrew/` и `homebrew/` на поддерживаемых внешних дисках. Образы обслуживает ShadowMountPlus.
5. **PS4 USB:** запустите PS4Mount на его странице, выберите игру и нажмите **«Монтировать»**. Закройте игру и нажмите **«Размонтировать»**. Пока PS4Mount активен, не включайте режим покоя.

📂 **По FTP:** загружайте установочные PKG в `/data/pkg-install/` — Kraken эту папку не сканирует. Дождитесь полной передачи. При желании загружайте как `.part`, затем переименуйте в `.pkg`.

🩺 **При ошибке:** версия сборки и прошивки, Title ID/версия игры, формат, внутренний диск или USB, действия перед сбоем, фото и `/data/callione/callione.log`. Тестеры сообщают, что основные функции работают на их консолях. Это не гарантирует совместимость каждой игры и каждой прошивки.

📸 Скриншоты выше — веб-демо CALLiONE 2.0 с демонстрационными данными, без подключения к консоли. Баннер — сгенерированная иллюстрация.

❤️ Спасибо авторам компонентов из блока **Credits & testers**, а также тестерам **[@ImN3k1t](https://t.me/ImN3k1t)** за проверки на настоящих PS5!

</details>

<details>
<summary><b>📦 Предыдущие сборки 1.x · Previous builds</b></summary>

## 🟢 PS5 12.xx — CALLiONE 1.1.3 рекомендуется

| Прошивка PS5 | Версия CALLiONE | Назначение | Встроенный kstuff |
| --- | --- | --- | --- |
| **12.xx** | **[1.1.3](https://github.com/grimmtroll2285-dot/CALLiONE/releases/tag/v1.1.3)** | **Рекомендуемая версия** | 1.15-12.60-dr-stable-mod-by-mrk |
| **12.xx** | [1.1.2](https://github.com/grimmtroll2285-dot/CALLiONE/releases/tag/v1.1.2) | Альтернативная версия | 1.15-dr-test4 |
| **12.xx** | [1.1.1](https://github.com/grimmtroll2285-dot/CALLiONE/releases/tag/v1.1.1) | Предыдущая сборка | 1.15-dr-test4 |

## 🔵 PS5 13.xx — CALLiONE 1.1 (тег 1.0)

**[Скачать сборку для 13.xx](https://github.com/grimmtroll2285-dot/CALLiONE/releases/tag/1.0)** · kstuff **1.15-dr-test3-stable** · файл **CALLiONE-1.1-test.elf**.

Выбор сборок указан по рекомендации владельца проекта. Перед сменой сборки полностью перезагрузите PS5.

**Firmware selection, as recommended by the project owner** — **12.xx** uses **1.1.3** (recommended), **1.1.2** (alternative) or **1.1.1** (previous). **13.xx** uses **1.1, tag 1.0**, with kstuff **1.15-dr-test3-stable**.

</details>
