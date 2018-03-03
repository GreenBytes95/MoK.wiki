## Описание:

Эмуляция Мыши с использованием управляющего устройства.

## Функция:

`Mouse(cKey.l = #Left, delay.l = 32, Method.l = #Click, Type.l = #PROFILE)`

**Параметры**

**cKey** - Константа кнопки ( #Left , #Right , #Middle).

**delay** - Задержка в миллисекундах, применяется только с константой #Up или #Click.

**Method** - Метод вызова эмуляции ( #Up , #Down , #Whell , #Move ).

**Type** - Выбор устройства эмуляции ( #API , #APIEx , #PS2 , #DeviceHID ).

## Пример
```
XIncludeFile "..\MoK.pb"

MoK::Mouse(MoK::#Left, 32, MoK::#Click, MoK::#API)

```