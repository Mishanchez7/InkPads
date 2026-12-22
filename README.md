# InkPads 1.1 Beta

Бесплатная программа для Windows, чтобы проверить и сбросить счётчики отработанных чернил («памперса») на принтерах Epson по USB.

Free Windows utility for reading and resetting Epson waste ink pad counters over USB.

**[Скачать для Windows · Download for Windows](https://github.com/Mishanchez7/InkPads/raw/refs/heads/main/InkPads%201.1%20Beta.exe)** · EXE · 796 KiB · [Русский](#русский) · [English](#english)

## Русский

Программа работает без установки и без интернета. Скопируйте `InkPads 1.1 Beta.exe` в папку с правом записи на компьютере или флешке. Нужны Windows, .NET Framework 4.8, драйвер Epson для вашей модели и USB-кабель. Одного Wi-Fi недостаточно.

> [!WARNING]
> Используя программу, вы принимаете на себя все риски, связанные с её применением. Разработчик не несёт ответственности за возможное повреждение оборудования, потерю данных и другие последствия использования программы.
>
> **Перед сбросом замените соответствующие впитывающие прокладки.** Процент на экране показывает, сколько израсходовано от лимита счётчика. Фактическое состояние прокладок можно оценить только при осмотре. Если они переполнены, чернила могут вытечь.

### Как проверить свою модель

Откройте **Модели** и введите название с корпуса принтера. Это можно сделать без подключения по USB. В каталоге 704 серии USB и 1 186 названий моделей.

| Что доступно | Примеры моделей |
| --- | --- |
| Совместный сброс двух счётчиков отработки | L800, L805, Stylus Photo 1410, L1800, L3150, XP-2100 |
| Сброс с дополнительной проверкой (звёздочка в каталоге) | L3210, L3250, ET-2800 |
| Только Platen Pad — внутренние прокладки печати без полей | L8050, L18050, ET-18100 |

Для 543 серий предусмотрен сброс от одного до трёх счётчиков. У 37 из них программа блокирует сброс, если потребуется изменить дополнительное служебное поле. Ещё для 161 серии доступен только сброс Platen Pad. **На L8050 программа не сбрасывает чип сменного контейнера C9345.**

Профили проверены на имитаторе. Совместимость с конкретным принтером зависит от прошивки и ответа по USB. При подключении программа сама определяет модель.

### Как сбросить счётчики

1. Включите принтер, подключите его по USB, дождитесь окончания печати и закройте другие сервисные программы.
2. Нажмите **Обновить**, выберите принтер и нажмите **Прочитать данные**. InkPads сравнит два последовательных чтения.
3. Проверьте ошибку и замените нужные прокладки. Откройте **Сброс**, сверьте модель и показания, отметьте замену и нажмите кнопку сброса. Прочитайте предупреждение. Если согласны, отметьте **«Я ознакомился и принимаю риски»** и нажмите **«Выполнить сброс»**.
4. Дождитесь проверки записи. До её окончания не отключайте питание, USB-кабель или флешку.
5. Оставьте мастер открытым. Выключите и включите принтер штатной кнопкой. Дождитесь готовности, выберите тот же принтер, отметьте перезапуск и нажмите **Проверить после перезапуска**. Эта кнопка только считывает данные.

Перед записью InkPads сохраняет снимок изменяемых полей. Если сохранить его не удастся, программа отменит сброс. Автоматического отката нет. Если проверка не подтвердила результат, сохраните снимок и выясните причину перед повторной попыткой.

**Конфиденциальность.** Передавайте только EXE. Папка `InkPads Data` рядом с программой содержит незашифрованные настройки, снимки и резервные копии. В отчётах и архивах могут быть серийные номера принтеров.

## English

InkPads runs offline without installation. Copy `InkPads 1.1 Beta.exe` to a writable folder on your PC or USB flash drive. You need Windows, .NET Framework 4.8, the Epson driver for your model and a USB cable. Wi-Fi alone is insufficient.

> [!WARNING]
> By using this program, you assume all risks associated with its use. The developer accepts no liability for equipment damage, data loss or any other consequences of using this program.
>
> **Replace the affected ink pads before resetting the counters.** The percentage shows how much of the counter limit has been used. Inspect the pads to check their actual condition. Saturated pads can leak ink.

### Check your model

Open **Models** and enter the name printed on your printer. You can search the catalog without connecting a printer. It covers 704 USB series and 1,186 model names.

| Available operation | Example models |
| --- | --- |
| Reset two waste ink counters together | L800, L805, Stylus Photo 1410, L1800, L3150, XP-2100 |
| Reset with an extra check (asterisk in the catalog) | L3210, L3250, ET-2800 |
| Platen Pad only — internal pads used for borderless printing | L8050, L18050, ET-18100 |

For 543 series, InkPads can reset one to three counters together. On 37 of these series, it blocks the reset if an additional service field would need to change. The remaining 161 series support only Platen Pad resets. **On the L8050, InkPads cannot reset the C9345 maintenance box chip.**

Profiles have been tested in simulation. Compatibility with your printer depends on its firmware and USB response. InkPads detects the model automatically over USB.

### Reset the counters

1. Turn on the printer, connect it via USB, wait for printing to finish and close other maintenance tools.
2. Click **Refresh**, select your printer and click **Read data**. InkPads compares two consecutive readings.
3. Check the error and replace the affected pads. Open **Reset**, check the model and readings, confirm pad replacement and click the reset button. Read the notice. If you agree, check **I have read the notice and accept the risks** and click **Reset now**.
4. Wait for write verification to finish. Keep the power, USB cable and flash drive connected until then.
5. Leave the wizard open. Turn the printer off and back on with its power button. Wait until it is ready, select the same printer, confirm the restart and click **Verify after restart**. This step only reads data.

Before writing, InkPads saves a snapshot of the affected fields. If it cannot save the snapshot, it cancels the reset. There is no automatic rollback. If verification fails, keep the snapshot and investigate before trying again.

**Privacy.** Share only the EXE. The `InkPads Data` folder next to it stores unencrypted settings, snapshots and backups. Reports and archives may contain printer serial numbers.

## Исходный код и лицензия / Source code and license

InkPads — независимый проект. Epson не выпускала эту программу. Исходный код и лицензию GNU AGPL v3 можно сохранить через **О программе → Исходники…**.

InkPads is an independent project with no affiliation to Epson. To export the source code and GNU AGPL v3 license, open **About → Source code…**.

**SHA-256** · `InkPads 1.1 Beta.exe`

```text
A4632E1DF706003EB3FEAEDBB70DE9A109AD2EA416CDE35DD9FF464A6EB31840
```
