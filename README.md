# WinGet Workspace

> Экспортирует и применяет набор программ через WinGet с явным предпросмотром импорта.

![Превью WinGet Workspace](docs/preview.svg)

## Зачем это нужно

Хранить переносимый профиль программ Windows рядом с проектами.

## Быстрый старт

Откройте PowerShell. По умолчанию утилита только показывает план действия и не меняет систему.

~~~powershell
Set-ExecutionPolicy -Scope Process Bypass
.\src\winget-workspace.ps1 -Export|-Import [-Path путь] [-Apply]
~~~

Чтобы применить показанное изменение, добавьте параметр `-Apply` только после проверки предпросмотра.

## Безопасность

Утилита работает локально, не отправляет данные в сеть и использует только встроенные механизмы Windows. Если сценарий меняет настройки, он создаёт локальную резервную копию либо предоставляет явный путь отката. Подробные правила — в [SAFETY.md](SAFETY.md).

## Проверка

На Windows выполните:

~~~powershell
Install-Module PSScriptAnalyzer -Force -Scope CurrentUser
Invoke-ScriptAnalyzer -Path src -Recurse -Severity Error
.\tests\Test-Static.ps1
~~~

## Лицензия

[MIT](LICENSE)
