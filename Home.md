Простой редактор расстояний между городами России.
Задумывался и делался как демо проект.

### Возможности:
1. Поиск маршрутов по имени города.
1. Поиск маршрутов по части имени города.
1. Редактирование дистанции в маршруте.

### Реализация:
Клиентская часть выполнена как SPA с использованием библиотеки JQuery.

Клиентский код написан на TypeScript. 

Серверная часть ASP.NET WEBApi2.

Используется Ioc библиотека Ninject.

DAL реализован на хранимых процедурах SQL Server.

Поддерживается кэширование на клиенте и сервере.

Настройки кэширования задаются в файле конфигурации Web.config.

`<cacheSettingsSection>

    <cacheSettings>

      <cacheSettingsElement pattern="/api/searchcity/*" maxAgeMinutes="5" />

    </cacheSettings>

  </cacheSettingsSection>`


Примеры экранов:

![](https://2.downloader.disk.yandex.ru/preview/e01a9c508c52ba8d485c3c7dc77b8f95b6820a338936d7533a243556f21d9cb2/inf/sXq0II6mxs4Tla9YJ3gqo43BTH2UmQ5yDZigrMr1d5Y3sJXv3kQ-kcvRlPdgIx6dnmghaNfNUDMjDTpub65log%3D%3D?uid=0&filename=Search1.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&size=1280x920)






