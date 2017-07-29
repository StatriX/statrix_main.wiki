# Пользователь:

## GET:
* /api/v1/info/sx_user/123 - страница пользователя
* /api/v1/info/sx_user/123/stats - статистика (все данные)
* /api/v1/info/sx_user/123/sx_sites - список сайтов
* /api/v1/info/sx_user/123/sx_persons - список персон
## POST:
* /api/v1/sx_user - новый пользователь
## PUT:
* /api/v1/sx_user/123 - изменение данных о пользователе (если захотел стать админом, то после - редирект на /api/v1/info/admin/123)
## DELETE:
* /api/v1/sx_user/123 - удаление пользователя