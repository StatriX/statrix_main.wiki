# Админ:

## GET:
* /api/v1/info/admin/123 - страница пользователя
* /api/v1/info/admin/123/sx_users - вывод пользователей, принадлежащих админу
* /api/v1/info/admin/123/stats - статистика (все данные)
* /api/v1/info/admin/123/sx_subs - инфо по подписке
* /api/v1/info/admin/123/sx_persons - список персон
* /api/v1/info/admin/123/sx_persons/2/keywords - список ключевых слов по персоне id = 2
* /api/v1/info/admin/123/sx_sites - список сайтов
## POST:
* /api/v1/admin - новый админ
* /api/v1/admin/123/sx_users - добавление нового пользователя (id пользователя в теле)
* /api/v1/admin/123/sx_sites - добавление нового сайта
* /api/v1/admin/123/sx_persons - добавление новой персоны
* /api/v1/admin/123/sx_persons/2/keywords - добавление ключевых слов для персоны id = 2
* /api/v1/admin/123/sx_subs - создание новой подписки, отличной от free
## PUT:
* /api/v1/admin/123 - изменение страницы админа (параметры для изменения в теле)
* /api/v1/admin/123/sx_users/333 (параметры для изменения в теле)
* /api/v1/admin/123/sx_sites/3 - изменение сайта c id = 3
* /api/v1/admin/123/sx_persons/2 - изменение персоны с id = 2
* /api/v1/admin/123/sx_persons/2/keywords - изменение ключевых слов для персоны с id = 2
* /api/v1/admin/123/sx_subs - продление подписки, отличной от free
## DELETE:
* /api/v1/admin/123 - удаление страницы админа ( если без параметров)
* /api/v1/admin/123/sx_users/333 - удаление пользователя из списка админа (в базе остается)
* /api/v1/admin/123/sx_sites/3 - удаление сайта c id = 3
* /api/v1/admin/123/sx_persons/2 - удаление персоны с id = 2
* /api/v1/admin/123/sx_subs - продление подписки, отличной от free



