## Описание:

Изменение приоритетов выбора управляющего устройства.

## Функция:

`Device(cDevice.l = #DeviceHID)`

**Параметры**

**#DeviceHID** - Определяет устройство для эмуляции USB HID.

**#PS2** - Определяет клавиатуру и мышь подключенную посредством PS/2 (Возвращает константы: #HIDPS2MOUSE | #HIDPS2KEYBOARD).

## Пример
```
XIncludeFile "..\MoK.pb"

if MoK::Device(MoK::#DeviceHID)
Debug "Устройство подключено"
Precedency(MoK::#Profile0)
End
EndIf
Debug "Устройство не найдено"
```