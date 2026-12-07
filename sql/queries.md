# SQL-запросы (Учебная БД авиакомпании)

В данном разделе представлены примеры SQL-запросов, выполненных в СУБД PostgreSQL (через интерфейс pgAdmin). Для тестирования были созданы две таблицы: `flights` (рейсы) и `passengers` (пассажиры).

---

### Запрос 1: Поиск всех рейсов, вылетающих из Москвы
**Цель:** Проверить умение фильтровать данные по текстовому значению (`WHERE`).

```sql
SELECT flight_number, departure_city, arrival_city 
FROM flights 
WHERE departure_city = 'Москва';

Скриншот результата:

https://sql1.png/

```
## Запрос 2: Поиск пассажиров с ценой билета дороже 5000 рублей
**Цель:** Проверить умение фильтровать данные по числовому значению.
```sql
SELECT first_name, last_name, ticket_price 
FROM passengers 
WHERE ticket_price > 5000;

Скриншот результата:
https://sql2.png/

```
##Запрос 3: Сортировка пассажиров по убыванию стоимости билета
**Цель:** Проверить умение сортировать данные (ORDER BY DESC).
```sql
SELECT first_name, last_name, ticket_price 
FROM passengers 
ORDER BY ticket_price DESC;
**Скриншот:** ![Скриншот запроса 3](sql3.png)

Скриншот результата:
https://sql3.png/

```



