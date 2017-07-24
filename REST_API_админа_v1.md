АДМИН:
GET, POST, PUT, DELETE

GET:
* https://statrix.com/API/V1/INFO/SITES - вывод списка сайтов
* https://statrix.com/API/V1/INFO/PERSONS - вывод списка персон
* https://statrix.com/API/V1/STATS/[САЙТ] - вывод статистики по всем персонам, по выбранному сайту ( общая статистика )
* https://statrix.com/API/V1/STATS/[САЙТ]/DATE_FROM/[Дата в миллисекудах]/DATE_TO/[Дата в миллисекудах]/PERSONS/[ID персоны]

POST:
* https://statrix.com/API/V1/SITES - новый сайт в список (в теле запроса параметры: "name", "URL")
* https://statrix.com/API/V1/PERSONS - новая персона в список ("name")
* https://statrix.com/API/V1/PERSONS/KEYWORDS - новое ключевое слово ("name", "person_id")

PUT:
* https://statrix.com/API/V1/SITES/123 - изменение сайта в списке (в теле запроса параметр, для изменения: "name" и/или "URL")
* https://statrix.com/API/V1/PERSONS/234 - изменение персоны в списке ("name")
* https://statrix.com/API/V1/PERSONS/KEYWORDS/345 - изменение ключевого слова ("name")

DELETE:
* https://statrix.com/API/V1/SITES/123 - удаление сайта из списка с id 123
* https://statrix.com/API/V1/PERSONS/234 - удаление персоны из списка
* https://statrix.com/API/V1/PERSONS/KEYWORDS/345 - удаление ключевого слова