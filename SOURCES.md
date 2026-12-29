# Источники

## 1. Коды ошибок

Дата проверки: **2026-12-25**. Включено **58 кодов** по **12 брендам**: Bosch, Siemens, LG, Samsung, Indesit, Ariston, Whirlpool, Electrolux, Zanussi, Beko, Candy, Haier.  
Для каждого кода в `src/data/errorCodes.ts` указаны поле «Применимость» (`appliesTo`), примечания и ссылки на источники.

Принцип:
- Код и расшифровка включались только после сверки с открытым источником; одинаковые обозначения у разных брендов и серий разведены.
- Приоритет — официальные страницы поддержки и руководства производителей.
- `Ariston`: отдельной официальной таблицы именно для стиральных машин Ariston найти не удалось. Использована официальная таблица Hotpoint UK для общей платформы Hotpoint/Indesit/Ariston (указана в `notes`) и вторичная сервисная база A-Qualux; трактовка для серий Dialogic отмечена как отличающаяся.
- `Beko`: значения взяты из официального руководства модели BMM5DFO5741W (PDF) и ограничены моделями, перечисленными в этом руководстве; для других поколений коды могут отличаться.
- `Candy`: официальный блог Candy Россия; показаны различия старых серий (Smart/Grando/Rapido/Aquamatic) и новых Nova/Ultimo.
- `Haier`: официальная таблица Haier Australia для вертикальных (top-load) машин; отличия для других рынков отмечены в примечаниях.
- Коды Bosch, Siemens, LG и Whirlpool подтверждены официальными страницами поддержки (часть страниц закрыта антибот-защитой для прямого curl, но доступна в браузере/поиске; ссылки сохранены). Whirlpool использует обозначения F21/F02 и F9 E1 и т.п. для фронтальных машин рынка США.
- Числовые нормы сопротивлений и напряжений в карточках кодов не приводятся: они зависят от модели и сервис-мануала.

