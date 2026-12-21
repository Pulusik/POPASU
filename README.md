# RecoveryControl

Учебная система управления IT-инфраструктурой, инцидентами и восстановительными
действиями. C#, .NET 8, ASP.NET Core Web API, EF Core, SQLite и Blazor Interactive Server.
Восстановление только имитируется.

## Требования

.NET SDK 8.0 или более новый с поддержкой net8.0, среда выполнения ASP.NET Core 8.0,
браузер и доступ к NuGet для восстановления пакетов.

## Сборка

Выполните из папки с RecoveryControl.sln:

```powershell
dotnet --list-sdks
dotnet restore RecoveryControl.sln
dotnet build RecoveryControl.sln
```

Если Windows не находит установленный dotnet:

```powershell
$env:Path = "C:\Program Files\dotnet;" + $env:Path
```

## Запуск

В первом терминале:

```powershell
dotnet run --project RecoveryControl.API
```

Во втором терминале:

```powershell
dotnet run --project RecoveryControl.Front
```

- Приложение: http://localhost:5081
- Swagger: http://localhost:5080/swagger

Оба приложения должны работать одновременно. Если эти порты заняты другой копией
RecoveryControl, сначала остановите её. Для остановки нажмите Ctrl+C.

API автоматически создаёт файл RecoveryControl.API/recovery.db, применяет миграции
и заполняет пустую базу демонстрационными данными. Отдельный сервер БД не нужен.
Локальная база не включена в репозиторий; данные сохраняются между запусками.

Адрес API для Front задан в RecoveryControl.Front/appsettings.json (ApiBaseUrl).
Порты заданы в appsettings.json и Properties/launchSettings.json соответствующих проектов.

## Миграции

Первоначальная миграция уже включена. Для обычного запуска команды ниже не нужны.
Для ручного применения миграций используется локальный dotnet-ef 8.0.22:

```powershell
dotnet tool restore
dotnet ef database update --project RecoveryControl.Infrastructure --startup-project RecoveryControl.API
```
