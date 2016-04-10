Простой редактор расстояний между городами России.
Задумывался и делался как демо-проект, поэтому используются только базовые технологии.

### Возможности
1. Поиск маршрутов по имени города.
1. Поиск маршрутов по части имени города.
1. Редактирование дистанции в маршруте.

### Реализация
Клиентская часть выполнена с использованием библиотеки JQuery.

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



Бэкап базы данных SQL Server 2014 (все дистанции между городами сброшены) - https://yadi.sk/d/Mn3TlAK7qTQba


### Примеры экранов

![](https://2.downloader.disk.yandex.ru/preview/e01a9c508c52ba8d485c3c7dc77b8f95b6820a338936d7533a243556f21d9cb2/inf/sXq0II6mxs4Tla9YJ3gqo43BTH2UmQ5yDZigrMr1d5Y3sJXv3kQ-kcvRlPdgIx6dnmghaNfNUDMjDTpub65log%3D%3D?uid=0&filename=Search1.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&size=1280x920)
***
![](https://3.downloader.disk.yandex.ru/preview/3c8b02c54c1f8cedad5d7a1dd6e63fbca00e4d4b754f0bdccca812ac1593fd3a/inf/sXq0II6mxs4Tla9YJ3gqoznwCsTZhhfuByRnTVpCAayXtW3TXik3-Y_nB40MCddZxoz1dOYQrv7mQ8qevbOmsA%3D%3D?uid=0&filename=Search2.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&size=1280x920)
***
![](https://1.downloader.disk.yandex.ru/preview/8a410777b84fa6e673ba3ef5f3495b509cc9e23d68b205615f5bcf80d4a655fa/inf/sXq0II6mxs4Tla9YJ3gqo_JyxKYEpy3m82xVuRCWFIasjGugSn-DTe-4qn3-c3TA5bBPu1vVz9s4zsrf-N6ICg%3D%3D?uid=0&filename=Search3.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&size=1280x920)
***
![](https://3.downloader.disk.yandex.ru/preview/412278612ea79e376fec96292b4e4245fee6b2474977f571dfb35d0a997367cc/inf/sXq0II6mxs4Tla9YJ3gqoxq2bXqpqRQrokdkbOBzc3-5W0XZ1ID4OqDkk0YuM_sQnsh4fjlDdRx5Txk4ad-6JQ%3D%3D?uid=0&filename=Search4.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&size=1280x920)
***
![](https://2.downloader.disk.yandex.ru/preview/144bc49be98ee230852e19b60aa4f4b24887973cb56d824a07b0e285ea4d0ee9/inf/sXq0II6mxs4Tla9YJ3gqo78jLllbUEu_zPlAOrtdsUVFy1MJSWSAtvVjTCHDuUt8H03hb6ojNQgVVnvM0YS9CQ%3D%3D?uid=0&filename=Search5.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&size=1280x920)
***
![](https://4.downloader.disk.yandex.ru/preview/1ceb64541f6b23f9c507896c3d1ee44b9f6cf647486113f3e256ef9b16db4afb/inf/sXq0II6mxs4Tla9YJ3gqo3IBln30i1GcCYDNS6eoDKUq3sk3zj5Zl0vibbfMfkrqs9-xQbhmL0f8SVZcfgQftQ%3D%3D?uid=0&filename=Search6.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&size=1280x920)