| Источник | Бренды | Коды | Дата обращения |
|---|---|---|---|
| [Beko BMM5DFO5741W Washer-Dryer User Manual (Fault codes, p. 47–48)](https://bekoplc.blob.core.windows.net/bekoupload/manuals/BMM5DFO5741W.pdf) | Beko | Beko E02; Beko E03; Beko U4; Beko H | 2026-12-25 |
| [Ошибки стиральных машин Candy: что означает код и как решить проблему](https://candy-home.ru/blog/lifehaks/oshibki-stiralnykh-mashin-candy-chto-oznachaet-kod-i-kak-reshit-problemu/) | Candy | Candy E2; Candy E3; Candy E4; Candy E7; Candy F3 | 2026-12-25 |
| [Indesit \| Washing Machine Error Codes](https://indesitservice.co.uk/washing-machine-repair/error-codes) | Indesit | Indesit F01; Indesit F02; Indesit F05; Indesit F06; Indesit F08 | 2026-12-25 |
| [Error Codes in Front Load Washers](https://producthelp.whirlpool.com/Laundry/Washers/Product_Info/Washer_Product_Assistance/Error_Codes_in_Front_Load_Washers) | Whirlpool | Whirlpool F9 E1; Whirlpool F8 E1; Whirlpool F5 E2; Whirlpool F7 E1 | 2026-12-25 |
| [What is an F21 or F02 Error Code on a Front Load Washer](https://producthelp.whirlpool.com/Laundry/Washers/Product_Info/Washer_Product_Assistance/What_is_an_F21_or_F02_Error_Code_on_a_Front_Load_Washer) | Whirlpool | Whirlpool F21 / F02 | 2026-12-25 |
| [Washing Machine Error E10, E11 or C1? How to Fix Water Supply & Drain Issues](https://support.electrolux.co.uk/support-articles/article/washing-machine-displays-error-code-e10-e11-c1-or-emits-1-beep-1-flash) | Electrolux | Electrolux E10 | 2026-12-25 |
| [Washing Machine Not Draining Water – Error Code E20 or E21](https://support.electrolux.co.uk/support-articles/article/washing-machine-displays-error-code-e20-e21-or-c2-emits-2-beeps-or-2-flashes) | Electrolux | Electrolux E20 | 2026-12-25 |
| [Washing Machine Error Code E40, E41 (4 Beeps / 4 Flashes): Causes & Fixes](https://support.electrolux.co.uk/support-articles/article/washing-machine-displays-error-code-e40) | Electrolux | Electrolux E40 / E41 | 2026-12-25 |
| [Washing machine displays error message E60](https://support.electrolux.co.uk/support-articles/article/washing-machine-displays-error-message-e60) | Electrolux | Electrolux E60 | 2026-12-25 |
| [Washing machine displays error message EF0, EFo, EF3 or emits 15 beeps / 15 flashes](https://support.electrolux.co.uk/support-articles/article/washing-machine-displays-warning-code-ef0) | Electrolux | Electrolux EF0 / EFo / EF3 | 2026-12-25 |
| [Washing Machine Not Draining Water – Error Code E20 or E21](https://support.zanussi.co.uk/support-articles/article/washing-machine-displays-error-code-e20-e21-or-c2-emits-2-beeps-or-2-flashes) | Zanussi | Zanussi E20 | 2026-12-25 |
| [Washing machine displays error message E60](https://support.zanussi.co.uk/support-articles/article/washing-machine-displays-error-message-e60) | Zanussi | Zanussi E60 | 2026-12-25 |
| [Zanussi Washing Machine Displays an Error Code – How to Fix It?](https://support.zanussi.co.uk/support-articles/article/zanussi-washing-machine-displays-an-error-code-how-to-fix-it) | Zanussi | Zanussi E10; Zanussi E20; Zanussi E40; Zanussi E60; Zanussi EF0 | 2026-12-25 |
| [Коды ошибок стиральных машин Ariston и Indesit](https://www.a-qualux.ru/index/baza-znaniy/errors/kody-oshibok-stiralnykh-mashin/kody-oshibok-stiralnykh-mashin-ariston-i-indesit) | Ariston | Ariston F01; Ariston F02; Ariston F03; Ariston F05; Ariston F08 | 2026-12-25 |
| [E18 Washing Machine Error Code](https://www.bosch-home.com/us/owner-support/get-support/e18-in-display) | Bosch | Bosch E18 / F18 | 2026-12-25 |
| [Washing machine troubleshooting: error code E16 or F16](https://www.bosch-home.com/us/owner-support/get-support/support-selfhelp-washing-error-e16-or-f16-washing-machine) | Bosch | Bosch E16 / F16 | 2026-12-25 |
| [Washing machine troubleshooting: Error codes E17 or F17](https://www.bosch-home.com/us/owner-support/get-support/support-selfhelp-washing-error-e17-or-f17-washing-machine) | Bosch | Bosch E17 / F17 | 2026-12-25 |
| [Washing machine troubleshooting: error codes E23 or F23](https://www.bosch-home.com/us/owner-support/get-support/support-selfhelp-washing-error-e23-or-f23-washing-machine) | Bosch | Bosch E23 / F23 | 2026-12-25 |
| [Haier Top Loader Fault Codes](https://www.haier.com.au/support/articles/Haier-Top-Loader-Fault-Codes-ka0Jw000000ShBhIAK/) | Haier | Haier E1; Haier E2; Haier E3; Haier E4; Haier E6 | 2026-12-25 |
| [Hotpoint Washing Machine Error Codes](https://www.hotpoint.co.uk/service/washing-machine-repair/error-codes) | Ariston | Ariston F01; Ariston F02; Ariston F03; Ariston F05; Ariston F08 | 2026-12-25 |
| [[LG Front Load Washer] How to resolve a UE (unbalanced) error](https://www.lg.com/us/support/help-library/lg-front-load-washer-how-to-resolve-a-ue-error--20154453962404) | LG | LG UE | 2026-12-25 |
| [LG Washer – Troubleshooting An IE Error Code](https://www.lg.com/us/support/help-library/lg-washer-troubleshooting-an-ie-error-code-CT10000012-1400510401752) | LG | LG IE | 2026-12-25 |
| [LG Washer - What is a Front Load Washing Machine OE Error Code?](https://www.lg.com/us/support/help-library/lg-washer-what-is-a-front-load-washing-machine-oe-error-code-CT00000305-1337714738535) | LG | LG OE | 2026-12-25 |
| [My Samsung washing machine is showing a UE code during a spin cycle. What can I do?](https://www.samsung.com/uk/support/home-appliances/my-samsung-washing-machine-is-showing-a-ue-code-during-a-spin-cycle-what-can-i-do) | Samsung | Samsung UE | 2026-12-25 |
| [What do the codes on my washing machine mean?](https://www.samsung.com/uk/support/home-appliances/what-do-the-codes-on-my-washing-machine-mean) | Samsung | Samsung 4E / 4C; Samsung 5E / 5C; Samsung dE / dC / dE1 / DC1; Samsung 6E | 2026-12-25 |
| [Washing machine: Error code E18 F18](https://www.siemens-home.bsh-group.com/ae/customer-service/support/troubleshooting/washing-machines/error-codes-e18-f18) | Siemens | Siemens E18 / F18 | 2026-12-25 |
| [Error codes and messages of washing machines](https://www.siemens-home.bsh-group.com/ae/customer-service/support/troubleshooting/washing-machines/error-codes-symbols) | Siemens | Siemens E16 / F16; Siemens E17 / F17; Siemens E18 / F18; Siemens E19 / F19; Siemens E20 / F20; Siemens E23 | 2026-12-25 |

## 2. Фотографии

Все фотографии, авторы, лицензии и ссылки на исходные страницы перечислены в [PHOTO_LICENSES.md](./PHOTO_LICENSES.md).

## 3. Интерактивная методичка

Раздел «Методичка новичка» собран по файлам, предоставленным в папке `инфо` (копии лежат в `public/sources/` и доступны из приложения):

| Материал | Файл | Что взято |
|---|---|---|
| Методическое пособие «Диагностика основных узлов стиральной машины-автомата» | `sources/metodichka-diagnostika-sma.pdf` | Проверка 12 узлов: розетка, сетевой провод, ФПС, модуль и панель управления, УБЛ, КЭН, прессостат, двигатель, ТЭН, NTC, помпа; номинальные сопротивления и напряжения. |
| Циклограмма стиральной машины | `sources/ciklogramma-sma.pdf` | Последовательность этапов стирки и ветки причин при отклонениях: нет индикации, не блокируется дверца, нет залива, нет вращения, нет нагрева, нет слива. |
| Практические алгоритмы поиска неисправностей | `sources/algoritmy-sma.docx` | Девять бытовых симптомов: не наливает, не сливает, не нагревает, нет вращения, не начинает стирку, нет индикации, утечка воды, шум, резкий старт двигателя. |

Состав методички: 7 этапов циклограммы с ветками отклонений, проверка 12 узлов с ориентирами сопротивлений и напряжений, 9 практических алгоритмов по бытовым симптомам, 2 сводные таблицы.

Ограничения и безопасность:
- Числа из методички приведены как учебные ориентиры, а не универсальные нормы: они зависят от модели, типа двигателя, температуры и модификации узла — сверяйтесь с сервис-мануалом.
- Проверки под напряжением ~220 В и проверка «на прямую» помечены как опасные. Для новичка они запрещены; выполнять их вправе только квалифицированный персонал с прибором CAT III, СИЗ, УЗО и исправным тестовым проводом.
- Формулировка исходника «0 — пробоя нет» неоднозначна: на цифровом мультиметре 0 Ом между контактом и корпусом означает пробой, а исправная изоляция показывает высокое сопротивление. В приложении это пояснено явно.
- Термины в текстах кликабельны: подсказка открывает краткое объяснение, «Подробнее» ведёт на страницу термина с фото, описанием «как работает», «что может произойти», «почему», «на что повлияет» и связями.

## 4. Общетехнические материалы

Карточки узлов, типичные и редкие неисправности, ремонты, диагностические сценарии, термины, инструменты и таблицы подготовлены как общетехнические материалы без привязки к конкретной модели. Там, где значение, номинал, номер детали или алгоритм зависят от модели, это явно указано в тексте; рекомендуемые действия — сверяться с сервис-мануалом и маркировкой детали. Для этих разделов отдельные `sources` не указаны, чтобы не создавать видимость модельной документации.

Безопасность:
- Все работы выполняются на обесточенной машине, с перекрытой водой и слитым баком.
- Измерения под напряжением помечены как опасные: только квалифицированный персонал, прибор и щупы CAT III, СИЗ, УЗО.
- Не предлагаются обходы УБЛ, датчиков и защитных блокировок.
