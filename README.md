# Китайский чай по погоде и вкусу · Chinese Tea Skills

Пять навыков для ИИ от [«Золотой Обезьяны»](https://goldenmonkeytea.ru/). Они помогают выбрать чай из ассортимента магазина, рассчитать закладку под свою посуду, прочитать этикетку и разобраться в происхождении чая и форме чайника.

[Справочник на сайте](https://goldenmonkeytea.ru/open-data) · [Открытые данные на GitHub](https://github.com/whitemonkeytearu/chinese-tea-database) · [Golden Live](https://goldenmonkeytea.ru/live/)

## Какой чай выпить, если за окном дождь?

Если любите корицу, попробуйте [Жоу Гуй из Уи](https://goldenmonkeytea.ru/product/zhou-guj). Для этой партии в справочнике отмечены корица и жареный фундук. На 120 мл воды возьмите 5,6 г листа и нагрейте воду до 95 °C. Пропорция рассчитана от 7 г на 150 мл. Время пролива в таблице не указано. Слейте настой в чашку и дайте ему остыть до приятной температуры.

Если в комнате жарко и хочется фруктовых нот, [Мао Се](https://goldenmonkeytea.ru/product/mao-se) можно попробовать слегка остывшим. На те же 120 мл понадобится 5,6 г листа, а воду достаточно нагреть до 85 °C. Погода помогает выбрать настроение чаепития, последнее слово за вашим вкусом.

## С чего начать

| Навык | Попробуйте спросить |
| --- | --- |
| [Выбор чая по погоде и вкусу](skills/tea-selection/SKILL.md) | В Казани сегодня вечером хочется чего-то с мёдом. Что есть в магазине до 1500 ₽? |
| [Заваривание и подача](skills/tea-brewing/SKILL.md) | Нас двое, гайвань на 120 мл. Как заварить Фэн Хуан Дань Цун и не получить горечь? |
| [Чтение этикеток](skills/tea-names/SKILL.md) | На пачке написано 雀舌. Это зелёный чай или улун? |
| [Чайные регионы](skills/tea-origins/SKILL.md) | Откуда родом Уи Ба Сянь и где выращена эта партия? |
| [Исинская керамика](skills/yixing-shapes/SKILL.md) | Какие детали сфотографировать, чтобы отличить Лун Дань от Вэнь Дань? |

## Как пользоваться

1. Скопируйте нужную папку из [skills](skills) в каталог навыков вашего ИИ-помощника. Для Codex подойдёт `~/.agents/skills/tea-selection/SKILL.md`. Откройте новый сеанс.
2. Попробуйте запрос `$tea-selection На улице жарко. Люблю зелёный чай со сладким послевкусием. У меня гайвань на 100 мл.` Если помощник не поддерживает навыки, откройте нужный SKILL.md и приложите его к вопросу.
3. Для погоды достаточно города или описания за окном. Помощник сможет проверить прогноз, если у него есть доступ к поиску или погодному сервису. Точный адрес не нужен.
4. Для работы без интернета сохраните рядом с SKILL.md таблицы по ссылкам в конце навыка. Текущие цены, наличие и прогноз требуют доступа к сети.

## Источники и условия использования

Подбор основан на описаниях конкретных партий из [таблицы чаёв](https://goldenmonkeytea.ru/open-data/v1.0.0/teas.json) и [рецептах](https://goldenmonkeytea.ru/open-data/v1.0.0/brewing.json). Погодные сочетания отражают вкусовые предпочтения. Ссылки для покупки ведут в магазин автора. Наличие и цены меняются, проверяйте выбранную фасовку в карточке.

Golden Monkey Tea распространяет только пять текстов SKILL.md, перечисленных выше, по [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Для распространения укажите автора, источник и лицензию, отметьте изменения. [Условия для данных](https://github.com/whitemonkeytearu/chinese-tea-database/blob/main/DATA-LICENSE.md) приведены отдельно. Права на код и дизайн сайта, фото, логотипы, статьи и карточки товаров сохраняются за их владельцами.

## English

These five Agent Skills use [Golden Monkey Tea’s public dataset](https://goldenmonkeytea.ru/open-data). Copy a skill folder into your assistant’s skills directory. Try `$tea-selection It is raining and I like cinnamon. What would work in a 120 ml gaiwan?` Give a city for a local forecast or describe the weather yourself. Live weather and stock checks require a connected assistant. Shopping links point to the author’s store. Only the five listed SKILL.md texts are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
