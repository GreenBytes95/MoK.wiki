## Описание:

Эмуляция Клавиатуры с использованием управляющего устройства.

## Функция:

`Keyboard(cKey.l = #VK_SPACE, delay.l = 32, Method.l = #Click, Type.l = #PROFILE)`

**Параметры**

**cKey** - Код кнопки ( #VK_SPACE ).

**delay** - Задержка в миллисекундах, применяется только с константой #Up или #Click.

**Method** - Метод вызова эмуляции ( #Up , #Down ).

**Type** - Выбор устройства эмуляции ( #API , #APIEx , #PS2 , #DeviceHID ).

## Пример
```
XIncludeFile "..\MoK.pb"

MoK::Keyboard(MoK::#VK_SPACE, 32, MoK::#Click, MoK::#API)

```