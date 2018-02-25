## Описание:

Изменение приоритетов выбора управляющего устройства.

## Функция:

`Precedency(Precedency.l = #Profile0)`

**Параметры**

- ![#f03c15] Precedency.l - Константа профиля

**#Profile0** - (Профиль по умолчанию). Шаг приоритета: **DeviceHID**, **Клавиатура PS/2**, **Windows 10 (API)**, **Windows 7 (APIEx)**.

**#Profile1** - Шаг приоритета: **DeviceHID**, **Клавиатура PS/2**, **Мышь PS/2**, **Windows 10 (API)**, **Windows 7 (APIEx)**.

**#Profile2** - Шаг приоритета: **DeviceHID**, **Windows 10 (API)**, **Клавиатура PS/2**, **Мышь PS/2**, **Windows 7 (APIEx)**.

**#Profile3** - Шаг приоритета: **DeviceHID**, **Windows 10 (API)**, **Windows 7 (APIEx)**.

**#Profile4** - Шаг приоритета: **DeviceHID**, **API**.

## Пример
```
XIncludeFile "..\MoK.pb"

MoK::Precedency(MoK::#Profile3)

```