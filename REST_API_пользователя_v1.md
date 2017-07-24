# Версия 1.
API для пользователя.
Пользователь - может совершать только GET запросы.
Список запросов:
1. https://statrix.com/API/V1/INFO/SITES - вывод списка сайтов
2. https://statrix.com/API/V1/INFO/PERSONS - вывод списка персон
3. https://statrix.com/API/V1/STATS/[САЙТ] - вывод статистики по всем персонам, по выбранному сайту ( общая статистика )
4. https://statrix.com/API/V1/STATS/[САЙТ]/DATE_FROM/[Дата в миллисекудах]/DATE_TO/[Дата в миллисекудах]/PERSONS/[ID персоны]
