<p align="center"><img src="assets/callione-banner-v2.png" alt="CALLiONE — Play no limit" width="100%"></p>

<h1 align="center">🎮 CALLiONE</h1>
<p align="center"><b>One PS5. One dashboard. Your games.</b><br>PLAY NO LIMIT · by SirenaGoloviy</p>
<p align="center"><b>v2.0.5 · Tested on PS5 · English / Русский</b></p>

<p align="center">
<a href="https://github.com/grimmtroll2285-dot/CALLiONE/releases/tag/v2.0.5">📥 Download</a> ·
<a href="https://grimmtroll2285-dot.github.io/CALLiONE/">🖥️ Web demo</a> ·
<a href="#callione-ru">🇷🇺 Русская инструкция ↓</a>
</p>

CALLiONE brings system FPKGs, Kraken homebrew, ShadowMount images and PS4 USB games into one dashboard for a jailbroken PS5.

### ❤️ Support the project

| Creator · SirenaGoloviy | Tester · ImN3k1t |
| :---: | :---: |
| [Telegram](https://t.me/wiwiwilka) | [GitHub](https://github.com/ImN3k1t) |
| `2200 7009 4991 7206` | `2200 0406 4717 8417` |

### 🆕 Current release · 2.0.5

- **PS4Mount** now checks whether a game is actually running before blocking a mount. A tester confirmed the fix on PS5.
- **L1 / R1** switches between dashboard sections; the interface shows a controller hint. This new shortcut still needs a PS5 check.
- The bundle includes **Kstuff NG 1.05** and **AMPR 0.5.3**, plus adapted Kraken and ShadowMountPlus.

✅ **Tested on PS5.** The project owner confirms that the tested features work. Compatibility depends on firmware, game version and backport. Kstuff NG upstream declares firmware support for **1.00–13.60**.

CALLiONE uses an adapted Kraken integration, with ShadowMountPlus 1.7beta12 and adapted PS4Mount 0.8.0. See the [release notes and build report](https://github.com/grimmtroll2285-dot/CALLiONE/releases/tag/v2.0.5) for the exact scope.

### ⚡ What it does

| Format | Component |
| --- | --- |
| 🎮 System-installed FPKGs | PS5 system + kstuff |
| 🐙 Compatible PKGs and folders in `homebrew` | Kraken + AMPR |
| 💿 Supported images, including `.exfat` | ShadowMountPlus |
| 🎮 PS4 games on supported USB storage | PS4Mount |

Installation progress, storage tools, logs, per-game PlayGo settings and backport management are available in the dashboard. FPKG support in AMPR remains experimental.

### 📂 Folder guide

| Purpose | Location |
| --- | --- |
| Internal Kraken library | `/data/homebrew/` |
| External Kraken library | `homebrew/` on the drive |
| PKGs uploaded by FTP for system installation | `/data/pkg-install/` |
| Kraken backports | `homebrew/kraken-backports/<TitleID>/` |
| System FPKG / ShadowMount backports | `homebrew/backports/<TitleID>/` |

<details>
<summary><b>📖 Quick start</b></summary>

1. Fully restart the PS5, run your usual jailbreak and send the CALLiONE-2.0.5.elf through Payload Manager. Do not run separate copies of kstuff, Kraken, ShadowMountPlus or PS4Mount alongside it.
2. Open the CALLiONE tile or `http://PS5-IP:8098/`.
3. **Add games → Install to PS5:** select a compatible FPKG on USB or in `/data/pkg-install/`. The system chooses the destination; wait for installation to finish before disconnecting USB.
4. **Copy to homebrew:** prepares the Kraken library separately from system installation. Its roots are `/data/homebrew/` and `homebrew/` on supported external drives. Images use ShadowMountPlus.
5. **PS4 USB:** start PS4Mount from its page, select a game and press **Mount**. Close the game, then press **Unmount**. Do not use Rest Mode while PS4Mount is active.

🎮 **Navigation:** press L1 / R1 to move between the main dashboard sections. The hint appears beside the tabs when the browser exposes a compatible gamepad.

**FTP:** upload to `/data/pkg-install/`, which Kraken does not scan. Finish the transfer before installing; `.part` → `.pkg` is an optional way to mark completion.

**Report a problem:** build + firmware, Title ID/version, format, internal/USB drive, steps, photo and `/data/callione/callione.log`. Compatibility may vary by firmware and game build. A backport catalog requires configured compatible sources. Testers report that the included functions work on their consoles; this does not guarantee every game will work.

</details>


### 🔄 Updating CALLiONE

Open the update window, select a release and install it. Fully restart the PS5 afterwards and launch `/data/callione/callione.elf`. Older builds without the updater need a manual ELF download once. Assets ending in `.original` are historical backups.

### 🎮 PS4 USB controls

Mount and unmount games from **PS4 USB**. The mount-all checkbox processes games sequentially while the interface stays open and resets on page reload. Close games before mounting or unmounting. **Do not use Rest Mode while PS4Mount is active.**

### 🖥️ Inside CALLiONE

*Screenshots of the CALLiONE 2.0 web demo with demonstration data; no console connected. Banner above is generated artwork.*

![CALLiONE 2.0 home — English web demo](https://github.com/user-attachments/assets/5900f95b-2226-49a4-ae2f-4cb1046392bb)

<details>
<summary><b>📸 More screenshots — Library & Add games</b></summary>

![CALLiONE 2.0 library — English web demo](https://github.com/user-attachments/assets/8d3ee68f-aff8-4ae8-a136-c7660c1b6f02)

![CALLiONE 2.0 Add games — English web demo](https://github.com/user-attachments/assets/030a00cb-41ef-4736-930c-16026b36d764)

</details>


<details>
<summary><b>❤️ Credits & testers</b></summary>

Built on [TITAN](https://github.com/grimmtroll2285-dot/TITAN) and the TITAN CORE foundation by **devchmod**; [Kraken Mount](https://github.com/quer3q/kraken-mount) and [ampr-emu-ng](https://github.com/quer3q/ampr-emu-ng) by **quer3q**; [Kstuff NG](https://github.com/EchoStretch/kstuff-ng), **EchoStretch** and contributors; [ShadowMountPlus](https://github.com/drakmor/ShadowMountPlus) by **drakmor**; [PS4Mount](https://github.com/gasb07/ps4mount) by **gasb07**; community PlayGo work and the [PS5 payload SDK](https://github.com/ps5-payload-dev/sdk).

Special thanks to **[ImN3k1t](https://github.com/ImN3k1t)** for testing on real consoles. [Telegram](https://t.me/ImN3k1t) 🤝

</details>


<details>
<summary><b>📦 Previous releases</b></summary>

[All releases and source archives](https://github.com/grimmtroll2285-dot/CALLiONE/releases)

Historical 1.x choices recommended by the project owner were 1.1.3 for 12.xx, with 1.1.2 and 1.1.1 as alternatives, and 1.1 (tag 1.0) for 13.xx. These are retained for reference. Fully restart before changing builds.

</details>

---

<a id="callione-ru"></a>
<details>
<summary><b>🇷🇺 Русский — описание, установка и папки · нажмите, чтобы раскрыть</b></summary>

### 🆕 Актуальная версия · 2.0.5

[📥 Скачать ELF, исходники и отчёт](https://github.com/grimmtroll2285-dot/CALLiONE/releases/tag/v2.0.5)

- **PS4Mount** больше не принимает уже закрытую игру за запущенную. Исправление проверил тестер на PS5.
- **L1 / R1** переключают основные разделы; подсказка видна рядом со вкладками. Эту новую функцию ещё нужно проверить на самой PS5.
- В сборку входят **Kstuff NG 1.05** и **AMPR 0.5.3**, а также адаптированные Kraken и ShadowMountPlus.

✅ **Проверено на PS5.** По подтверждению владельца проекта, проверенные функции работают. Совместимость зависит от прошивки, версии игры и бэкпорта. Авторы Kstuff NG заявляют поддержку **1.00–13.60**.

В сборке используются адаптированный Kraken, ShadowMountPlus 1.7beta12 и адаптированный PS4Mount 0.8.0. Поддержка FPKG в AMPR остаётся экспериментальной.

### 🎮 Что такое CALLiONE

Единая надгрузка для взломанной PS5 на основе TITAN. Установленные FPKG, игры Kraken и образы ShadowMount доступны из одного интерфейса — у каждого формата свой способ запуска.

- 🎮 **Системные FPKG** — система PS5 и kstuff.
- 🐙 **Совместимые PKG и папки в homebrew** — Kraken / AMPR.
- 💿 **Поддерживаемые образы, включая .exfat** — ShadowMountPlus.
- 🛠️ Прогресс установки, хранилище, журналы, выбор игр для PlayGo и настройки бэкпортов. Каталогу бэкпортов нужны настроенные совместимые источники.

**✅ Сборка проверена тестерами:** по их сообщениям, основные функции работают на их консолях. Совместимость зависит от прошивки, версии игры, пакета и бэкпорта. PS4Mount включён в эту сборку и управляется вручную.

[Открыть интерактивное демо](https://grimmtroll2285-dot.github.io/CALLiONE/) · работает в браузере без подключения к PS5.

**Бэкпорты:** `homebrew/kraken-backports/<TitleID>/` для Kraken и `homebrew/backports/<TitleID>/` для системных FPKG и образов ShadowMount.

### 📖 Быстрый запуск

1. Полностью перезагрузите PS5, выполните привычный jailbreak и запустите CALLiONE-2.0.5.elf через Payload Manager. Не запускайте отдельно kstuff, Kraken, ShadowMountPlus или PS4Mount поверх CALLiONE.
2. Откройте плитку CALLiONE или `http://IP-PS5:8098/`.
3. **Добавить игры → Установить в систему:** выберите совместимый FPKG на USB или в `/data/pkg-install/`. Место выбирает PS5. До завершения установки не отключайте накопитель.
4. **Скопировать в homebrew** — отдельный от системной установки режим для Kraken. Он использует `/data/homebrew/` и `homebrew/` на поддерживаемых внешних дисках. Образы обслуживает ShadowMountPlus.
5. **PS4 USB:** запустите PS4Mount на его странице, выберите игру и нажмите **«Монтировать»**. Закройте игру и нажмите **«Размонтировать»**. Пока PS4Mount активен, не включайте режим покоя.

🎮 **Переключение разделов:** нажимайте L1 / R1. Подсказка появляется рядом со вкладками, если браузер видит совместимый геймпад.

📂 **По FTP:** загружайте установочные PKG в `/data/pkg-install/` — Kraken эту папку не сканирует. Дождитесь полной передачи. При желании загружайте как `.part`, затем переименуйте в `.pkg`.

🩺 **При ошибке:** версия сборки и прошивки, Title ID/версия игры, формат, внутренний диск или USB, действия перед сбоем, фото и `/data/callione/callione.log`. Тестеры сообщают, что основные функции работают на их консолях. Это не гарантирует совместимость каждой игры и каждой прошивки.

📸 Скриншоты выше — веб-демо CALLiONE 2.0 с демонстрационными данными, без подключения к консоли. Баннер — сгенерированная иллюстрация.

❤️ Спасибо авторам компонентов из блока **Credits & testers**, а также тестерам **[@ImN3k1t](https://t.me/ImN3k1t)** за проверки на настоящих PS5!


### 🔄 Как обновиться

Откройте окно обновлений, выберите версию и установите её. Затем полностью перезагрузите PS5 и запустите `/data/callione/callione.elf`. Для старой сборки без обновлятора один раз скачайте новый ELF вручную. Файлы `.original` в релизах — резервные старые сборки.

### 🎮 Монтирование всех PS4-игр

Галочка во вкладке **PS4 USB** монтирует игры по очереди, пока интерфейс открыт. После перезагрузки страницы галочка сбрасывается. Перед монтированием и размонтированием закройте игры. **Не используйте режим покоя при активном PS4Mount.**

### ❤️ Поддержать проект

Автор — [Сиреноголовый](https://t.me/wiwiwilka), карта `2200 7009 4991 7206`.

Тестировщик — [ImN3k1t](https://github.com/ImN3k1t), карта `2200 0406 4717 8417`.

Спасибо за поддержку и проверки на настоящих PS5!

</details>
