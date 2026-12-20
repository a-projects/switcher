Переключатель раскладок «Ручей» по клавише CapsLock. Переключатель работает только с раскладками `a0000419` (ENG) и `a0010419` (RUS). Переключение верхнего/нижнего регистра работает Shift+CapsLock.

Переключатель заточен только под Windows, в Linux переключение по CapsLock можно настроить шатными средствами.

## Установка
Просто запустить исполняемый файл switcher.exe или разместить его в "Автозагрузка"

## Сборка
```
go build -ldflags="-H windowsgui" -o switcher.exe
```

## Упаковка
Compress-Archive -Path .\switcher.exe -DestinationPath .\switcher-v1.zip

## Возможности
Можно вызвать переключение вручную:
- `switcher.exe eng`
- `switcher.exe rus`
- `switcher.exe toggle`

Если не хотите, чтобы переключатель висел в памяти, можно воспользоваться ручным режимом и скриптом для *Autohotkey*:
```
SetCapsLockState, AlwaysOff
+CapsLock::CapsLock

CapsLock::Run, switcher.exe toggle,, hide
```
