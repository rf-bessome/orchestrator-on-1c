---
name: forma-panel-stil
display_name: Стиль оформления панелей формы
description: Как оформлять форму обработки/отчёта в EDT — действия размещаются в командной панели той таблицы, к которой относятся; группы, заголовки, свойства кнопок. Применять при создании и правке форм.
---

# Стиль оформления панелей формы (эталон)

Пользователь сформировал эталонную панель формы в обработке «СлияниеИзбранногоПользователей».
При правке и создании форм придерживайся этого стиля, не изобретай своё расположение кнопок.

## Главное правило: действие — в панели своей таблицы

Кнопка размещается в `autoCommandBar` **той таблицы**, данные которой она меняет, а не в общей панели формы и не в отдельной группе-панели.

Эталон (обработка слияния избранного):

| Таблица | Кнопки в её autoCommandBar |
|---|---|
| `ИзбранноеИсточника` | «Источник → Приёмник», «Объединить избранное» |
| `ИзбранноеПриемника` | «Приёмник → Источник», «Объединить» |

Отдельная группа `КоманднаяПанель` типа `CommandBar` остаётся пустым контейнером — кнопки в неё не кладём.
Верхняя `autoCommandBar` формы — только для общих действий над всей формой (выгрузка/загрузка файла, «Заполнить таблицы»).

## Структура формы (порядок групп)

```
ГруппаПользователи        (UsualGroup, AlwaysHorizontal)  — ПользовательИсточник, ПользовательПриемник
ГруппаОбласти             (UsualGroup, AlwaysHorizontal)  — флажки «что переносить»
КоманднаяПанель           (CommandBar, пустая)
ГруппаДанныеПользователей (UsualGroup)
  └ ГруппаИзбранное       (UsualGroup)
      ├ ИзбранноеИсточника (Table)
      └ ИзбранноеПриемника (Table)
  └ ВариантыОтчетов       (Table)
РезультатСлияния          (Table)
```

## Обязательные свойства

**Кнопка в autoCommandBar таблицы:**

```xml
<items xsi:type="form:Button">
  <name>КнопкаПеренестиКПриемнику</name>
  <title><key>ru</key><value>Источник → Приёмник</value></title>
  <visible>true</visible>
  <enabled>true</enabled>
  <userVisible><common>true</common></userVisible>
  <extendedTooltip>...</extendedTooltip>
  <commandName>Form.Command.ПеренестиКПриемнику</commandName>
  <representation>Auto</representation>
  <autoMaxWidth>true</autoMaxWidth>
  <autoMaxHeight>true</autoMaxHeight>
  <placementArea>UserCmds</placementArea>
  <representationInContextMenu>Auto</representationInContextMenu>
</items>
```

**autoCommandBar таблицы:**

```xml
<autoCommandBar>
  <name>ИзбранноеИсточникаКоманднаяПанель</name>
  ...кнопки...
  <horizontalAlign>Left</horizontalAlign>
  <autoFill>true</autoFill>
</autoCommandBar>
```

**Группа (UsualGroup):**

```xml
<extInfo xsi:type="form:UsualGroupExtInfo">
  <group>AlwaysHorizontal</group>
  <behavior>Auto</behavior>
  <representation>WeakSeparation</representation>
  <showLeftMargin>true</showLeftMargin>
  <united>true</united>
  <showTitle>true</showTitle>
  <throughAlign>Auto</throughAlign>
  <currentRowUse>Auto</currentRowUse>
</extInfo>
```

**Таблица:** `<titleLocation>None</titleLocation>` (заголовок не дублируется над таблицей), плюс стандартные `searchStringAddition`, `СостояниеПросмотра`, `УправлениеПоиском`.

## Жёсткие требования к видимости

- `<title>` у кнопки задавай **явно** — кнопка без заголовка в панели выглядит пустой и «пропадает».
- `<visible>true</visible>` и `<enabled>true</enabled>` — обязательны у каждого элемента и у самой группы; отсутствие тега = невидимо.
- `visible`/`enabled` проверяй в самом `.form` файле: `inspectForm` этих свойств не отдаёт.

## Как вносить изменения

- Только через `1C_EditMetadata` (`addFormCommand`, `addFormButton`, `moveFormItem`, `setFormItemProperty`). `.form` руками не править.
- Заголовок кнопки — `setFormItemProperty` с `property_name="title"`, `language_code="ru"`.
- Кнопку, размещённую не в той панели, переноси `moveFormItem` с нужным `parent` (имя autoCommandBar таблицы, например `ИзбранноеИсточникаКоманднаяПанель`).
- После правки формы — обязательно сохранить её и пересобрать артефакт (см. навык «Сохранение формы после правки»).
