[English](Guide) · [Русский](Guide-RU) · [Deutsch](Guide-DE) · [Español](Guide-ES) · [Français](Guide-FR) · [Italiano](Guide-IT) · [Português](Guide-PT) · [Nederlands](Guide-NL) · [Polski](Guide-PL) · [Čeština](Guide-CS) · [Türkçe](Guide-TR) · [Українська](Guide-UK) · **Беларуская** · [Қазақша](Guide-KK) · [Oʻzbekcha](Guide-UZ) · [Azərbaycanca](Guide-AZ) · [Bahasa Indonesia](Guide-ID) · [Tiếng Việt](Guide-VI) · [中文](Guide-ZH)

# Аддон Картатэкі — дапаможнік

Усе панэлі — у бакавой панэлі 3D-выгляду (`N`) → **Kartoteka**. Мова — як у Blender або **Language** у наладах аддона.

## Kartoteka Helper
- **Хуткае прымяненне** (Fast Apply) — Усе трансфармацыі → Unlink → Merge By Distance
- **Паставіць півот** (Place Pivot) — Выберыце кірунак півота
- **Дадаць мадыфікатары** (Add Modifiers) — Decimate Collapse, Decimate Planar, Weighted Normals
- **Стварыць групу** (Create New Group) — Стварыць групу аб'ектаў

## Матэрыялы на аб'ектах (Materials on the Objects)
- **Падзяліць па матэрыялах** (Split by Materials) — Падзяліць вылучаныя мэшы на аб'екты па слотах матэрыялаў
- **UV 1 м** (UV Scale 1m) — Маштабаваць актыўную UV пад эталон 1 м² тэкстуры
- **UV 1 м па свеце** (UV 1m World) — Праекцыя UV у сусветных каардынатах па эталоне 1 м²: сцены гарызантальна ўздоўж сцяны і строга ўверх, падлогі і дахі па X/Y
- **Перайменаваць пад тэг** (Rename for Tag) — Перайменаваць адзіны матэрыял вылучаных аб'ектаў у зададзены тэг

## Праверка для Quest (Quest Check)
- **Аб'яднаць па матэрыяле** (Merge by Material) — Аб'яднаць мэшы з аднолькавым матэрыялам у адзін аб'ект на матэрыял — менш draw calls на Quest
- **Прывесці да ступені двойкі** (Resize to Power of Two) — Прывесці бакі выявы да ступеняў двойкі, каб яна сціскалася на Quest. UV і тайлінг не мяняюцца, вынік пакуецца ў .blend
- **Прывесці ўсе да бліжэйшай** (Resize All to Nearest) — Прывесці ўсе выявы вылучаных аб'ектаў, што не з'яўляюцца ступенню двойкі, да бліжэйшай ступені

## Экспарт Картатэкі (Kartoteka Export)
- **Экспарт GLB** (Export GLB) — Экспарт GLB з запечаным зацяненнем; мадыфікатары прымяняюцца заўсёды

## Запяканне AO (Bake AO)
1. Вылучыце аб'екты (нічога не вылучана — уся сцэна).
2. **Падрыхтаваць** (Prepare) — Знайсці паверхні для зацянення на вылучаных аб'ектах (або ва ўсёй сцэне) і вылучыць іх у рэжыме рэдагавання; вылучэнне можна паправіць уручную
3. **Bake**
4. **Прэв'ю AO** (Preview AO) — Паказаць запечанае зацяненне ў в'юпорце (множыць Base Color); не захоўваецца і не экспартуецца
   - **Толькі AO** (AO Only) — Паказаць у в'юпорце толькі тэкстуру зацянення; не захоўваецца і не экспартуецца
5. **Экспарт GLB** (Export GLB)

Налады: **Strength**, **Далёкасць, м**, **Minimum**, **Дэталі да, м²**, **Samples**, **Resolution**. **Прыбраць AO** (Clear AO) — Выдаліць UV і ноды запечанага зацянення.

⚠️ Перад **File → Export → glTF 2.0** выключыце прэв'ю; **Экспарт GLB** і захаванне .blend робяць гэта самі.

## Прэв'ю і іконкі (Previews & Icons)
- **Стварыць прэв'ю 1:1** (Create Preview 1:1) — Хуткае прэв'ю аб'екта
- **Стварыць іконку формы 3:4** (Create Form Icon 3:4) — Рэндэр іконкі вылучанага аб'екта (адзін рэндэр на ViewLayer)
- **Налады рэндэра** (Render Settings)
- **Налады Skybox** (Skybox Settings)
- **Налады Compositing** (Compositing Settings)

## Morph: Расцяжэнне па памерах (Morph: Stretch by Size)
- **Разлічыць стартавы бокс** (Calculate Start Box)
- **Морфінг пунктаў** (Morph points)

## Custom Properties
- **Дадаць уласцівасці** (Add Custom Properties) — Дадаць уласцівасці восяў і абмежаванняў вылучанаму аб'екту
